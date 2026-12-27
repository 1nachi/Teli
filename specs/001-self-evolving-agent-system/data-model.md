# Data Model: Teli v1

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Entities from the spec's Key Entities, concretised for v1. Storage column:
**JSON** = file, **JSONL** = append-only audit, **SQL** = SQLite table,
**FS** = content-addressed artifact store. **Every record carries
`schema_version: 1`** (cycle 3, normative): every JSON file's top-level
object (host profile, config, policy, readiness, daemon map, safe-mode,
doctor record, snapshot manifest, and every catalog file — catalog files
are wrapper objects, e.g. `models.json` is
`{schema_version, models[]}`, likewise `presets[]`/`profiles[]`/
`abilities[]`/`backends[]`, `probes.json` is
`{schema_version, probe_set_version, probes[]}`, `manifest.json` is
`{schema_version, catalog_version, files{}, generated_at}`), every
audit event, every task/action/result envelope, and every SQL row
(`goals`, `work_units`, `actions`, `artifacts`, `recovery_points`,
`gap_records` each have a `schema_version` column, default 1). A record
with a missing or newer-than-supported `schema_version` is refused,
never guessed at. Timestamps are UTC ISO-8601. IDs are ULID-style strings
(sortable, generated locally, no coordination needed).

## HostProfile (JSON: `state/current/host-profile.json`) — FR-001

| Field | Type | Notes |
|---|---|---|
| `schema_version` | int | |
| `host_id` | string | opaque local ID, generated once, persisted |
| `probed_at` | timestamp | |
| `gpu[]` | list | name, vendor, `vram_total_mib`, `vram_used_mib`, compute_capability, driver_version |
| `memory` | object | `total_gib`, `available_gib` (from `/proc/meminfo` `MemAvailable`, never `MemFree`), `swap_gib`, `unified` (bool) |
| `cpu` | object | model, cores, threads, `isa[]` (e.g. avx2, fma), avx512/amx bools |
| `storage` | object | `free_gb`, type (nvme/ssd/hdd), rotational |
| `os` | object | family, distribution, kernel, session/display server |
| `runtimes` | object | name → version or null (ollama, llama-server, docker, python3, …) |
| `network` | object | reachable registries, `offline_only` |
| `tier` | string \| null | matched catalog tier, e.g. `gpu-8gb-avx2-laptop`; `null` exactly when no tier matched (Profile/Tier below) |
| `selected_gpu_index` | int \| null | index into `gpu[]` of the selected GPU (multi-GPU rule below); `null` when no GPU was probed |
| `unknowns[]` | list | facts probe could not determine (never assumed OK) |

Validation: probe output is facts only; interpretation (tier) happens in
catalog selection and is audit-logged separately. There is no catalog
"envelope" value (cycle 3): usable VRAM is exactly the validator formula
below and nothing else caps or widens it. **Multi-GPU rule (cycle 4,
normative)**: exactly one GPU is selected — the GPU with the largest
usable VRAM by the validator formula (`vram_total_mib -
max(vram_used_mib, 512) - 1024`), ties broken by lowest index in
`gpu[]`; VRAM is never summed across GPUs. The selected index is
recorded as `HostProfile.selected_gpu_index`, carried into the config
snapshot (`OperatingConfiguration.gpu_index`), and every VRAM fit term
below uses the selected GPU only. A daemon Teli starts is pinned to the
selected GPU (device-visibility environment for that child process); an
external daemon cannot be pinned from here, so selection against it
records that fact in `selection_trail[]` as an advisory reason, never
silently.

## Catalog (JSON in repo: `catalog/`)

**Manifest**: `catalog_version`, `files{path: sha256}`, `generated_at`.
The manifest **excludes itself** from `files{}` (a file cannot carry its own
hash); every other catalog file is listed. Bootstrap verifies every listed
file hash before use (FR-020); an unlisted catalog file, or a listed file
missing on disk, fails catalog validation.

