# Data Model: Teli v1

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Entities from the spec's Key Entities, concretised for v1. Storage column:
**JSON** = file, **JSONL** = append-only audit, **SQL** = SQLite table,
**FS** = content-addressed artifact store. All records carry
`schema_version`. Timestamps are UTC ISO-8601. IDs are ULID-style strings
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
| `tier` | string | matched catalog tier, e.g. `gpu-8gb-avx2-laptop` |
| `unknowns[]` | list | facts probe could not determine (never assumed OK) |

Validation: probe output is facts only; interpretation (tier, envelope)
happens in catalog selection and is audit-logged separately.

## Catalog (JSON in repo: `catalog/`)

**Manifest**: `catalog_version`, `files{path: sha256}`, `generated_at`.
The manifest **excludes itself** from `files{}` (a file cannot carry its own
hash); every other catalog file is listed. Bootstrap verifies every listed
file hash before use (FR-020); an unlisted catalog file, or a listed file
missing on disk, fails catalog validation.

**ModelRecord**: `id`, `name`, `source` (registry + repo), `digest`
(sha256), `size_bytes`, `quantization`, `context_max`, `license`
(spdx + commercial_use bool + notes), `capabilities[]` (coding, planning,
vision…), `provenance[]` (benchmark, version, date, score, source URL),
`kv_bytes_per_token` (int, KV-cache bytes per context token for this model
at its catalogued precision — the validator's KV term, below),
`runtime_requirements` (eligible_backends[] — a **constraint** intersected
with the preset's authoritative ordered list, never a second preference
order — `gpu_resident_bytes` (weights bytes resident in VRAM; = `size_bytes`
unless hybrid offload), `cpu_ram_mib` when hybrid
offload, required backend features from the closed vocabulary:
`hybrid_offload`, `kv_cache_control`, `structured_output`,
`tool_calling`, `vision_input`, `long_context`; unknown feature names
fail catalog validation).

**Preset** (operating configuration candidate): `id`, `tier`,
`control_model` (ModelRecord id), `context_tokens`,
`budgets` (per-key **caps**, not defaults — see Policy budget precedence), `requires[]` (runtime names),
`eligible_backends[]` (**authoritative ordered preference list** —
validator intersects with `ModelRecord.runtime_requirements.
eligible_backends[]`, then eliminates by policy → availability → memory
fit → required features and picks the first survivor; research.md R-03.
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
`ModelRecord.runtime_requirements` required features — the validator's
required-features elimination checks required ⊆ provided),
`supported_version_range` (semver range the adapter is known to work
with; syntax: comma-separated AND of comparators, e.g. `">=0.30.0,<1.0.0"`,
`">=0.3.0"`; a probed version outside it is unavailable, reason recorded;
**`null` = not applicable** — exactly the `api` and `stub` records, which
have no local binary version), `daemon` (closed enum:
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
`probe_set_version`, `probes[]`, each probe: `id`, `kind`
(`structured-output` | `tool-call` | `coding`), `prompt` (or `fixture`
path inside the catalog for the coding probe), `timeout_seconds`
(default 120), and `check` — the deterministic check, represented as
`{kind: json_schema, schema: {...}}` for structured-output,
`{kind: tool_envelope, envelope_schema: {...}, expect_kind: <action kind>}`
for tool-call, or `{kind: pytest_fixture, fixture: <path>,
test_command: "pytest -q", expect_exit: 0}` for coding. `check.kind` is
exactly that closed enum; an unknown check kind fails catalog validation.
This is the shadow-evaluation admission
set (plan.md Bootstrap step 4); its version is recorded in
`bootstrap.shadow_evaluation`.

**Profile/Tier**: `id`, match rules (min VRAM, ISA, RAM), `preset_chain[]`
(ordered fallback — **the sole chain definition**; presets carry no
fallback pointer of their own), `envelope` (usable VRAM budget, KV
headroom).

**Validator fit formulas (exact, normative)** — all byte counts converted
to MiB by `/ 1048576`; no term is counted twice:
- `kv_mib = ceil(Preset.context_tokens * ModelRecord.kv_bytes_per_token / 1048576)`
- `desktop_reserve_mib = max(HostProfile.gpu[].vram_used_mib at probe, 512)`
- `usable_vram_mib = vram_total_mib - desktop_reserve_mib - 1024`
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
digest), `backend`, `context_tokens`, `autonomy_mode`, `allow_api` (bool,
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

## Policy (JSON: `state/current/policy.json` — snapshotted into recovery points, never committed to git; the git tag in a recovery point versions code, the snapshot versions policy)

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
independent of the selected preset; written by bootstrap or by pre-bootstrap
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
FR-008).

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

State transitions: queued → planning → running ⇄ paused/blocked →
verified | failed | stopped; queued/paused/blocked → stopped directly.
**Stale-claim reclaim**: on a claim attempt, a `planning`/`running` goal
whose claim owner is dead (pid gone or `claim_owner_start_time` mismatch)
or whose `claim_heartbeat_at` is older than 120 s transitions to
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

`seq` (monotonic), `ts`, `actor` (`operator|control|recovery|system`),
`event` (dotted name, e.g. `bootstrap.preset_rejected`,
`action.approved`, `goal.verified`, `recovery.rollback`), `goal_id`,
`work_unit_id`, `detail` (structured), `evidence[]` (artifact hashes),
`outcome`, `prev_hash`, `hash` (sha256 of canonical record + prev_hash).
Append-only; hash chain makes truncation/tampering detectable.
**Torn tail**: a torn/partial last line (crash mid-append) is truncated
**only by a write-capable command** (one that appends audit events),
under the audit flock, before its first append; read-only commands
(`teli audit`, `teli status`, `teli doctor`) never truncate — `audit`
reports the torn tail as a warning and renders the valid prefix,
`doctor` names it as a problem (exit 1) with the remedy "any
write-capable command truncates it". The truncating writer appends
`audit.tail_truncated` recording `truncated_bytes` and `lost_seq_range`
(`[first_lost_seq, last_lost_seq]` when the torn fragment's seq is
parseable, else `[last_valid_seq + 1, null]`); **seq is then reused**:
the next event's seq is `last_valid_seq + 1` (the truncation event
itself takes that seq), so the chain has no gap and the lost range is
on record. A corrupt non-tail line is a hard integrity error. Material
events fsync before the action they describe proceeds. Appends from
concurrent CLI invocations are serialised by an exclusive `flock` on
`state/audit.lock`: read tail (`seq`, `prev_hash`) + append + fsync-if-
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
`gap.recorded`, `budget.override`, `goal.paused`, `goal.stopped`,
`goal.resumed`, `goal.interrupted`, `goal.claim_lost`,
`audit.tail_truncated`, `backend.daemon_started` /
`backend.daemon_stopped`, `routing.fallback`. Routine action completions
and progress events append without fsync.