**ModelRecord**: `id`, `name`, `source` (registry + repo; for the `api`
backend `source` is `{provider, model}` — provider name and provider
model id), `digest` (sha256), `size_bytes`, `quantization` (string, or
`null` exactly for `api` records), `context_max`, `license`
(spdx + commercial_use bool + notes), `capabilities[]` (coding, planning,
vision…), `provenance[]` (benchmark, version, date, score, source URL),
`kv_bytes_per_token` (int, KV-cache bytes per context token for this model
at its catalogued precision — the validator's KV term, below),
`runtime_requirements` (eligible_backends[] — a **constraint** intersected
with the preset's authoritative ordered list, never a second preference
order — `gpu_resident_bytes` (weights bytes resident in VRAM; = `size_bytes`
unless hybrid offload), `cpu_ram_mib` when hybrid
offload, and **`required_features[]`** — the named field carrying the
backend features this model requires, from the closed vocabulary:
`hybrid_offload`, `kv_cache_control`, `structured_output`,
`tool_calling`, `vision_input`, `long_context`; unknown feature names
fail catalog validation; the validator's feature elimination is exactly
`runtime_requirements.required_features[] ⊆ BackendRecord.provides_features[]`).
**API ModelRecord field values (normative)**: `size_bytes: 0`,
`runtime_requirements.gpu_resident_bytes: 0`, `cpu_ram_mib: 0`,
`kv_bytes_per_token: 0`, `quantization: null`, and
`digest = sha256("<provider>/<model>")` — the hex SHA-256 of the UTF-8
string formed by `source.provider`, a literal `/`, and `source.model`
(there are no local weights to hash; the digest identifies the
provider/model pair and nothing more is claimed for it). Acquire for an
API record is a **no-op verification**: endpoint configured
(`Policy.api_endpoint`) + credential env var present; no download, no
bytes counted against `max_download_bytes`, no network call at acquire
time (the shadow probe is the first network call). Disk/VRAM/RAM fit
terms are therefore all zero for API records by the formulas below.

**Preset** (operating configuration candidate): `id`, `tier`,
`control_model` (ModelRecord id), `context_tokens`,
`budgets` (per-key **caps**, not defaults — see Policy budget precedence), `requires[]` (runtime names),
`eligible_backends[]` (**authoritative ordered preference list** —
validator intersects with `ModelRecord.runtime_requirements.
eligible_backends[]`, then eliminates by policy → availability → memory
fit → `required_features[]` and picks the first survivor; research.md R-03.
Availability per backend is defined per `BackendRecord.daemon` kind
(below): for `ollama_http`, binary present **and** version inside the
supported range **and** (daemon reachable **or startable** — binary
executable and endpoint is the local default/loopback endpoint, so the
adapter can start `ollama serve` itself; a configured non-local endpoint
that does not answer is unavailable, never startable). For
`llama_cpp_http`/`vllm_http`/`mlx_http`, binary present + version in range
(the adapter starts the server per model; no pre-existing daemon is
required). For `https_api`: `Policy.api_endpoint` configured **and** the
credential environment variable named by `Policy.api_credential_env` is
present and non-empty in the process environment **and** effective
`allow_api` is set (no network probe at selection time; under `--offline`
the API backend is unavailable). For `stub`: test-only, see BackendRecord.
Present-but-unstartable or out-of-range-version is unavailable, with that
reason recorded), `offload` (none | hybrid; hybrid
requires `allow_offload` + validator RAM-headroom pass, research.md
R-04). Reference-tier presets declare `[ollama]` only until llama.cpp
provisioning exists; hybrid-offload presets declare `[llama.cpp]`
(R-03 provisioning note).

**Capability catalog file**: `catalog/abilities.json` (see Capability
below) is a catalog file like any other — listed in `Manifest.files`
with its SHA-256 and verified at bootstrap (FR-020).

**BackendRecord** (`catalog/backends.json`, manifest-checksummed like
every catalog file): `id` (`ollama` | `llama.cpp` | `vllm` | `mlx` |
`api` | `stub`), `provides_features[]` (closed vocabulary, same as
`ModelRecord.runtime_requirements.required_features[]` — the validator's
required-features elimination checks required ⊆ provided),
`supported_version_range` (range of backend versions the adapter is
known to work with; syntax is **per backend** — comma-separated AND of
comparators in both grammars: for `ollama`/`vllm`/`mlx` the comparators
are **semver** (`">=0.30.0,<1.0.0"`, `">=0.3.0"`; the probed version
string is parsed as semver, missing components = 0); for `llama.cpp`
the comparators are **build numbers** (`">=b4000,<b6000"`), compared
numerically against the `b####` build parsed from `llama-server
--version` (either the `b1234` form or the bare `version: 1234` form);
a probed version that cannot be parsed in its backend's grammar, or
that falls outside the range, makes the backend unavailable with that
reason recorded; **`null` = not applicable** — exactly the `api` and
`stub` records, which have no local binary version), `daemon` (closed enum:
`ollama_http` | `llama_cpp_http` | `vllm_http` | `mlx_http` | `https_api`
| `null`; `null` = in-process/no daemon, exactly the `stub` record).
The `api` record's endpoint and credential come from policy
(`Policy.api_endpoint`, `Policy.api_credential_env` — the env var **name**
only; the key itself is never stored in policy, config, catalog, or audit).
The `stub` record (`id = stub`, `daemon = null`,
`supported_version_range = null`) is **test-only**: no production preset
declares it, and the validator rejects a preset declaring `stub` unless
bootstrap is invoked with the test-only `--allow-stub` flag (audited;
contracts/cli.md). Backend facts live here, not hard-coded
in adapters, so a version-range/feature update is a catalog change.

**ProbeSet** (`catalog/probes.json`, manifest-checksummed):
`schema_version`, `probe_set_version`, `probes[]`, each probe: `id`,
`kind` (`structured-output` | `tool-call` | `coding`), `prompt` (inline
string), `timeout_seconds` (default 120), and `check` — the deterministic
check, represented as `{kind: json_schema, schema: {...}}` for
structured-output, `{kind: tool_envelope, envelope_schema: {...},
expect_kind: <action kind>}` for tool-call, or
`{kind: pytest_fixture, fixture_files: {<relative path>: <file content>,
…}, test_command: "pytest -q", expect_exit: 0}` for coding. **The coding
fixture is inline in `probes.json`** (cycle 3): `fixture_files` maps
relative paths to their full text content; there are no external fixture
files anywhere in the catalog, and a probe referencing an external path
fails catalog validation. Fixture paths must be relative, must not
contain `..`, and are materialised verbatim into the probe's fresh temp
workspace before the model runs. `check.kind` is exactly that closed
enum; an unknown check kind fails catalog validation.
This is the shadow-evaluation admission
set (plan.md Bootstrap step 4); its version is recorded in
`bootstrap.shadow_evaluation` (and `routing.shadow_evaluation`).

**Profile/Tier**: `id`, match rules (min VRAM, ISA, RAM), `preset_chain[]`
(ordered fallback — **the sole chain definition**; presets carry no
fallback pointer of their own). There is no `envelope` field (cycle 3):
the exact validator formulas below are the whole memory-fit rule, with
no additional usable-VRAM cap. **Reference-tier chain order is
local-first** (normative): VRAM-resident local preset(s) first, smaller
local fallback next, optional hybrid-offload preset after that, and the
**API preset last** — an API preset is reached by automatic selection
only after every local preset has been rejected, and only under
effective `allow_api` (local-first is a chain-order fact, not a hope).

**Tier matching (cycle 4, normative)**: each Profile/Tier carries
`id`, `priority` (int), match rules (`min_vram_mib` against the
selected GPU's `vram_total_mib`, `min_ram_gib` against
`memory.total_gib`, `required_isa[]` ⊆ `cpu.isa[]`, optional
`gpu_vendor`, optional `os_family`), and `preset_chain[]`. Tiers are
tried in ascending `priority`; the **first tier whose every match rule
passes wins** — there is no best-fit scoring and no later tier is
consulted. Duplicate `priority` values fail catalog validation.
**No tier matched**: `HostProfile.tier` is `null`; automatic selection
has no chain to walk and exhausts immediately with reason
`no_tier_matched` (safe-limited + exit 3 with no previous ready
configuration, previous retained + exit 1 otherwise — Readiness); an
explicit `--preset` is a validation failure (exit 2, `invalid_preset`),
because the preset's `Preset.tier` cannot equal a matched tier that
does not exist. An explicit preset whose `Preset.tier` differs from
the matched tier is likewise exit 2, never a silent tier switch.

**Capability authority and cross-validation (cycle 4, normative)**:
`catalog/abilities.json` is authoritative for which capabilities exist,
their `Capability.status`, and their acceptance reference;
`ModelRecord.capabilities[]` is authoritative for what a model
provides. A preset provides a capability exactly when the capability's
status is `active` **and** the preset's `Preset.control_model` record
lists it in `ModelRecord.capabilities[]` — `Capability.providers[]` is
a derived index, never the routing source of truth. Catalog load
cross-validates, and any mismatch fails catalog validation before
selection: every `Capability.providers[]` entry is an existing model id
whose `capabilities[]` lists that capability; every entry in every
`ModelRecord.capabilities[]` has an abilities entry listing that model
in `providers[]`; every `Preset.control_model` exists; a `deferred`
capability (gui/browser) has `providers[]` empty in v1.

**Validator fit formulas (exact, normative)** — all byte counts converted
to MiB by `/ 1048576`; no term is counted twice:
- `kv_mib = ceil(Preset.context_tokens * ModelRecord.kv_bytes_per_token / 1048576)`
- `desktop_reserve_mib = max(selected GPU's vram_used_mib at probe, 512)` (selected GPU: HostProfile multi-GPU rule)
- `usable_vram_mib = selected GPU's vram_total_mib - desktop_reserve_mib - 1024`
  (the 1024 MiB is the sole headroom term — weights+KV are compared
  against `usable_vram_mib` directly, never `usable - headroom` again)
- VRAM fit: `gpu_resident_bytes/1048576 + kv_mib <= usable_vram_mib`
- RAM fit: `HostProfile.memory.available_gib` (MemAvailable) must cover
  `cpu_ram_mib/1024 + 8` GiB for hybrid-offload presets (8 GiB spare after
  CPU-resident weights+KV, R-04), and `>= 2` GiB for VRAM-resident presets.
- Disk fit: `storage.free_gb * 1073741824 >= (model uncached ?
  ModelRecord.size_bytes : 0) + 1073741824` (1 GiB reserve). The state
  ceiling (`budgets.max_state_bytes`) is enforced separately at runtime
  (Policy), not double-counted here.

## OperatingConfiguration (JSON: `state/current/config.json`, read through the `state/current` generation pointer — RecoveryPoint layout below) — FR-002

Selected preset + resolved values: `preset_id`, `control_model` (id +
digest), `backend`, `backend_endpoint` (normalised endpoint for the
selected backend, or `null` for adapter-managed/in-process backends —
DaemonRecord endpoint provenance), `gpu_index`
(`HostProfile.selected_gpu_index` at selection, or `null`), `context_tokens`, `autonomy_mode`, `allow_api` (bool,
default false), `allow_offload` (bool, default false),
`effective_value_sources` (per allow-flag/mode/budget: `flag` one-run
override | `policy` persisted value | `preset` preset cap binding |
`default` fixed fresh-policy default, so snapshot/policy divergence is
explained), `budgets`, `selected_at`, `selection_trail[]`
(ordered records of every rejected preset **and** every rejected backend
candidate, each with its rejection reason, plus the winning preset/backend
and the rule that selected it). Written by bootstrap; changes create a
recovery point first (FR-011).

**Source of truth**: `Policy` (below) is canonical for `autonomy_mode`,
`allow_api`, `allow_offload`, and `budgets`. The copies here are the
**resolved snapshot at selection time** (what bootstrap actually ran
with), kept for audit/reproducibility; they are never read back as live
policy. Live reads always go to `state/current/policy.json`; if the two differ,
Policy wins and the divergence is audit-logged.

## Policy (JSON: `state/current/policy.json` once bootstrapped; pre-bootstrap `state/policy.json` — snapshotted into recovery points, never committed to git; the git tag in a recovery point versions code, the snapshot versions policy)

**Pre-bootstrap policy adoption (normative)**: before the first successful
bootstrap, `policy set`/`mode set` create `<state-dir>/policy.json`
(outside any generation — there is no generation yet) with fixed
defaults plus the set applied. The first successful bootstrap **adopts**
that file: its contents become the first generation's `policy.json`
verbatim (no fresh defaults are written over it), and once the
generation swap and S0 snapshot have succeeded, `<state-dir>/policy.json`
is **removed** (migrated — the generation copy is thereafter the only
policy). A bootstrap that fails or exhausts into safe-limited adopts
nothing: `<state-dir>/policy.json` stays where it was for the next
attempt. If both files exist (crash between swap and removal),
`current/policy.json` wins, the stale top-level file is ignored, doctor
reports it as an advisory, and the next write-capable command removes
it. Fresh fixed defaults are written only when neither file exists.
Policy changes after bootstrap are never edits in place: they install a
new generation by copy-forward (RecoveryPoint, generation carry-over).

`autonomy_mode` (`ask-always` | `ask-destructive` | `never-ask`, default
`ask-destructive`), `allow_api` (default false), `allow_offload`
(default false), `api_endpoint` (string URL or null, default null),
`api_credential_env` (environment-variable **name** holding the API key,
default `TELI_API_KEY`; the key value is never stored), `license_policy`,
`budgets`. **Policy is the canonical
source** for these fields (see OperatingConfiguration snapshot note).
Revisable by operator command or audited AI revision with justification
(Principle I, FR-021/023).

Defaults (v1 — a fresh policy always gets exactly these fixed defaults,
independent of the selected preset; written by bootstrap when no
pre-bootstrap policy exists to adopt, or by pre-bootstrap
`policy set` when no policy file exists):
`license_policy`: `{require_known_license: true,
require_commercial_use: false}` — a model with unknown/unrecorded license
is rejected; commercial-use permission is recorded in the catalog but
not required for the single-operator local default (tighten via policy).
`budgets`: `max_steps_per_goal: 100`, `max_wall_seconds_per_goal: 3600`,
`max_steps_per_work_unit: 20`, `max_wall_seconds_per_work_unit: 900`,
`max_download_bytes: 21474836480` (20 GiB **aggregate** per bootstrap
invocation and per goal, summed across all acquires/retries — not per
acquire),
`max_state_bytes: 53687091200` (50 GiB state ceiling; counts the state
directory **excluding** the backend model cache, which lives in the
backend's own store; checked at goal start and before every artifact
write),
`shell_timeout_seconds: 600` per shell action,
`max_api_calls_per_goal: 200`, `max_tokens_per_goal: 2000000`
(prompt+completion tokens as reported by the backend, all backends;
API calls counted only on the `api` backend; exhaustion ends the goal
`failed` naming the budget, like every budget).

**Settable policy surface (closed enumeration)** — `teli policy set KEY
VALUE` and AI `policy_revise` accept exactly these keys, validated to
type/bounds before anything is written (unknown key / out-of-bounds =
exit 2 / refused revision, nothing written):
`autonomy_mode` (enum `ask-always|ask-destructive|never-ask`),
`allow_api` (bool), `allow_offload` (bool),
`budgets.max_steps_per_goal` (int 1..10000),
`budgets.max_wall_seconds_per_goal` (int 60..86400),
`budgets.max_steps_per_work_unit` (int 1..1000),
`budgets.max_wall_seconds_per_work_unit` (int 10..86400),
`budgets.max_download_bytes` (int 0..1099511627776),
`budgets.max_state_bytes` (int 104857600..1099511627776),
`budgets.shell_timeout_seconds` (int 1..3600),
`budgets.max_api_calls_per_goal` (int 0..100000),
`budgets.max_tokens_per_goal` (int 0..1000000000),
`api_endpoint` (string URL or `null`),
`api_credential_env` (env-var name, `[A-Z_][A-Z0-9_]*`),
`license_policy.require_known_license` (bool),
`license_policy.require_commercial_use` (bool),
`gap_failure_threshold` (int 1..100),
`routing_fallback_threshold` (int 1..100).
AI revision is the typed `policy_revise` action (contracts/
task-result.md): destructive-classified, and the AI may never move
`autonomy_mode` to a less-asking mode without operator approval — in
`never-ask` such a revision does not execute: it becomes a queued
approval, the goal pauses (`pause_reason = approval`), the foreground
invocation exits 4, and the operator grants/denies it via `teli resume`
exactly like a queued destructive action. If recovery-point creation
for an AI revision fails, the revision is **refused** (nothing written),
audited (`policy.revision_refused`), the step is consumed, and the loop
replans — it never applies a policy change without its recovery point.
**Cross-field validation** (checked against the resulting policy on every
`policy set` and every AI revision; violation = exit 2 / refused revision,
nothing written): `max_steps_per_work_unit <= max_steps_per_goal`,
`max_wall_seconds_per_work_unit <= max_wall_seconds_per_goal`,
`shell_timeout_seconds <= max_wall_seconds_per_work_unit`.
**Budget precedence**: a fresh policy gets the fixed defaults above —
preset budgets are **caps, never defaults**. The effective value of each
budget key is `min(Policy.budgets[key], Preset.budgets[key])` when the
preset declares that key, else the policy value; raising policy above a
preset cap therefore has no effect until a preset with a higher cap is
selected (re-bootstrap), and the config snapshot records the effective
value + source (`policy` when the policy value binds, `preset` when the
cap binds, `default` for an untouched fresh-policy value). Allow-flags
and mode are not budgets: effective = one-run flag if given, else policy
(source `flag`/`policy`). **Mid-goal timing** (policy set / AI revision
during an active goal; applied at the next step boundary, never
mid-action, unless stated): `autonomy_mode` — next step boundary, but a
goal's `mode_override` beats policy mode for that goal for its whole
life (a policy mode change never overrides a per-goal `--mode`);
`budgets.*` — next step boundary, remaining budget recomputed (lowering
a cap below what is already consumed ends the goal `failed` naming the
budget at that boundary); `allow_api`/`allow_offload` — next
bootstrap/run backend selection only (a routing fallback mid-goal
rechecks the goal's persisted effective flags, not new policy);
`api_endpoint`/`api_credential_env` — next backend `start()`;
`license_policy.*` — next bootstrap; `gap_failure_threshold` /
`routing_fallback_threshold` — next failure-count evaluation. A work unit's budget is
`min(remaining goal budget, per-work-unit cap)` for both steps and wall
seconds, recomputed at work-unit start; deny/replan cycles and retries
consume goal steps. Exhausting goal budget ends the goal `failed` naming
the budget, never silently extends it (override = audited policy revision
or explicit operator grant). Thresholds:
`gap_failure_threshold: 3` (verified failures of the same capability /
acceptance check before a GapRecord is created; an unsupported-capability
request records a gap immediately), `routing_fallback_threshold: 2`
(consecutive verification failures before preset/capability fallback,
FR-008). **Budget-override grant path (cycle 4, normative)**:
`budget.override` is emitted exactly when a `budgets.*` value is
**raised** above its current policy value, by either grant path —
(a) operator: `teli policy set budgets.<key> <value> --justification
"<text>"` (`--justification` is required for a raise, exit 2
`invalid_policy` without it, and accepted-but-not-required for any
other set; contracts/cli.md), or (b) an approved/executed AI
`policy_revise` raising a `budgets.*` key, whose required
`justification` field is the justification. The grant emits
`policy.revised` **and** `budget.override` `{key, old, new,
justification, granted_by}` (`operator` | `ai_revision`), in that
order, after the recovery point and swap. Lowering a budget, and
raising a non-budget key, emit `policy.revised` only. An override
never revives a terminal goal: a goal already `failed` on budget
exhaustion stays failed (retry is a new goal); a raise during an
active goal applies at the next step boundary per the timing table.

## Goal (SQL: `goals`) — FR-004

`id`, `text`, `cwd`, `acceptance` (operator check command / criteria text),
`status` (`queued|planning|running|paused|blocked|verified|failed|stopped`),
`created_at`, `finished_at`, `outcome_summary`, `evidence_refs[]`,
`retry_of` (goal id or null — a retry is a new goal, terminal states are
never reopened), `mode_override` (autonomy mode or null; per-goal
`--mode`, never writes policy), `stop_requested` / `pause_requested`
(bools, default false — set by `teli stop`/`teli pause` in a separate
process, polled by the control loop; see plan.md cross-process
mechanics), `pause_reason` (`approval|operator|null`),
`blocked_reason` (blocking step text or null; the value `interrupted`
marks a stale-claim reclaim, below), `queued_action_id`
(action awaiting approval or null — what `teli resume` lists and
re-presents), `queued_at` + `seq` (FIFO claim order key),
`effective_allow_api` / `effective_allow_offload` (bools persisted at
submission — an orphaned queued goal keeps the submitting invocation's
flag/policy intent; `mode_override` likewise), claim ownership:
`claim_owner_pid`, `claim_owner_start_time`, `claim_heartbeat_at`,
`claim_generation` (int, default 0, **incremented on every claim and
every reclaim** inside the claim transaction — the fencing token: owner
identity is the triple (pid, start_time, generation), and a superseded
owner is fenced even if its process revives). The claim heartbeat is
refreshed by a dedicated **refresher thread** in the control process
every 10 s — including during model calls, shell execution, and approval
waits — via a conditional update keyed on the owner triple; a refresher
update affecting 0 rows means the claim is lost (plan.md claim fencing).
Claim fields are cleared on pause/block/terminal; `claim_generation`
is never reset.
**Consumed counters (normative, cycle 3)**: `consumed_steps`,
`consumed_wall_seconds`, `consumed_tokens`, `consumed_api_calls`,
`consumed_download_bytes` (ints, default 0) and the persisted capability
failure counters `capability_failure_counts` (JSON object:
capability → **consecutive** verification-failure count, reset to 0 on
that capability's next verified success; drives
`routing_fallback_threshold`) and `capability_gap_counts` (JSON object:
capability → cumulative verified-failure count, never reset; drives
`gap_failure_threshold`). All are persisted on the Goal row and updated
**at every step boundary** — in the same conditional-owner DB write
transaction as the step's own state record (shared maintenance lock,
`current` re-resolved per write, plan.md) — never held only in memory:
steps/tokens/API-calls from the model turn just completed (API calls
counted only on the `api` backend, tokens prompt+completion as reported
by any backend), download bytes when an acquire performed for the goal
(incl. a routing-fallback acquire) completes, failure counters when a
verification outcome is recorded. `consumed_wall_seconds` is
**accumulated active wall time**: monotonic-clock segments during which
the goal holds the claim in `planning`/`running` only; queued, paused
(operator or approval), and blocked time is excluded. The open segment's
elapsed time is added and persisted at each step boundary and at every
pause/block/terminal transition, and budget checks compare
`consumed_wall_seconds` + current open-segment elapsed against the cap,
so a resumed goal's wall budget is what it has actually spent active,
not time since submission. **Routing consumed accounting (cycle 4)**:
shadow-evaluation probes run for a routing candidate are charged to
the goal — their prompt+completion tokens to `consumed_tokens` and,
on the `api` backend, each probe model call to `consumed_api_calls` —
persisted when the shadow attempt completes (pass, model failure, or
infra failure alike), but they consume no `consumed_steps` (a step is
a goal model turn, Validation rules). Bootstrap shadow probes charge
no goal. **Partial downloads count**: `consumed_download_bytes` is
incremented by the bytes actually received in every acquire attempt
for the goal — including a failed, aborted, digest-mismatched, or
cap-aborted partial download — persisted immediately after the attempt
ends; a partial artifact is quarantined/deleted and never loaded, a
cache hit counts 0, and a re-download on backend/preset retry counts
again. The same partial-counts rule applies to bootstrap's aggregate
`max_download_bytes` across retries. Before a routing acquire, a
candidate whose uncached `ModelRecord.size_bytes` exceeds the
remaining download budget is skipped with that reason (never started);
a download that reaches the cap mid-transfer aborts at the cap.
**Cap re-evaluation on routing**: before the generation swap, the
candidate preset's effective budgets (`min(policy, Preset.budgets
cap)`) are re-evaluated against the goal's persisted consumed
counters; a candidate whose effective cap for steps, wall seconds,
tokens, API calls, or download bytes is already met or exceeded by
what is consumed is skipped (reason recorded) rather than swapped in
to fail at the next boundary. After a successful swap the work-unit
budget is recomputed as `min(remaining goal budget, per-work-unit
cap)` under the new effective values.

State transitions: queued → planning → running ⇄ paused/blocked →
verified | failed | stopped; queued/paused/blocked → stopped directly.
**Stale-claim reclaim**: on a claim attempt, a `planning`/`running` goal
whose claim owner is dead (pid gone or `claim_owner_start_time` mismatch),
or whose `claim_heartbeat_at` is older than 120 s **and** whose owner
pid is not verifiably alive, or whose heartbeat is older than 900 s
regardless of pid liveness (a hung owner; the 120–900 s window exists
because a brief exclusive maintenance section — policy/routing — can
legitimately delay the refresher, plan.md lock protocol) — **except**
that heartbeat age accrued behind a **verified exclusive maintenance
section is exempt from the 900 s reclaim** (cycle 4): if the
maintenance holder record (plan.md lock protocol) names a live
exclusive holder (pid + start time verified) whose section covers
this goal (routing holder is the goal's owner, or a policy section
recorded the goal as active at acquisition), the goal is not
reclaimed however old the heartbeat is while that holder verifies;
a dead holder's record is stale, confers no exemption, and is cleared
by the next write-capable command — transitions to
`blocked` with `blocked_reason = interrupted` and `claim_generation`
incremented (fencing the old owner), audited
(`goal.interrupted`), and the claim proceeds; the operator revives or
abandons it via `teli resume` (retry/replan/abandon — the force-release
path). Pause semantics: `pause` on `queued` sets `pause_requested`,
honoured at claim (the goal starts paused, `pause_reason = operator`,
before its first step); `pause` on `paused` is a no-op (exit 0);
`pause` on `blocked` is exit 2 (resolve via resume).
Terminal states are final. **Only `queued` goals are picked up by FIFO
orphan pickup** (the next `run`/`resume` invocation executes the oldest
queued goal first, in the same invocation — contracts/cli.md);
`paused` and `blocked` goals are **never** auto-picked-up — they exit
only via explicit `teli resume <id>`, which reconstructs goal state from
SQLite + audit after process exit, re-classifies any queued approval,
and re-presents it for grant/deny (contracts/cli.md).
Exactly one goal holds the single-active claim at a time (plan.md).
**Pause/stop flag lifecycle**: `pause_requested` is cleared when the
pause takes effect (goal becomes `paused`) and again on resume claim;
`stop_requested` is cleared when the goal becomes `stopped`. If both are
set, **stop wins** — the goal stops, never pauses. Flags on a terminal
goal are always false. `resume_jump_count` bookkeeping for explicit-
resume starvation is a store-level counter (plan.md), not a Goal field.

## WorkUnit (SQL: `work_units`) — FR-004/007

`id`, `goal_id`, `seq`, `title`, `capability` (coding|terminal|verify|…),
`acceptance_criteria`, `status`
(`pending|running|verified|failed|blocked|skipped`), `budget`
(steps/seconds), `attempts`, `result_ref` (artifact hash), `depends_on[]`
(v1: linear chain, field kept for DAG later).

## Action (JSONL audit + SQL `actions`) — FR-023 gate

Typed proposal from the control model: `id`, `work_unit_id` (the same
identifier as the task envelope's `task_id` in contracts/task-result.md —
one ID, two names by layer; `goal_id` likewise matches), `kind`
(`shell|file_edit|file_read|network|system|policy_revise`), `payload` (command / path +
diff / URL), `classification`
(`routine|destructive|irreversible|outward`, set by deterministic
classifier, never by model), `approval` (`not_required|approved|denied|
queued`), `executed_at`, `exit_code`, `output_ref` (artifact hash,
truncated inline preview).

## Capability (JSON: `catalog/abilities.json`, manifest-checksummed) — FR-008

`id` (coding, terminal, verification; gui/browser present as
`status: deferred`), `status` (closed enum: `active` — routable in v1;
`deferred` — registered seam only, requesting it records a GapRecord;
`unavailable` — provider missing on this host, routing falls back),
`description`, `providers[]` (model ids / tool names),
`acceptance` (golden suite reference). v1 routing: operating configuration's
control model is the provider; fallback = next preset's model.

## Artifact (FS + SQL `artifacts`) — evidence

`hash` (sha256, primary key), `kind` (log|diff|test_output|snapshot|
report|model_output), `size_bytes`, `created_at`, `goal_id`/`work_unit_id`,
`path` (`state/artifacts/<hash[:2]>/<hash>`). Immutable; referenced by hash
from audit, goals, work units.

## AuditEvent (JSONL: `state/audit.jsonl`) — FR-010, SC-005

`schema_version` (1, required on every audit envelope — cycle 4;
missing/newer is a hard integrity error, and the field is inside the
hashed canonical record), `seq` (monotonic), `ts`, `actor` (`operator|control|recovery|system`),
`event` (dotted name, e.g. `bootstrap.preset_rejected`,
`action.approved`, `goal.verified`, `recovery.rollback`), `goal_id`,
`work_unit_id`, `detail` (structured), `evidence[]` (artifact hashes),
`outcome`, `prev_hash`, `hash`. **Hash construction (exact)**: `hash` is
the lowercase hex SHA-256 of `prev_hash` (ASCII) + `"\n"` + the
**canonical JSON** of the record **excluding the `hash` field itself**,
where canonical JSON means keys sorted recursively, separators
`(",", ":")`, `ensure_ascii=False`, encoded UTF-8. The genesis record's
`prev_hash` is 64 zero characters. Verification recomputes exactly this;
any other serialisation is a different (invalid) chain.
Append-only; hash chain makes truncation/tampering detectable.
**Torn tail**: a torn/partial last line (crash mid-append) is truncated
**only by a write-capable command**, under the audit flock, before its
first append; the truncating writer then appends `audit.tail_truncated`
recording `truncated_bytes` and `lost_seq_range`
(`[first_lost_seq, last_lost_seq]` when the torn fragment's seq is
parseable, else `[last_valid_seq + 1, null]`); **seq is then reused**:
the next event's seq is `last_valid_seq + 1` (the truncation event
itself takes that seq), so the chain has no gap and the lost range is
on record. **Write-capable commands are exactly** (closed enumeration,
cycle 3): `bootstrap`, `run`, `resume <id>`, `pause`, `stop`,
`mode <MODE>` (set), `policy set`, `rollback` (without `--list`), and
`doctor` (every form — plain `doctor` is write-capable: it truncates a
torn tail first, then checks, writes `doctor-last.json`, and appends
`doctor.checked`; see DoctorRecord). The AI `policy_revise` action is
likewise a write-capable internal writer. **Read-only commands** —
`status`, `audit`, `policy show`, `mode` (show), `rollback --list`,
`resume` (no ID, list) — never truncate and never append: `audit`
reports the torn tail as a warning and renders the valid prefix;
`status` reports it in its output. A corrupt non-tail line is a hard
integrity error (doctor names it; no command truncates it away).
Material events fsync before the action they describe proceeds. Appends
from concurrent CLI invocations are serialised by an exclusive `flock`
on `state/audit.lock`: read tail (`seq`, `prev_hash`) + append + fsync-if-
material all happen inside the lock, so `seq` allocation and the hash
chain cannot race (plan.md cross-process mechanics). **Material
(fsync) events**: `bootstrap.*` selection/readiness including
`bootstrap.shadow_evaluation` (probe-set version, per-probe pass/fail,
retry/infra-vs-model failure), `goal.*` lifecycle
transitions, `action.classified` when classification ≠ routine,
`action.approved`/`action.denied`/`action.queued`, `policy.revised` /
`policy.revision_refused` (there is no separate `mode.changed` event — a
mode change is `policy.revised` with `detail.key = autonomy_mode`),
`recovery.*` (point created/verified, promote, rollback, safe-mode),
`gap.recorded`, `budget.override`, `goal.pause_requested`,
`goal.stop_requested`, `goal.paused`, `goal.stopped`,
`recovery.point_failed`, `recovery.rollback_failed`,
`goal.resumed`, `goal.interrupted`, `goal.claim_lost`,
`audit.tail_truncated`, `backend.daemon_started` /
`backend.daemon_stopped`, `routing.fallback`,
`routing.shadow_evaluation`, `routing.fallback_failed`. Routine action
completions and progress events append without fsync.

**Closed event-name enumeration** — `event` is exactly one of these;
adding an event is a schema change to this list, never an ad-hoc string.
Required `detail` keys per event (minimal schema; extra keys allowed):
`bootstrap.started` {offline, preset_override}, `bootstrap.preset_rejected`
{preset_id, reasons[]}, `bootstrap.backend_rejected` {preset_id,
backend_id, reason}, `bootstrap.selected` {preset_id, backend_id,
model_id, effective_value_sources}, `bootstrap.shadow_evaluation`
{probe_set_version, probes[{id, passed, retries, failure_kind}],
metrics}, `bootstrap.ready` {preset_id, recovery_point_id},
`bootstrap.safe_limited` {reasons[]}, `bootstrap.failed` {reason, previous_retained},
`backend.daemon_started` {backend_id, pid, endpoint, started_by},
`backend.daemon_stopped` {backend_id, pid, stopped_by},
`goal.submitted` {cwd, mode_override}, `goal.claimed` {claim_generation}, `goal.pause_requested`
{requested_by}, `goal.stop_requested` {requested_by} (each appended
only when the flag write succeeds and newly sets the flag — a
maintenance-timeout flag write appends nothing and sends no SIGTERM,
plan.md; `goal.paused`/`goal.stopped` record the flag taking effect),
`goal.planned` {work_unit_ids[]}, `goal.paused` {pause_reason},
`goal.resumed` {from_status}, `goal.stopped` {requested_by},
`goal.verified` {evidence[]}, `goal.failed` {blocking_step},
`goal.blocked` {blocking_step}, `goal.interrupted` {previous_owner_pid,
claim_generation}, `goal.claim_lost` {claim_generation},
`action.classified` {action_id, classification}, `action.queued`
{action_id, classification}, `action.approved` {action_id, granted_by},
`action.denied` {action_id, denied_by}, `action.executed` {action_id,
exit_code}, `policy.revised` {key, old, new, actor_kind},
`policy.revision_refused` {key, reason, actor_kind} (`actor_kind`:
`operator` | `ai` — an operator `policy set`/`mode set` whose
recovery point fails is refused under this event too, cycle 4),
`budget.override` {key, old, new, justification, granted_by}
(grant paths: Policy budget-override grant path), `budget.exhausted` {key, consumed, limit},
`routing.fallback` {from_preset_id, to_preset_id, capability,
failure_count, recovery_point_id, acceptance},
`routing.shadow_evaluation` {from_preset_id, to_preset_id, capability,
probe_set_version, probes[{id, passed, retries, failure_kind}], passed},
`routing.fallback_failed` {from_preset_id, to_preset_id, capability,
reason}, `gap.recorded` {capability, needed},
`recovery.point_created` {point_id, reason, git_tag, git_commit,
manifest_hash, acceptance}, `recovery.point_verified` {point_id,
manifest_hash, git_commit} (the manifest hash and commit in audit are
what reconciled verification checks a restored snapshot against —
RecoveryPoint identity below), `recovery.point_failed` {point_id,
reason, operation, detail} (recovery-point creation/verification
failed; `point_id` is the allocated, burned id or `null` if allocation
itself failed; the operation that needed the point aborted before
its change), `recovery.rollback_failed` {to_point_id, step, reason,
compensated, safe_mode_entered},
`recovery.promoted` {point_id, generation_id, flow},
`recovery.rollback` {to_point_id, reconciled_goal_ids[]},
`recovery.safe_mode_entered` {reason, entered_by},
`recovery.safe_mode_cleared` {cleared_by}, `audit.tail_truncated`
{truncated_bytes, lost_seq_range}, `doctor.checked` {problems[],
advisories[]}. The `acceptance` value above is
`{kind, passed, detail}` — the acceptance-check result for the change
the point guards (or, for bootstrap's post-selection point, for the
selection itself), recorded in `recovery.point_created` itself so
SC-003 is checkable from that one event. `recovery.promoted` is emitted
on **every promotion flow** — a generation swap installing a candidate
or restored configuration: `flow` is exactly one of `bootstrap` |
`routing` | `policy` | `rollback`, and `point_id` is the guarding
recovery point (the pre-change point for routing/policy, the new
post-selection point for bootstrap, the target point for rollback).
Every event also carries the envelope fields above (`seq`, `ts`, `actor`,
`goal_id`/`work_unit_id` or null, `evidence[]`, `outcome`, `prev_hash`,
`hash`).

## RecoveryPoint (SQL `recovery_points` + FS snapshot dir) — FR-011/017

`id` (`S0`, `S1`, …), `created_at`, `reason` (closed enum:
`bootstrap` | `policy_change` | `routing_fallback` | `catalog_change`),
`git_tag` (**`teli-rp-<id>`**, e.g. `teli-rp-S0`), `git_commit`,
`state_snapshot_path` (state-dir-relative, `snapshots/<id>`),
`manifest_hash` (SHA-256 of the snapshot `manifest.json` file bytes;
`null` until the manifest is written), `verified` (bool, live-DB row
only — identity/reconciliation below), `verified_at` (timestamp or
`null`), `config_ref` (the snapshot config's `preset_id`),
`schema_version` (this row's record format, 1), and
`snapshot_schema_version` (schema version of the snapshotted
config/policy/DB — the field the rollback downgrade check compares;
cycle 4 splits these two, which were one ambiguous field).

**Identity allocation and verified reconciliation (cycle 4, normative)**.
Recovery-point ids are allocated by a monotonic allocator that lives
**outside any single restored DB**, because rollback restores an older
DB whose rows do not know about later points. Allocation happens
under the **exclusive maintenance lock** (every point creation already
runs in an exclusive section) and scans **all** of: the live DB's
`recovery_points` ids, the `snapshots/S<n>` directory names, the git
tags `teli-rp-S<n>`, and the audit log's `recovery.point_created` /
`recovery.point_verified` / `recovery.point_failed` point ids. The
allocated id is `S<max + 1>` over every `S<n>` found in any source
(`S0` only when no source contains any point). **An allocated id is
never reused** — not after a failed creation, a corrupt snapshot, a
deleted snapshot directory, or a rollback to an earlier point: the
first act after allocation, still under the lock, is creating the
`snapshots/<id>/` directory as the reservation, so even a crash
mid-creation leaves a trace the next scan sees; an incomplete
reservation directory is listed as an unverified point, refused by
rollback, reported by doctor as an advisory, and its id is burned.
Creation order is exactly: (1) allocate + reserve directory;
(2) insert the `recovery_points` row into the **source generation's
live DB** with `verified = false`, `manifest_hash = null`,
`verified_at = null` and every other field final; (3) checkpoint that
DB into the snapshot (so the snapshot DB contains the point's own
self-row with `verified = false` — it is immutable thereafter and is
never updated inside the snapshot); (4) write the remaining snapshot
files and `manifest.json` (format below), compute `manifest_hash`;
(5) create git tag `teli-rp-<id>` at `git_commit` (a pre-existing tag
fails creation — the id is burned, never retagged); (6) verify by
re-hashing every snapshot file against the manifest and checking the
tag resolves to `git_commit`; (7) on acceptance + verification pass,
update the **live DB row only** to `verified = true`,
`manifest_hash`, `verified_at`, then append
`recovery.point_created` (with `manifest_hash`, `git_commit`, and the
acceptance result) and `recovery.point_verified`. On any failure in
(3)–(6) the live row stays `verified = false`, `recovery.point_failed`
is appended, and the operation that needed the point aborts before
its change.
**Considered verified** (what rollback accepts, `--list` reports, and
doctor re-hashes) is a derived predicate, not the row flag alone: a
point is considered verified exactly when (a) its snapshot files
re-hash to its `manifest.json` entries and the SHA-256 of that
manifest file equals a `manifest_hash` recorded **outside** the
snapshot — the live DB row's `manifest_hash` with `verified = true`,
or, for a restored snapshot whose self-row necessarily reads
`verified = false`, the `manifest_hash` in the audit
`recovery.point_verified` (or `recovery.point_created`) event for
that id — **and** (b) the audit acceptance result for the point
passed, **and** (c) tag `teli-rp-<id>` exists and resolves to the
recorded `git_commit`. A snapshot self-row with `verified = false`
therefore does **not** make its own point unverified after a restore,
and a live row with `verified = true` does not make a corrupt
snapshot verified. After a rollback swap, reconciliation updates the
restored DB's self-row for the target point to `verified = true` with
the audit-recorded `manifest_hash` (the snapshot copy is untouched).
Point listing is the **union** of live-DB rows, snapshot directories,
git tags, and audit point events, so points created after a rollback
target remain listed (and allocatable-around) even though the
restored DB has no rows for them; fields for a point with no live row
come from its audit events and snapshot manifest. With no audit
acceptance/manifest record, a point is unverified however intact its
files look.

**Snapshot manifest format (cycle 4)**: `snapshots/<id>/manifest.json`
is `{schema_version: 1, point_id, created_at, reason, git_tag,
git_commit, config_ref, snapshot_schema_version, files: {<name>:
{sha256, size_bytes}}}` covering exactly `config.json`, `policy.json`,
`catalog-manifest.json`, `teli.db`, `host-profile.json` (the manifest
excludes itself, like the catalog manifest). `manifest_hash` is the
lowercase hex SHA-256 of the manifest file's exact bytes as written
(UTF-8 JSON, keys sorted, separators `(",", ":")`, trailing newline);
verification re-hashes the file bytes and every listed file, and a
listed file missing, an unlisted file present (other than the
manifest itself), or any hash/size mismatch makes the point
unverified.

**State layout (normative)**:
```text
<state-dir>/
  current -> generations/<gen-id>/   # symlink, swapped atomically
  generations/<gen-id>/              # live generation
    config.json  policy.json  teli.db  host-profile.json
  snapshots/S<n>/                    # immutable recovery-point snapshot
    config.json  policy.json  teli.db  host-profile.json
    catalog-manifest.json            # copy of catalog/manifest.json + catalog_version
    manifest.json                    # per-file SHA-256 of the snapshot set
  audit.jsonl  audit.lock  maintenance.lock  run.pid
  artifacts/<hash[:2]>/<hash>        # content-addressed, retained across rollback
  daemon.json  safe-mode.json  doctor-last.json  readiness.json
  policy.json                        # pre-bootstrap only; adopted+removed by first bootstrap
```
Config, policy, and DB are always read/written **through `current/`** —
and **`current` is re-resolved on every write transaction** (cycle 3):
no process caches a resolved generation path or an open DB connection
across a generation swap; each DB write (claim, heartbeat refresher,
pause/stop flag, goal-state/step-boundary write) resolves `current`
fresh, opens that generation's DB, writes under a shared maintenance
lock, and closes (plan.md lock protocol). A snapshot is a copy, never
the live files, so live writes never mutate a recovery point.
**Generation carry-over (normative)**: a new generation is never built
empty and never edited into the live one. For bootstrap, routing
fallback, and policy change it is **copy-forward**: `teli.db` (SQLite
backup-API checkpoint), `policy.json`, and `host-profile.json` are
copied from the current generation (recovery-point records live in the
DB and so copy forward with it; snapshot directories live outside
generations and are retained untouched), then exactly the changed file
is replaced — `config.json` for bootstrap/routing (bootstrap also
replaces `host-profile.json` with the fresh probe), `policy.json` for a
policy change (config carried unchanged). Policy is replaced from
fresh defaults **only** when no policy exists yet (first bootstrap with
no adopted pre-bootstrap policy); otherwise the carried policy is the
policy. For rollback/promotion from a point, the new generation is a
copy of that point's snapshot set instead of copy-forward. In every
flow the candidate generation is built in a temp directory
(`generations/.tmp-<gen-id>`), acceptance checks run against it there
(shadow probes likewise run in their own temp workspace and complete
before install), it is renamed to `generations/<gen-id>` and fsynced,
and only then is `current` swapped (tmp symlink + rename + fsync of
the state dir) under the exclusive maintenance lock. A failure before
the swap removes the temp generation and changes nothing live. The
previous generation is retained until the next successful swap, then
generations older than the previous one are pruned (current + previous
only).

**Snapshot set**: `config.json`, `policy.json`, `catalog-manifest.json`,
`teli.db` (SQLite backup-API checkpoint, not a file copy of a live WAL),
`host-profile.json`, plus `manifest.json` hashing them. **Audit is never
snapshotted and never rolled back** — `audit.jsonl` is append-only across
rollback; the rollback itself appends `recovery.rollback`. **Artifacts
are retained** (content-addressed; orphans after rollback are harmless
and remain citable evidence).

**First-point semantics**: the first point ever allocated is `S0`
(allocator above; if a burned reservation from a failed attempt
exists, the first successful point is `S<n>` with n > 0 and no `S0`
ever appears — ids are never reused to fill the gap). Bootstrap's
point is taken after config+policy are written to a new generation,
`current` is swapped, and shadow evaluation has already passed
(plan.md Bootstrap), following the creation order above. If point
creation fails, bootstrap rolls the `current` swap back (first
bootstrap: no config remains; re-bootstrap: the previous
generation/readiness is intact), exits 1, audited
(`recovery.point_failed` + `bootstrap.failed`). **Re-bootstrap
allocates the next `S<n>`** by the same scan; no point is ever
recreated or overwritten.
A recovery point created *before* a change (policy set, mode set, routing
fallback, catalog-affecting change) snapshots the pre-change live state;
bootstrap's point snapshots the post-bootstrap known-good state;
`reason` records which.

**Rollback order and compensating actions (normative, cycle 3)**:
rollback runs under the exclusive maintenance lock in exactly this
order: (1) interlock checks inside the lock (active goal refuses;
queued/paused/blocked refuse unless `--force`); (2) dirty-tree check on
Teli's checkout (refuse exit 2, paths listed); (3) target point
verified — snapshot manifest re-hashed, unverified points refused
exit 2; (4) **schema-version check before any checkout**: the supported
schema version is read from the point's tag without checking it out —
`git show teli-rp-<id>:src/teli/__init__.py` and parse its
`SCHEMA_VERSION = <int>` constant (that constant's location is
normative) — and if the point's `snapshot_schema_version` is newer than the
tagged code supports, refuse exit 2 (no silent downgrade, nothing
touched); (5) record the pre-rollback HEAD (branch name if on one, else
commit) and the pre-rollback `readiness.json`/`safe-mode.json`
contents; (6) build the candidate generation from the snapshot in a
temp directory; (7) check out the point's tag `teli-rp-<id>` as a
detached HEAD in Teli's checkout; (8) swap `current` to the candidate
generation; (9) reconcile the restored DB (below); (10) write
`readiness.json` (`ready`, restored preset) and clear safe mode;
(11) audit `recovery.rollback` + `recovery.promoted`
(`flow: rollback`). **Compensating actions on failure**: failure at
steps 1–6 changes nothing (temp generation removed). Checkout failure
at 7: restore the recorded pre-rollback HEAD, remove the temp
generation, exit 1. Swap failure at 8: check the pre-rollback HEAD back
out, `current` unchanged, exit 1. Failure at 9–10 after the swap: swap
`current` back to the previous generation, check the pre-rollback HEAD
back out, restore the recorded readiness/safe-mode files, exit 1. Every
compensation is best-effort and audited; if a compensating action
itself fails, or integrity is otherwise in doubt, safe mode is entered
and the report says so. Audit is never rolled back at any step.

**No points**: `rollback --list` with no points is exit 0 with
`points: []`; a rollback (default or `--to`) when no point is
considered verified refuses exit 2, `error.code =
no_recovery_point` (contracts/cli.md) — distinct from an unknown or
unverified `--to` id. In safe-limited with no config and no points
this is the expected state, not corruption.
**Rollback reconciliation**: after the generation swap, the restored DB
is reconciled before any goal runs: the target point's self-row is
updated to `verified = true` with the audit-recorded `manifest_hash`
(identity above); goals in `planning`/`running` in the
restored DB become `blocked`/`interrupted` (claim fields cleared,
generation incremented); goals that existed only in the pre-rollback DB
(created after the point) are **not** recreated — they are listed in the
rollback report (found by scanning audit `goal.submitted` after the
point) and remain visible in audit history. Rollback refuses while
`queued`/`paused`/`blocked` goals exist unless `--force` is given, in
which case they are listed before proceeding (contracts/cli.md).

**Acceptance check per change kind** (recorded before promotion, SC-003;
the result rides in `recovery.point_created`'s `detail.acceptance`, and
`recovery.promoted` marks the swap): policy change → schema +
cross-field validation of the candidate policy, then the
**side-effect-free candidate check** (`check_candidate_generation`,
SafeMode/DoctorRecord below — not plain `doctor`, which writes) run
against the candidate generation in its temp directory before the
swap (never an in-place edit of the live generation, and never
"promote then check"); config/bootstrap change →
shadow-evaluation probe set passes on the selected preset/backend
(routing fallback: candidate validation + acquire verification recorded
at point creation, shadow result in `routing.shadow_evaluation` before
the swap); catalog change → manifest hash verification of every catalog
file; code change (rollback checkout) → schema-version compatibility
check above. A failed acceptance check aborts the change before
promotion.

## DaemonRecord (JSON: `state/daemon.json`) — daemon ownership

`daemon.json` is `{schema_version, daemons: {<key>: DaemonRecord}}`
where **the key is `"<backend_id>@<endpoint>"`** (cycle 3) — ownership
is keyed by backend **and** endpoint, never a single slot. A
DaemonRecord is `backend_id`, `pid`, `process_start_time`, `endpoint`,
`started_by` (`teli` — only daemons Teli started **from this state dir**
are ever recorded), `started_at`. A backend/endpoint change **adds** a
record under its own key; it never overwrites another backend's or
endpoint's record (restarting the same backend at the same endpoint
updates that one key). A Teli-started daemon **persists across
invocations** and is left running after bootstrap/goals (`stop()`
unloads the model, e.g. Ollama `keep_alive=0` — it does not stop the
daemon). Teli stops a recorded daemon only on explicit operator action
(`teli doctor --stop-daemon`, pid + start-time verified, audited
`backend.daemon_stopped`). **A reachable daemon with no record in this
state dir's map is external** — operator-started, or started by Teli
under a *different* state dir; the two are indistinguishable from here
and are treated identically: reported as `started_by: external`, never
adopted into the map, and **never killed by Teli under any path**.
`--stop-daemon` refuses (exit 2) while a goal is active
(`planning`/`running`) in this state dir, and its output always warns
that other state dirs' use of the daemon cannot be seen from here. A
record whose pid is dead/start-time mismatched is stale; that key
alone is cleared **only by a write-capable command** (closed
enumeration, AuditEvent) that reads the daemon map, under the daemon
lock (plan.md writer matrix) — read-only commands (`status` included)
report it as unreachable/`started_by: null` and never clear it.
**Endpoint provenance and normalisation (cycle 4, normative)** — the
endpoint in the key and in the contracted daemon object comes from
exactly one source per backend, resolved at bootstrap/routing
selection and recorded in `OperatingConfiguration.backend_endpoint`;
later environment changes do not move a configured endpoint (only
re-bootstrap or a routing swap re-resolves it):
`ollama` — `$OLLAMA_HOST` if set at selection time, else the default
`http://127.0.0.1:11434`; normalised by prepending `http://` when no
scheme is present and stripping any trailing `/`; startable only when
the normalised host is loopback (`127.0.0.1`/`localhost`/`::1`).
`api` — `Policy.api_endpoint` (normalised: trailing `/` stripped;
`https` required, `http` accepted only for a loopback host), recorded
in config at selection; a later `policy set api_endpoint` applies at
the next backend `start()` and the daemon object then reports the
policy value. `llama.cpp`/`vllm` — adapter-managed per-model server
child on an ephemeral loopback port chosen at `start()`;
`backend_endpoint` is `null`, no `daemon.json` record is ever written
(the child is model unload, not daemon ownership), and the daemon
object reports `endpoint: null`, `pid: null`, `started_by: null`,
`reachable` = whether that child is currently serving, `startable` =
binary present and version in range. `mlx`/`stub` — in-process;
`endpoint: null`, `pid: null`, `started_by: null`, `startable:
false`, `reachable: true` when selected (`stub` is test-only).
`api` daemon object: `endpoint` = normalised policy endpoint or
`null`, `reachable: null` (status/doctor never probe the API — no
network call is made to answer), `startable: false`, `started_by:
null`, `pid: null`. `teli status`/`doctor` show daemon
reachability + ownership in the contracted daemon object
(contracts/cli.md); `doctor` reports down-but-startable without
starting it (a reachability probe is a one-off check, never a daemon
start).