**Closed event-name enumeration** — `event` is exactly one of these;
adding an event is a schema change to this list, never an ad-hoc string.
Required `detail` keys per event (minimal schema; extra keys allowed):
`bootstrap.started` {offline, preset_override}, `bootstrap.preset_rejected`
{preset_id, reasons[]}, `bootstrap.backend_rejected` {preset_id,
backend_id, reason}, `bootstrap.selected` {preset_id, backend_id,
model_id, effective_value_sources}, `bootstrap.shadow_evaluation`
{probe_set_version, probes[{id, passed, retries, failure_kind}],
metrics}, `bootstrap.ready` {preset_id, recovery_point_id},
`bootstrap.safe_limited` {reasons[]}, `bootstrap.failed` {reason},
`backend.daemon_started` {backend_id, pid, endpoint, started_by},
`backend.daemon_stopped` {backend_id, pid, stopped_by},
`goal.submitted` {cwd, mode_override}, `goal.claimed` {claim_generation},
`goal.planned` {work_unit_ids[]}, `goal.paused` {pause_reason},
`goal.resumed` {from_status}, `goal.stopped` {requested_by},
`goal.verified` {evidence[]}, `goal.failed` {blocking_step},
`goal.blocked` {blocking_step}, `goal.interrupted` {previous_owner_pid,
claim_generation}, `goal.claim_lost` {claim_generation},
`action.classified` {action_id, classification}, `action.queued`
{action_id, classification}, `action.approved` {action_id, granted_by},
`action.denied` {action_id, denied_by}, `action.executed` {action_id,
exit_code}, `policy.revised` {key, old, new, actor_kind},
`policy.revision_refused` {key, reason}, `budget.override` {key,
justification}, `budget.exhausted` {key, consumed, limit},
`routing.fallback` {from_preset_id, to_preset_id, capability,
failure_count, recovery_point_id}, `gap.recorded` {capability, needed},
`recovery.point_created` {point_id, reason, git_tag},
`recovery.point_verified` {point_id}, `recovery.promoted` {point_id},
`recovery.rollback` {to_point_id, reconciled_goal_ids[]},
`recovery.safe_mode_entered` {reason, entered_by},
`recovery.safe_mode_cleared` {cleared_by}, `audit.tail_truncated`
{truncated_bytes, lost_seq_range}, `doctor.checked` {problems[]}.
Every event also carries the envelope fields above (`seq`, `ts`, `actor`,
`goal_id`/`work_unit_id` or null, `evidence[]`, `outcome`, `prev_hash`,
`hash`).

## RecoveryPoint (SQL `recovery_points` + FS snapshot dir) — FR-011/017

`id` (`S0`, `S1`, …), `created_at`, `reason`, `git_tag`
(**`teli-rp-<id>`**, e.g. `teli-rp-S0`), `git_commit`,
`state_snapshot_path`, `manifest_hash` (hash of snapshot file manifest),
`verified` (bool, set only after re-hash check), `config_ref`,
`schema_version` (of the snapshotted config/policy/DB).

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
  daemon.json  safe-mode.json  doctor-last.json