## Readiness (JSON: `state/readiness.json`) — persisted readiness

`{schema_version, state, reasons[], at, preset_id}` where `state` is
exactly `ready` | `safe-limited`, `reasons[]` is a (possibly empty)
list of strings, `at` is the timestamp of the write, and `preset_id`
is the ready preset's id or `null` when `safe-limited`. The file lives
**outside any generation** (like `safe-mode.json`) and is written
atomically (tmp + fsync + rename + fsync dir) by exactly these events:
bootstrap success (`ready`, after the generation swap and recovery
point verification), bootstrap exhaustion with no previous ready
configuration (`safe-limited`, reasons = the exhaustion reasons), a
successful routing fallback (`ready`, new `preset_id`), and a
successful rollback (`ready`, restored preset). **Failure leaves it
untouched** (normative): a failed or exhausted **re**-bootstrap with a
previous ready configuration leaves the previous readiness and config
fully intact — the system stays `ready` on the old preset, the message
says the previous configuration was retained, and the exit code is 1
(exit 3 is only for a bootstrap whose *resulting* state is
safe-limited, i.e. no previous ready configuration existed; if the
previous state was already safe-limited, exhaustion leaves the record
unchanged and exits 3). Safe mode is **not** a readiness state: it is
the separate `safe-mode.json` overlay below. **Effective readiness**
(what `status` reports and `run`/`resume` enforce) is derived with
exactly this precedence: `safe-mode` (safe-mode.json present) >
the `readiness.json` state (`ready` | `safe-limited`) >
`unbootstrapped` (no readiness record and no `current/config.json`).
A config with a missing/corrupt readiness record is an integrity
problem (doctor, below): effective readiness is then `safe-limited`
with reason `readiness_record_missing` (or
`readiness_record_corrupt`), never silently `ready`, and `run`/
`resume` refuse exit 3, `error.code = safe_limited`, with that reason
in `details.reasons[]` and no goal persisted/changed — a ready
*record* is required to run, a config alone is not readiness. A
`safe-limited` record beside an existing config (not producible by
the flows above) is likewise an integrity problem and effective
readiness stays `safe-limited` until a successful bootstrap/rollback
rewrites the record.
`status` distinguishes the layers: it reports the effective readiness
plus the persisted record and the safe-mode overlay separately
(contracts/cli.md). Run/resume refusals: `unbootstrapped` exit 2,
`safe-limited`/`safe-mode` exit 3 — and a refused `run` persists **no
goal** (contracts/cli.md).

## SafeMode / DoctorRecord (JSON: `state/safe-mode.json`, `state/doctor-last.json`)

Safe mode is distinct from safe-limited (bootstrap exhaustion): it is the
integrity-failure state, an overlay on top of the persisted readiness
record above (entering/leaving safe mode never rewrites
`readiness.json`). `safe-mode.json` {`schema_version`, `entered_at`,
`reason`, `entered_by` (`doctor` | `rollback` | `bootstrap` |
`operator`)} exists only while in safe mode. Entry: **only** on a failed
**integrity** check in `doctor`, a failed rollback, a failed
re-bootstrap that leaves integrity in doubt, or explicit operator
`teli doctor --safe`. A stale claim alone never enters safe mode —
reclaim happens first, and safe mode is entered only if the subsequent
integrity check fails. Exit: `teli doctor --clear-safe` when no
integrity problems remain, or a successful rollback/bootstrap. In safe
mode, `run`/`resume` refuse with exit 3 (no goal persisted); status/
audit/doctor/rollback work. `doctor-last.json` {`schema_version`,
`checked_at`, `healthy`, `problems[]`, `advisories[]`} is the recovery
core's heartbeat record: the recovery heartbeat is the active goal's
claim heartbeat (when a goal is active) plus this last-doctor record —
there is **no separate heartbeat file**. With no active goal, heartbeat
is not-applicable, never "stale".