```
Config, policy, and DB are always read/written **through `current/`**
(the symlink is resolved at open; the maintenance lock, plan.md, prevents
a swap mid-claim). A snapshot is a copy, never the live files, so live
writes never mutate a recovery point. Promotion/rollback creates a
**new generation** from the snapshot and swaps `current` (tmp symlink +
rename + fsync of the state dir); the old generation is retained until
the next successful bootstrap/rollback, then pruned.

**Snapshot set**: `config.json`, `policy.json`, `catalog-manifest.json`,
`teli.db` (SQLite backup-API checkpoint, not a file copy of a live WAL),
`host-profile.json`, plus `manifest.json` hashing them. **Audit is never
snapshotted and never rolled back** — `audit.jsonl` is append-only across
rollback; the rollback itself appends `recovery.rollback`. **Artifacts
are retained** (content-addressed; orphans after rollback are harmless
and remain citable evidence).

**S0 semantics**: S0 is created exactly once, by the first successful
bootstrap, in this order: config+policy written to a new generation →
`current` swapped → shadow evaluation already passed (plan.md Bootstrap)
→ S0 snapshot of that generation taken and verified → git tag
`teli-rp-S0`. If S0 creation fails, bootstrap rolls the `current` swap
back (first bootstrap: no config remains; re-bootstrap: the previous
generation/readiness is intact), exits 1, audited. **Re-bootstrap creates
`S<n>` with the next increment** (S0 is never recreated or overwritten).
A recovery point created *before* a change (policy set, mode set, routing
fallback, catalog-affecting change) snapshots the pre-change live state;
bootstrap's point snapshots the post-bootstrap known-good state;
`reason` records which.

**Rollback reconciliation**: after the generation swap, the restored DB
is reconciled before any goal runs: goals in `planning`/`running` in the
restored DB become `blocked`/`interrupted` (claim fields cleared,
generation incremented); goals that existed only in the pre-rollback DB
(created after the point) are **not** recreated — they are listed in the
rollback report (found by scanning audit `goal.submitted` after the
point) and remain visible in audit history. Rollback checks out the
point's git tag as a **detached HEAD** in Teli's checkout and refuses
(exit 2) if the snapshot `schema_version` is newer than the checked-out
code supports (no silent downgrade), if the tree is dirty, or if the
point is unverified (listed but not promotable). Rollback refuses while
`queued`/`paused`/`blocked` goals exist unless `--force` is given, in
which case they are listed before proceeding (contracts/cli.md).

**Acceptance check per change kind** (recorded before promotion, SC-003):
policy change → schema + cross-field validation of the new policy, then
`doctor` checks pass on the new generation; config/bootstrap change →
shadow-evaluation probe set passes on the selected preset/backend;
catalog change → manifest hash verification of every catalog file;
code change (rollback checkout) → schema-version compatibility check
above. A failed acceptance check aborts the change before promotion.

## DaemonRecord (JSON: `state/daemon.json`) — H1 ownership

`backend_id`, `pid`, `process_start_time`, `endpoint`, `started_by`
(`teli` | `operator`), `started_at`. Written when Teli starts a daemon
(e.g. `ollama serve`); a Teli-started daemon **persists across
invocations** and is left running after bootstrap/goals (`stop()` unloads
the model, e.g. Ollama `keep_alive=0` — it does not stop the daemon).
Teli never kills an operator-started daemon, and stops a Teli-started
one only on explicit operator action (`teli doctor --stop-daemon`,
pid + start-time verified, audited `backend.daemon_stopped`). A record
whose pid is dead/start-time mismatched is stale and cleared on next
check. `teli status` shows daemon reachability + ownership; `doctor`
reports down-but-startable without starting it (a reachability probe is
a one-off check, never a daemon start).

## SafeMode / DoctorRecord (JSON: `state/safe-mode.json`, `state/doctor-last.json`)

Safe mode is distinct from safe-limited (bootstrap exhaustion): it is the
integrity-failure state. `safe-mode.json` {`entered_at`, `reason`,
`entered_by` (`doctor` | `rollback` | `bootstrap` | `operator`)} exists
only while in safe mode. Entry: **only** on a failed integrity check in
`doctor`, a failed rollback, a failed re-bootstrap that leaves integrity
in doubt, or explicit operator `teli doctor --safe`. A stale claim alone
never enters safe mode — reclaim happens first, and safe mode is entered
only if the subsequent integrity check fails. Exit: `teli doctor
--clear-safe` after all checks pass, or a successful rollback/bootstrap.
In safe mode, `run`/`resume` refuse with exit 3; status/audit/doctor/
rollback work. `doctor-last.json` {`checked_at`, `problems[]`} is the
recovery core's heartbeat record: the recovery heartbeat is the active
goal's claim heartbeat (when a goal is active) plus this last-doctor
record — there is **no separate heartbeat file**. With no active goal,
heartbeat is not-applicable, never "stale".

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