**Doctor check classification (normative, cycle 3)**: every doctor check
is exactly one of **integrity** or **advisory**, and each reported entry
is `{check, severity, detail, remedy}`. Integrity checks: catalog
manifest hashes (mismatch/missing/unlisted file), audit hash-chain
verification (corrupt non-tail line or hash mismatch), snapshot
manifest re-hash for every verified recovery point, config/policy
schema + cross-field validity, readiness record present and valid when
a config exists, DB `integrity_check`, `current` symlink resolves to a
complete generation. Advisory checks: daemon down-but-startable,
daemon unreachable/external, model not resident, stale claim awaiting
reclaim, unverified recovery points present, disk headroom below the
state ceiling but approaching it, stale pre-bootstrap `policy.json`
beside a live generation, torn audit tail (doctor truncates it first —
below — and reports the truncation as an advisory). **Healthy means
exactly: zero integrity problems.** Advisories never make doctor
unhealthy and never change its exit code (0 healthy even with
advisories; 1 iff an integrity problem exists), never block
`--clear-safe`, and never enter safe mode; a down-but-startable daemon
is advisory, full stop. Doctor is a **write-capable command**: it
truncates a torn audit tail under the audit flock before checking
(appending `audit.tail_truncated`), then runs checks, writes
`doctor-last.json`, and appends `doctor.checked` — truncate-then-report,
so the report describes the state after the truncation it performed.
**Doctor lock protocol (cycle 4, normative)** — lock ordering is
maintenance → daemon → audit, never the reverse (plan.md):
plain `doctor` takes the maintenance lock **shared** (wait bound
120 s; timeout exits 2, `error.code = maintenance_timeout`, writing
nothing — no truncation, no `doctor-last.json`, no audit event), then
the audit flock for torn-tail truncation, runs checks against the
generation `current` resolves to under that shared hold (so no swap
can interleave), clears stale daemon keys under the daemon lock,
writes `doctor-last.json`, and appends `doctor.checked`. If plain
doctor finds integrity problems it must enter safe mode, which is a
state change a shared hold cannot make: it releases shared, acquires
**exclusive** (wait 120 s; no shared→exclusive upgrade), re-resolves
`current` and re-runs the integrity checks, and only then writes
`safe-mode.json` + `recovery.safe_mode_entered`; if the exclusive
acquisition times out, doctor still exits 1 naming the problems and
warns safe mode was **not** entered (retry is the operator's move).
`doctor --safe` takes **exclusive** from the start (wait 120 s, else
exit 2 writing nothing), truncates a torn tail, runs checks, writes
`safe-mode.json` (`entered_by: operator`) regardless of the check
result, writes `doctor-last.json`, audits `doctor.checked` +
`recovery.safe_mode_entered`, and exits 0 (safe mode applied) with
`healthy` reporting the checks honestly. `doctor --clear-safe` takes
**exclusive** (wait 120 s, else exit 2, safe mode untouched),
truncates, checks, and clears `safe-mode.json` + audits
`recovery.safe_mode_cleared` only on zero integrity problems
(exit 0); on any integrity problem it exits 1 and safe mode remains;
with no safe mode present it is a no-op exit 0 after checks.
`doctor --stop-daemon` takes **exclusive** (wait 120 s, else exit 2,
daemon untouched) so no claim can start a goal against the daemon
between the active-goal check and the kill: inside the lock it
re-resolves `current`, reads the config's backend@endpoint, refuses
exit 2 `goal_active` if a goal is `planning`/`running` in this state
dir, exit 2 `daemon_external` for a reachable daemon with no record
here, exit 2 `daemon_not_recorded` when no Teli-started record exists
for the current backend@endpoint; otherwise it verifies pid + start
time, SIGTERMs the daemon, waits up to 10 s, SIGKILLs if still
alive, clears that one map key under the daemon lock, and audits
`backend.daemon_stopped`.
**Candidate acceptance check (cycle 4, normative)**:
`check_candidate_generation(candidate_dir, catalog_dir)` is a pure,
side-effect-free function in the recovery core — it reads only the
candidate directory and the catalog, and **never** truncates an audit
tail, writes `doctor-last.json`, enters/clears safe mode, clears a
daemon record, removes a pidfile/policy file, starts a daemon, or
appends audit. Its candidate-scoped check list is exactly: candidate
`config.json`/`policy.json`/`host-profile.json` schema validity,
policy cross-field rules, candidate `teli.db` `integrity_check` and
row `schema_version` support, candidate `catalog-manifest.json`
equality with the repo catalog manifest, and (for a snapshot-copy
candidate) snapshot manifest re-hash. Pre-existing live-state checks
(audit chain, readiness record, safe-mode overlay, daemon
reachability, older recovery points, stale claims) are **not**
candidate checks and cannot fail a candidate. Plain `doctor` reuses
the same pure check functions over the live generation and adds the
live-only checks plus its writes.
**Doctor in safe-limited (cycle 4)**: with a `safe-limited` readiness
record and no config, doctor still runs: integrity checks are catalog
manifest hashes, audit chain (if an audit log exists), readiness
record validity, and snapshot re-hash for any considered-verified
point; absent config/DB/`current` is the expected safe-limited shape,
not an integrity problem; the daemon object is `null` and daemon
reachability is not checked. A corrupt readiness record, or a config
present beside a safe-limited record, is integrity (Readiness
above).

## ModelLock registry (JSON: `state/model-lock.json` + `state/model-lock.lock`)

One resident local model (FR-009). Ownership is an `flock` on
`model-lock.lock` held for the whole residency/switch; the registry
file is `{schema_version, owner_pid, owner_start_time, goal_id,
claim_generation, resident, acquired_at, updated_at}` where
`resident` is `{model_id, digest, backend_id, context_tokens}` or
`null` exactly during an unload→load transition (cycle 4). The owner
writes the registry atomically on acquire, on every resident
transition (`current → null → candidate` during a routing switch,
same owner throughout — the lock is never released between unload and
load), and removes it on release only if pid + start time still match
itself. A registry file whose flock is free or whose owner is
dead/start-time-mismatched is stale: read-only commands report no
resident model, and the next acquirer overwrites it. `status` reports
residency from this registry only when the owner verifies alive.

## GapRecord (SQL `gap_records`) — FR-014/015 (data only in v1)

`id`, `detected_at`, `capability`, `evidence[]` (audit seqs / artifact
hashes), `needed`, `existed`, `why_failed`, `acceptance_criteria`,
`status` (`open|deferred|addressed`). v1 records gaps (e.g. unsupported
capability requested, repeated verification failure); no evolution engine
acts on them yet (Principle III substrate).

## Relationships

Goal 1—n WorkUnit 1—n Action; Action/WorkUnit/Goal → Artifact (evidence);
AuditEvent references Goal/WorkUnit/Artifact by id/hash; OperatingConfiguration
references Preset + ModelRecord; RecoveryPoint references git commit +
snapshot; GapRecord references AuditEvents as evidence.

## Validation rules (from requirements)

- No model loads unless digest verified and license policy passes (FR-020).
- No promotion without verified recovery point + recorded acceptance check
  (FR-011, SC-003).
- No action executes with `approval = denied|queued` (FR-023).
- Audit `seq` strictly increases; `prev_hash` chain unbroken (FR-010).
- Budgets enforced before execution, not after (FR-021). A **step** is
  one model turn producing actions; deny/retry/replan turns count as
  steps, shadow-evaluation probes and verifier acceptance commands do not.
- Terminal goal states immutable (FR-007).
- A superseded claim owner (generation mismatch) performs no further
  actions and no goal-state writes (claim fencing, plan.md).
