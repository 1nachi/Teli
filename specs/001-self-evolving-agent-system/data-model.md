# Data Model: Teli v1

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Entities from the spec's Key Entities, concretised for v1. Storage column:
**JSON** = file, **JSONL** = append-only audit, **SQL** = SQLite table,
**FS** = content-addressed artifact store. **Every record carries
`schema_version: 1`** (cycle 3, normative; carrier list completed
cycle 6): every JSON file's top-level object — host profile
(`HostProfile.schema_version`), config
(`OperatingConfiguration.schema_version`), policy
(`Policy.schema_version`), readiness (`Readiness.schema_version`),
daemon map (`DaemonRecord.schema_version` — the wrapper's field;
individual map entries carry no version of their own), safe-mode
(`SafeMode.schema_version`), doctor record
(`DoctorRecord.schema_version`), snapshot manifest, state-identity
record (`StateIdentityRecord.schema_version`), maintenance-holder
record (`MaintenanceHolderRecord.schema_version`), resume-jump
counter (`ResumeJumpCounter.schema_version`), pidfile
(`PidfileRecord.schema_version`), the legacy-unknown catalog
marker (`LegacyCatalogManifest.schema_version` — generation
carry-over below),
model-lock registry (`ModelLock.schema_version`), and every catalog
file — catalog files are wrapper objects, e.g. `models.json` is
`{schema_version, models[]}`, likewise `presets[]`/`profiles[]`/
`abilities[]`/`backends[]`, `probes.json` is
`{schema_version, probe_set_version, probes[]}` (`ProbeSet.schema_version`),
`manifest.json` is `{schema_version, catalog_version, files{},
generated_at}` (`Manifest.schema_version`); records *inside* a
catalog wrapper (`ModelRecord`, `Preset`, `Profile`, `Capability`,
`BackendRecord`) carry no `schema_version` of their own — the
wrapper's version versions them — every audit event
(`AuditEvent.schema_version`), every task/action/result envelope,
and every SQL row (`goals` `Goal.schema_version`, `work_units`
`WorkUnit.schema_version`, `actions` `Action.schema_version`,
`artifacts` `Artifact.schema_version`, `recovery_points`
`RecoveryPoint.schema_version`, `gap_records`
`GapRecord.schema_version` — each a `schema_version` column,
default 1). tasks.md cites every one of these carriers. A record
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
`llama_cpp_http`/`vllm_http`, the server binary (`llama-server` /
`vllm`) is present and executable and its version is in range (the
adapter starts the server per model as its own child; no pre-existing
daemon is required, and a server started by anyone else is never
adopted — DaemonRecord). For `mlx` there is **no daemon kind**:
MLX is **in-process** (cycle 5, the single semantics everywhere —
there is no `mlx_http`): availability is the `mlx` Python package
importable in Teli's environment, its version in
`BackendRecord.supported_version_range`, and the host platform
`darwin`/`arm64` (unified memory); on any other platform the backend
is unavailable with reason `platform_unsupported`. For `https_api`: `Policy.api_endpoint` configured **and** the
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
reason recorded; for `mlx` the probed version is the installed `mlx`
package version, parsed as semver like `ollama`/`vllm`;
**`null` = not applicable** — exactly the `api` and
`stub` records, which have no local version), `daemon` (closed enum:
`ollama_http` | `llama_cpp_http` | `vllm_http` | `https_api`
| `null`; `null` = in-process/no daemon, exactly the `mlx` and
`stub` records; the mapping id → daemon kind is fixed —
`ollama`→`ollama_http`, `llama.cpp`→`llama_cpp_http`,
`vllm`→`vllm_http`, `api`→`https_api`, `mlx`/`stub`→`null` — and a
catalog record stating any other pairing fails catalog validation).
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

**Profile/Tier**: `id`, `priority`, `match_rules` (the canonical
field name everywhere — an object, below), `preset_chain[]`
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
`id`, `priority` (int), `match_rules` — an object with exactly the
fields `Profile.match_rules.min_vram_mib` (int ≥ 0, against the
selected GPU's `vram_total_mib`; 0 when no GPU is required),
`Profile.match_rules.min_ram_gib` (number ≥ 0, against
`memory.total_gib`), `Profile.match_rules.required_isa[]`
(⊆ `cpu.isa[]`), and optional `Profile.match_rules.gpu_vendor` /
`Profile.match_rules.os_family` (string or `null`; `null`/absent =
no constraint) — and `preset_chain[]`. `match_rules` is the only
spelling: no document or catalog file uses a variant field name for
it, and an unknown key inside `match_rules` fails catalog
validation. Tiers are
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

**Catalog cross-validation — complete list (cycle 5, normative)**.
Catalog load validates all of the following before any selection;
any failure is a catalog validation failure (exit mapping:
contracts/cli.md malformed-input table) and no preset is selected
from a partially valid catalog:
- Every catalog file is a `schema_version: 1` wrapper object of the
  stated shape; unknown top-level/record fields, wrong types,
  duplicate `id`s within a file, and malformed JSON fail. The
  manifest lists exactly the catalog files other than itself, every
  listed hash matches, and no unlisted catalog file exists.
- `ModelRecord`: `digest` is 64 lowercase hex; `size_bytes`,
  `kv_bytes_per_token`, `runtime_requirements.gpu_resident_bytes`,
  `runtime_requirements.cpu_ram_mib` are ints ≥ 0 with
  `gpu_resident_bytes ≤ size_bytes`; `context_max` > 0;
  `quantization` is `null` exactly for API records (the API field
  values above, incl. the digest formula, hold exactly);
  `runtime_requirements.eligible_backends[]` is non-empty and every
  entry is an existing `BackendRecord.id`;
  `runtime_requirements.required_features[]` ⊆ the closed feature
  vocabulary; every `capabilities[]` entry is an existing
  `Capability.id` whose `providers[]` lists this model (inverse
  check below); `license` carries spdx + commercial_use.
- `Preset`: `tier` is an existing `Profile.id`; `control_model`
  exists; `context_tokens` > 0 and ≤ the model's `context_max`;
  `budgets` keys ⊆ the nine `budgets.*` keys with values inside the
  Policy bounds; `requires[]` entries are known runtime names;
  `eligible_backends[]` is non-empty, duplicate-free, and every
  entry exists; `offload: hybrid` implies `llama.cpp` ∈
  `eligible_backends[]` and the model's `gpu_resident_bytes <
  size_bytes`; an API preset's model is an API record and its
  `eligible_backends[]` is exactly `[api]`; no production preset
  declares `stub`.
- `Profile`: `priority` values are unique; `match_rules` has
  exactly the canonical fields above with in-bounds values;
  `preset_chain[]` is non-empty and duplicate-free, every entry is
  an existing preset whose `Preset.tier` equals this profile's
  `id`, and every API preset in the chain comes after every
  non-API preset (local-first is validated, not hoped for).
- `Capability`: the id set is **exactly** `{coding, terminal,
  verification, gui, browser}` (cycle 6) — a missing capability, an
  extra capability, or a renamed one fails complete validation;
  `status` is fixed per id (`coding`/`terminal`/`verification`
  `active`, `gui`/`browser` `deferred`; stored values only —
  `unavailable` is computed, Capability below); `providers[]`
  entries are model ids only (never tool names), each existing and
  listing the capability in `ModelRecord.capabilities[]`, and the
  inverse holds for every model; a `deferred` capability has
  `providers[]` empty; an `active` capability has at least one
  provider.
- `BackendRecord`: the id set is exactly the six closed ids; the
  id → `daemon` mapping is the fixed one above;
  `provides_features[]` ⊆ the closed vocabulary;
  `supported_version_range` is `null` exactly for `api`/`stub` and
  parses in its backend's grammar otherwise.
- `ProbeSet`: **non-empty, with at least one probe of each of the
  three kinds** (`structured-output`, `tool-call`, `coding` —
  cycle 6; an empty probe set would admit every model, so it is
  malformed, not a permissive catalog); probe ids unique;
  `kind`/`check.kind` pair as stated
  (structured-output↔`json_schema`, tool-call↔`tool_envelope`,
  coding↔`pytest_fixture`); `timeout_seconds` in 1..3600;
  `fixture_files` paths relative with no `..` and no external
  fixture reference anywhere.
- **Non-emptiness (cycle 6)**: a complete catalog has at least one
  `ModelRecord`, one `Preset`, and one `Profile` (whose chain then
  names a preset, above); empty `models[]`/`presets[]`/`profiles[]`
  fails complete validation like any other item here.
Catalog validation does **not** require any preset to be
satisfiable on this host — that is selection's job (safe-limited is
a valid outcome, a malformed catalog is not).
**Validation tiers (cycle 6, normative)** — two tiers, never
conflated: **structural** validation is manifest hashes + wrapper
shape + `schema_version` + per-record field types only; **complete**
validation is structural plus this entire cross-validation list
(exact capability set, non-empty ProbeSet with all three kinds,
non-empty models/presets/profiles, inverse provider checks, …).
Every runtime catalog load — bootstrap selection, doctor's catalog
check, the policy/routing candidate check — requires **complete**
validation; there is no runtime path that selects from, or
promotes against, a merely structural catalog. The structural tier
exists for exactly one purpose: the T004 scaffolding step, whose
empty-but-structurally-valid files let the repo build before T026
authors real content. A T004 skeleton catalog **fails complete
validation by design** (empty arrays, no capabilities, no probes)
and bootstrap against it is `integrity_failure`, never
safe-limited; T026 replaces it with a complete catalog and
regenerates the manifest. The loader's structural mode is
test/scaffolding-only and is never reachable from a CLI command.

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
- **No-GPU vs MLX precedence (cycle 6, normative)**: the
  backend-specific memory term is chosen first, by backend, before
  any no-GPU rule: an `mlx` candidate on `darwin`/`arm64` always
  uses the unified-memory term below and is **never** eliminated by
  the no-GPU rule — on that platform `gpu[]` is empty,
  `memory.unified` is true, and `selected_gpu_index` is `null`
  (there is no discrete VRAM to select), yet MLX remains selectable;
  a tier intended to serve it declares `match_rules.min_vram_mib: 0`
  and `match_rules.os_family: darwin`. An `api`/`stub` candidate
  uses its zero terms. Only the remaining local GPU backends
  (`ollama`/`llama.cpp`/`vllm`) fall through to the no-GPU rule:
  with no GPU probed, `HostProfile.selected_gpu_index` and
  `OperatingConfiguration.gpu_index` are `null`,
  `desktop_reserve_mib`/`usable_vram_mib` are defined as 0, and the
  VRAM fit term passes exactly when `gpu_resident_bytes = 0` and
  `kv_mib = 0` — i.e. only `api`/`stub` candidates (and a tier with
  `match_rules.min_vram_mib = 0`) can be selected on a GPU-less
  host; every local GPU-backend candidate is eliminated with
  reason `memory_fit_no_gpu`, never by a divide-by-zero or an
  assumed envelope (an `mlx` candidate is not a GPU-backend
  candidate for this rule — precedence above). RAM fit still
  applies as written, except that the MLX unified term replaces
  both the VRAM and RAM terms for an `mlx` candidate (below).
- **API terms (cycle 5)**: for an `api` candidate every fit term is
  the zero the API field values make it (VRAM, RAM, disk); the
  non-zero validator terms are `context_tokens ≤ context_max`,
  license policy, effective `allow_api`, `Policy.api_endpoint`
  configured and valid (https, or http on loopback only), the
  credential env var named by `Policy.api_credential_env` present
  and non-empty, and not `--offline`. No network probe is made at
  selection time.
- **MLX unified-memory term (cycle 5)**: for an `mlx` candidate the
  VRAM formula does not apply (no discrete VRAM); fit is
  `(gpu_resident_bytes/1048576 + kv_mib) ≤
  memory.available_gib*1024 - 8192` MiB (weights+KV inside
  available unified memory with 8 GiB spare), and the RAM-fit term
  is not then double-counted.

## OperatingConfiguration (JSON: `state/current/config.json`, read through the `state/current` generation pointer — RecoveryPoint layout below) — FR-002

Selected preset + resolved values: `state_id` (the state-dir
identity scoping recovery-point tags — RecoveryPoint identity
below; recorded here and in `Readiness.state_id`, the two must
agree), `preset_id`, `control_model` (id +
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
generation swap and first scoped-point snapshot have succeeded, `<state-dir>/policy.json`
is **removed** (migrated — the generation copy is thereafter the only
policy). A bootstrap that fails or exhausts into safe-limited adopts
nothing: `<state-dir>/policy.json` stays where it was for the next
attempt. If both files exist (crash between swap and removal),
`current/policy.json` wins, the stale top-level file is ignored, doctor
reports it as the `stale_pre_bootstrap_policy` advisory
(DoctorRecord canonical enumeration), and the next write-capable
command removes it. Fresh fixed defaults are written only when
neither file exists.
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
`api_credential_env` (env-var name matching `[A-Z_][A-Z0-9_]*`
**and** not an execution-altering or reserved name — cycle 5: it
must not be `PATH`, `HOME`, `SHELL`, `ENV`, `BASH_ENV`, `ZDOTDIR`,
`IFS`, `CDPATH`, `MAKEFLAGS`, `CC`, `CXX`, `LD`, `AR`,
`DOCKER_HOST`, `SSH_AUTH_SOCK`, `OPENSSL_CONF`, `PERL5LIB`,
`RUBYLIB`, or `GEM_HOME`, must not start with `LD_`, `DYLD_`,
`GIT_`, `PYTHON`, `NODE_`, `UV_`, `PIP_`, `NPM_CONFIG_`,
`CARGO_`, `RUSTFLAGS`, `GOFLAGS`, `JAVA_TOOL_`, `_JAVA_OPTIONS`,
`RUBYOPT`, `PERL5OPT`, `LUA_PATH`, or `LUA_CPATH`, and must not
start with `TELI_` except the default `TELI_API_KEY` itself — a
credential name that doubles as an execution-altering variable
would let the scrub/assignment rules be turned against the
executor, so `policy set api_credential_env PATH` is exit 2
`invalid_policy`, and a stored policy violating this is an
integrity problem doctor names as `policy_valid` — DoctorRecord
canonical enumeration),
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
`gap_failure_threshold: 3` and `routing_fallback_threshold: 2`
(consecutive verification failures before preset/capability fallback,
FR-008). **Gap threshold vs routing (cycle 6, normative)**: every
verified capability failure increments both counters
(`capability_failure_counts` consecutive, `capability_gap_counts`
cumulative — Goal) *before* any routing decision, so failures that
trigger routing count toward the gap threshold exactly like any
other: with the defaults, failures 1–2 trip routing at 2, and a
third cumulative verified failure of the same capability — whether
it occurs under the fallback preset, after a routing success, or
with no routing available — records/updates the GapRecord at 3.
Routing success does not decrement or reset the cumulative count
(only the consecutive count resets, on verified success), and
recording a gap does not suppress routing. Two **immediate**
triggers are the stated exceptions to waiting for the threshold,
because the capability is unavailable in practice rather than
merely failing: an unsupported/deferred/computed-unavailable
capability request, and routing exhaustion (no qualifying
candidate, every candidate failed, or reload-old failure — plan.md
routing steps 4–5). An immediate trigger records/updates the same
deduplicated GapRecord (GapRecord lifecycle/dedup below); it does
not fabricate failure counts — `capability_gap_counts` records
only verified failures actually observed. **Budget-override grant path (cycle 4, normative)**:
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
**Routing budget precedence (cycle 5, normative)**: the cap-met
candidate **skip** and the shadow/download budget-exhaustion
**failure** are distinguished by when the cap was met. A candidate
whose effective cap is already met by counters consumed *before*
that candidate was tried is skipped (reason recorded, next
candidate considered; if every candidate is skipped the goal ends
`blocked` naming the capability, old model resident — a skip is
not a budget failure). Exhaustion *caused by the candidate being
tried* — its shadow charges pushing `consumed_tokens`/
`consumed_api_calls` to the cap, or its download reaching the
download cap mid-transfer with `consumed_download_bytes` at the
cap — ends the goal `failed` naming the budget
(`budget.exhausted`, exit 1) after cleanup (candidate unloaded,
old model reloaded); no further candidate is tried, because the
budget is spent, not merely unsuitable for that candidate. A
candidate download that fails below the cap (network, digest) is
an ordinary candidate failure and the chain advances.
**Claim-loss charge persistence (cycle 5, normative)**: routing
charges are persisted **incrementally**, never only at attempt
end. Download bytes are charged at least every 16 MiB received
and at attempt end/abort; shadow tokens/API calls are charged
after each probe (each retry included) before the next probe
starts. Each incremental charge first appends
`routing.charge_recorded` `{charge_kind:
download|shadow_tokens|shadow_api_calls, amount,
candidate_preset_id}` under the audit flock, then applies the
amount to the Goal counters and sets
`Goal.charge_reconciled_seq` to that event's `seq`, in one
conditional-owner DB write (shared maintenance lock). If the
claim is lost between the audit append and the DB write (0 rows),
the charge survives in audit: the **reconciler** — run inside the
stale-claim reclaim transaction and again before a resume claim —
scans `routing.charge_recorded` events for the goal with `seq >
Goal.charge_reconciled_seq`, sums them into the counters, and
advances `charge_reconciled_seq` to the last applied seq, exactly
once (idempotent; a second reconciliation applies nothing). A
claim-lost loop's cleanup appends one final
`routing.charge_recorded` for bytes/tokens spent since the last
incremental charge before it exits 6 — audit appends are not
goal-state writes and remain permitted after claim loss (as
`goal.claim_lost` already is). `charge_reconciled_seq` is an int,
default 0, persisted on the Goal row.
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
this goal (every holder kind — routing, policy, doctor,
bootstrap, rollback — records the goal active at acquisition as
its `goal_id`, or an unknown-null entry covers any goal, below;
plan.md lock protocol), the goal is not
reclaimed however old the heartbeat is while that holder verifies.
A holder that **dies without releasing** (crash mid-section; the
flock frees only at process death and no release write happens) does
not end that exemption at detection: the first write-capable
observer (a claimant inside its shared maintenance hold, or a
stale-record clearer under a shared hold) that finds the `holder`
entry failing pid + start-time verification (pid gone or start-time
mismatch) with a non-null `goal_id`, or with `goal_id: null` and
`goal_id_unknown: true` (unknown-null, below), **synthesizes its
release** —
atomically moves it into `last_released` with `released_at` = the
detection time and sets `holder: null` (plan.md lock protocol) — and
ordinary release grace (below) runs from that synthesized
`released_at`, so a live owner blocked behind the dead holder for
> 900 s is not reclaimable until grace ends (the earlier of
`released_at + 120 s` and the first refresher beat after it, the
refresher having been unblocked when the flock freed at death); if
the refresher never beats (hung owner) reclaim proceeds at grace
expiry, delayed by at most that 120 s. A dead **known-none**
holder (`goal_id: null`, `goal_id_unknown: false` — a readable DB
with no active goal, or no live generation, at acquisition)
covered no goal and is simply stale: the next write-capable
command clears the `holder` field only and **preserves
`last_released`** (a covering grace there is never deleted by
clearing a known-none holder), and it confers no grace; a dead
owner gets no deferral; read-only commands never synthesize or
clear. **Holder-release
grace (cycle 5; record shape cycle 6)**: the holder record
(`{schema_version, holder, last_released}`, each entry carrying
`holder_kind`/`operation`/`pid`/`process_start_time`/`goal_id`
(nullable)/`goal_id_unknown` (bool)/`acquired_at`/`released_at`
for **every** exclusive holder kind — plan.md lock protocol) is
**retained after
release** (live or synthesized, above) in `last_released` with
`released_at` set, a following
holder never overwrites an active grace on acquire, and its own
release — recording that same still-active goal with a later
`released_at` — extends the grace rather than replacing it with
an uncovered entry, so grace cannot be lost to a following
exclusive section (doctor included). A holder whose
`goal_id: null` means **unknown** (`goal_id_unknown: true` in the
record, distinguishing it from known-none `goal_id: null` with
`goal_id_unknown: false`) — a live generation exists but its DB
was unreadable (or `current` unresolvable) at acquisition, so an
active goal cannot be ruled out — blocked that goal's refresher
for its whole section exactly as a covering holder does, so it
**covers any goal** for exemption/grace matching and its release
confers grace like a covering holder's: it moves into
`last_released` with `released_at` set, replacing any earlier
entry, whose grace it thereby extends (its `released_at` is
later and an unknown-null entry matches any goal, so a prior
covering grace is extended, never erased or shortened). A dead
unknown-null holder likewise gets a synthesized release into
`last_released` (above), never a bare stale clear; a known-none
holder confers no grace (plan.md lock protocol, where
acquire/release write failure is also specified); the exemption
extends past the (latest) release instant — heartbeat age is exempt until
the earlier of `released_at + 120 s` and the first successful
refresher beat after release (`claim_heartbeat_at >
released_at`) — because the refresher may need a beat to land
after a long section and a reclaim in that window would fence a
live owner for the section's own delay. The reclaim check reads
the holder record **inside its shared maintenance hold** (so it
cannot race the holder's release write, which happens before the
exclusive flock is dropped) and **defers** reclaim while grace is
active, the record covers this goal (`goal_id` equal to it, or
an unknown-null entry, which covers any goal), and the owner pid +
start time verify alive: the claimant releases the shared hold
and polls every 1 s under the claim wait bound (shared reclaim
polling, plan.md) instead of transitioning the goal; a dead owner
gets no grace and is reclaimed normally — transitions to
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
resume starvation is not a Goal field: it lives in
`state/resume-jumps.json` (plan.md writer matrix — schema,
rollback behaviour, and corrupt-file handling are normative
there).

## WorkUnit (SQL: `work_units`) — FR-004/007

`id`, `goal_id`, `seq`, `title`, `capability` (a `Capability.id`:
`coding|terminal|verification` in v1 — the single spelling is
`verification`, never `verify`; deferred ids may appear only on a
gap-recorded request, never on an executed work unit),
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

`id` (exactly `coding`, `terminal`, `verification` active in v1 —
`verification` is the single identity everywhere: work units, gap
records, failure counters, and routing all name it that way, never
`verify`; `gui`/`browser` present as `status: deferred`),
`status` (closed **stored** enum: `active` — routable in v1;
`deferred` — registered seam only, requesting it records a
GapRecord), `description`, `providers[]` (**model ids only** —
never tool names; the deterministic verifier is not a provider,
`verification` is provided by control models listing it, and the
inverse cross-validation above applies to it like every active
capability), `acceptance` (golden suite reference).
**`unavailable` is computed, never stored (cycle 5)**: a capability
is unavailable *for a goal on this host* exactly when no preset in
the matched tier's chain that validates under the goal's effective
allow-flags provides it (Capability authority above); nothing in
`abilities.json` or any state file records that fact, so it cannot
go stale. Requesting a computed-unavailable active capability, or
a deferred one, records a GapRecord immediately and the goal ends
`blocked` naming the capability. **Provision rule**: catalog
validation requires every `active` capability to have ≥1 provider
model, and bootstrap selection rejects a preset whose control
model does not list `coding` (reason `capability_missing`) — the
primary capability is provisioned by construction; `terminal`/
`verification` provision is computed per chain as above. v1
routing: operating configuration's control model is the provider;
fallback = next preset's model.

## Artifact (FS + SQL `artifacts`) — evidence

`hash` (sha256, primary key), `kind` (log|diff|test_output|snapshot|
report|model_output), `size_bytes`, `created_at`, `goal_id`/`work_unit_id`,
`path` (`state/artifacts/<hash[:2]>/<hash>`). Immutable; referenced by hash
from audit, goals, work units.

## AuditEvent (JSONL: `state/audit.jsonl`) — FR-010, SC-005

`schema_version` (1, required on every audit envelope — cycle 4;
missing/newer is a hard integrity error, and the field is inside the
hashed canonical record), `seq` (monotonic), `ts`, `actor`
(`operator|control|recovery|system` — assignment rule below),
`event` (dotted name, e.g. `bootstrap.preset_rejected`,
`action.approved`, `goal.verified`, `recovery.rollback`), `goal_id`,
`work_unit_id`, `detail` (structured), `evidence[]` (artifact hashes),
`outcome` (closed enum below), `prev_hash`, `hash`.
**Actor, outcome, and order (cycle 5, normative)**: `actor` is
assigned by who performed the recorded act, never by which process
happened to append: `operator` for operator commands (`policy
set`/`mode set` — including pre-bootstrap — `pause`/`stop`/
`resume` requests, `doctor --safe`, a granted approval);
`control` for the goal loop and its model-driven acts (goal
lifecycle execution, actions, routing, AI `policy_revise` —
`detail.actor_kind` still distinguishes operator vs AI on policy
events); `recovery` for the recovery core (`recovery.*` except an
operator-entered safe mode, `doctor.checked`, rollback);
`system` for bootstrap selection/acquire/shadow and daemon
start/stop performed by adapters. `outcome` is exactly one of
`success` (the act completed), `failure` (attempted, did not
complete), `refused` (not attempted — interlock, validation, or
missing recovery point), `recorded` (a fact recorded with no
success/failure of its own: `goal.submitted`, `gap.recorded`,
`routing.charge_recorded`, `audit.tail_truncated`,
`doctor.checked` — doctor's verdict rides in `detail`, not
`outcome`).
**Audit order (canonical, normative — the sole statement of audit
event ordering; every other document, and every other section of
this one, incorporates it by reference and states only its local
flow context)**: `seq` order is append order under the audit flock
and is the only ordering. Within one operation the event sequence
is the one stated for that flow (policy: RecoveryPoint acceptance
sequence; routing: plan.md; doctor: DoctorRecord), subject in
every flow to the `audit.tail_truncated` placement and
failed-compensation rules below; bootstrap's sequence is stated
here: the **relative order** of `bootstrap.started` →
rejections/`bootstrap.selected` → `bootstrap.shadow_evaluation` →
(catalog change only: `recovery.point_created` →
`recovery.point_verified` for the pre-change point, before the
swap) → `recovery.point_created` → `recovery.point_verified`
(post-selection point, after the swap) → `recovery.promoted` →
`bootstrap.ready`/`bootstrap.safe_limited`/`bootstrap.failed` is
normative, and the only events that may intervene in that sequence
are `audit.tail_truncated` (placement below),
`backend.daemon_started` (between `bootstrap.selected` and
`bootstrap.shadow_evaluation`, when acquire starts a daemon),
`recovery.safe_mode_cleared` and `gap.closed` (each after
`recovery.promoted`, before `bootstrap.ready`, when safe mode was
present / a gap closes), `policy.adopted` (after
`recovery.promoted`, before `bootstrap.ready`, first bootstrap
only — it therefore never intervenes in a catalog-change
bootstrap, which requires a live generation), and
`recovery.safe_mode_entered` (failed compensation only, position
below); no other event intervenes. On a bootstrap append failure
after `recovery.promoted` was appended (acceptance ordering
compensation), `bootstrap.failed` replaces `bootstrap.ready`
after whatever intervening events were already appended; those
events stand and no event follows `bootstrap.failed` in that run.
Routing gap closure follows `routing.fallback` +
`recovery.promoted` (GapRecord lifecycle); rollback is
`recovery.rollback` → `recovery.promoted`. A material event
describing an act is appended (and fsynced) before the act
proceeds where the flow states it; completion events after.
**`audit.tail_truncated` placement (general rule, every flow)**:
the truncation and its `audit.tail_truncated` append happen
together, under the audit flock, at the moment a write-capable
writer verifies the complete-line prefix and clears an only-torn
fragment (torn-tail mechanics below) — never deferred to a later
command, and never before that verification. In `seq` terms it
sits immediately before the next event appended in the same
operation, on any path: before the writer's first appended event
when the fragment predates the operation, and before whichever
event is appended next when the operation's own torn append left
the fragment mid-operation (e.g. a torn `gap.closed` append, the
swap standing: truncation before the next appended event,
`policy.adopted`/`bootstrap.ready` on that path). **Doctor
terminal-truncation exception**: doctor truncates at its
verification gates, before checks/eligibility/the form's act
(DoctorRecord), so a doctor run may append no further event after
a truncation — `--stop-daemon` eligibility refusing after the
initial truncation, or mid-run audit corruption detected after a
truncation (no append after detection) — and then
`audit.tail_truncated` is the run's last appended event and
stands; no event is appended solely to follow it, and the
truncation is not undone or re-reported by a later command. That
is the only placement with no following event in the operation;
in every other case the next appended event follows it
immediately, and no other placement is permitted.
**Failed-compensation order**: when a compensating action itself
fails (acceptance ordering), the safe-mode file is written first,
then `recovery.safe_mode_entered` is appended iff the audit is
appendable, then `bootstrap.failed` is appended iff the audit is
appendable, as the run's last event; on the point-failure
variants `recovery.point_failed` precedes both. When
`recovery.safe_mode_entered` is appended, `bootstrap.failed` is
the next event appended after it — immediately before it, with
no intervening event (a fragment predating the safe-mode append
is truncated before that append, per the placement rule, so
`audit.tail_truncated` then sits before
`recovery.safe_mode_entered`, never between it and
`bootstrap.failed`). **Torn `recovery.safe_mode_entered`
append — no retry**: if that append itself tears, leaving only a
fragment, the event is not re-appended in that run; the
safe-mode file stands, the report names the unaudited safe-mode
entry, and the `bootstrap.failed` append truncates the fragment
first, so the order in the chain is `audit.tail_truncated`
(recording the lost seq range) immediately before
`bootstrap.failed`, with no `recovery.safe_mode_entered` in the
chain. If the safe-mode append fails without a fragment, or the
audit is corrupt, likewise no `recovery.safe_mode_entered` is
appended and `bootstrap.failed` follows iff the audit is
appendable (a corrupt audit is never appended to); if the
`bootstrap.failed` append itself tears, it is not retried in
that run and the fragment is handled by the next write-capable
command under the placement rule.
**Pre-bootstrap audit (cycle 5)**: the audit log is created
**before bootstrap**, not excepted from it — the first
state-creating command (`policy set`/`mode set` pre-bootstrap, or
`bootstrap` itself) creates the state directory and
`audit.jsonl`, and the pre-bootstrap `policy.revised` is its first
event (`actor: operator`, `outcome: success`,
`detail.pre_bootstrap: true`, `detail.recovery_point_id: null`).
Bootstrap then appends to that same chain (it never starts a
second one), and adoption of the pre-bootstrap policy appends
`policy.adopted` at the position the canonical audit-order
statement above states — i.e. only once adoption can no longer
be rolled back by a point failure; the top-level file is removed
at that same moment. Consequently `teli
audit` works pre-bootstrap whenever an audit log exists (exit 0,
rendering it); `not_bootstrapped` for `audit` applies only when
no audit log exists at all (contracts/cli.md). **Hash construction (exact)**: `hash` is
the lowercase hex SHA-256 of `prev_hash` (ASCII) + `"\n"` + the
**canonical JSON** of the record **excluding the `hash` field itself**,
where canonical JSON means keys sorted recursively, separators
`(",", ":")`, `ensure_ascii=False`, encoded UTF-8. The genesis record's
`prev_hash` is 64 zero characters. Verification recomputes exactly this;
any other serialisation is a different (invalid) chain.
Append-only; hash chain makes truncation/tampering detectable.
**Torn tail**: a torn/partial last line (crash mid-append) is truncated
**only by a write-capable command**, under the audit flock, at the
point the canonical audit-order statement above states — and
**only after verification**: still under the
flock, the writer first verifies the complete-line prefix
(seq + hash chain, read-only) before truncating or appending
anything. If any complete line is corrupt (unparseable non-tail
line or hash mismatch), the log is corrupt even if a torn
fragment also trails it: corrupt-audit rules win, nothing is
truncated (the fragment is left in place for manual repair)
and nothing is appended. Only when the prefix verifies and the
sole defect is the torn final fragment does the writer truncate
it; the truncating writer then appends `audit.tail_truncated`
recording `truncated_bytes` and `lost_seq_range`
(`[first_lost_seq, last_lost_seq]` when the torn fragment's seq is
parseable, else `[last_valid_seq + 1, null]`); **seq is then reused**:
the next event's seq is `last_valid_seq + 1` (the truncation event
itself takes that seq), so the chain has no gap and the lost range is
on record. **Write-capable commands are exactly** (closed enumeration,
cycle 3): `bootstrap`, `run`, `resume <id>`, `pause`, `stop`,
`mode <MODE>` (set), `policy set`, `rollback` (without `--list`), and
`doctor` (every form — plain `doctor` is write-capable: it verifies
the chain, truncates an only-torn tail first, then checks, writes
`doctor-last.json`, and appends `doctor.checked`; see
DoctorRecord). The AI `policy_revise` action is likewise a write-capable internal writer. **Read-only commands** —
`status`, `audit`, `policy show`, `mode` (show), `rollback --list`,
`resume` (no ID, list) — never truncate and never append: `audit`
reports the torn tail as a warning and renders the valid prefix;
`status` reports it in its output. A corrupt non-tail line is a hard
integrity error (doctor names it as `audit_chain`, DoctorRecord
canonical enumeration; no command truncates it — or a torn
fragment trailing it — away).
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
`routing.shadow_evaluation`, `routing.fallback_failed`,
`policy.adopted`, `routing.charge_recorded`, `gap.updated`,
`gap.closed`, `recovery.point_retired`. Routine action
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
failure_count, recovery_point_id, acceptance} (`acceptance` is
`{kind: routing_candidate_validation, passed: true, detail}`,
recorded at the swap — the same acceptance object the pre-switch
point's `recovery.point_created` recorded before the switch, so
the fallback event and its guarding point agree; cycle 6),
`routing.shadow_evaluation` {from_preset_id, to_preset_id, capability,
probe_set_version, probes[{id, passed, retries, failure_kind}], passed},
`routing.fallback_failed` {from_preset_id, to_preset_id, capability,
reason}, `routing.charge_recorded` {charge_kind, amount,
candidate_preset_id} (incremental routing charge, Goal above),
`policy.adopted` {from} (pre-bootstrap policy adopted into the
first generation), `gap.recorded` {gap_id, capability, cause,
dedup_key, needed}, `gap.updated` {gap_id, capability, cause,
dedup_key, occurrence_count} (repeat trigger merged into the
existing non-terminal record — GapRecord dedup), `gap.closed`
{gap_id, capability, cause, dedup_key, preset_id, closed_by}
(`closed_by` exactly `bootstrap` | `routing`; the capability is
provisioned again by that swap's selected preset — GapRecord
lifecycle),
`recovery.point_created` {point_id, state_id, reason, git_tag,
git_commit, manifest_hash, acceptance}, `recovery.point_verified` {point_id,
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
`recovery.safe_mode_cleared` {cleared_by},
`recovery.point_retired` {point_id, previous_state, justification}
(operator acknowledgement retiring a corrupt point — RecoveryPoint
retirement below), `audit.tail_truncated`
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
**Per-event actor/outcome (cycle 6, normative)** — the assignment
rule above applied to every event in the closed enumeration; an
event not in this table does not exist, and a row with two actors
is decided by the stated condition, never by the appending process:

| Event | `actor` | `outcome` |
|---|---|---|
| `bootstrap.started`, `bootstrap.preset_rejected`, `bootstrap.backend_rejected`, `bootstrap.selected`, `bootstrap.shadow_evaluation` | `system` | `recorded` (rejections/selection are facts; the verdict rides in `bootstrap.ready`/`safe_limited`/`failed`) |
| `bootstrap.ready`, `bootstrap.safe_limited` | `system` | `success` |
| `bootstrap.failed` | `system` | `failure` |
| `backend.daemon_started`, `backend.daemon_stopped` | `system` (adapter performs it, incl. operator-requested `--stop-daemon`) | `success` |
| `goal.submitted` | `operator` | `recorded` |
| `goal.claimed`, `goal.planned`, `goal.paused`, `goal.verified` | `control` | `success` |
| `goal.pause_requested`, `goal.stop_requested`, `goal.resumed` | `operator` | `success` |
| `goal.stopped` | `control` (the loop records the flag taking effect; the request was `goal.stop_requested`) | `success` |
| `goal.failed`, `goal.blocked`, `goal.interrupted`, `goal.claim_lost` | `control` | `failure` |
| `action.classified`, `action.queued` | `control` | `recorded` |
| `action.approved`, `action.denied` | `operator` when granted/denied by the operator, `control` when auto-approved/auto-denied by mode+classification (`detail.granted_by`/`denied_by` states which) | `success` |
| `action.executed` | `control` | `success` if `exit_code` is 0, else `failure` |
| `policy.revised` | `operator` for `policy set`/`mode set` (incl. pre-bootstrap), `control` for an executed AI `policy_revise` (`detail.actor_kind` agrees) | `success` |
| `policy.revision_refused` | as `policy.revised`, by `detail.actor_kind` | `refused` |
| `budget.override` | `operator` on the operator grant path, `control` on an approved AI revision (`detail.granted_by` agrees) | `success` |
| `budget.exhausted` | `control` | `failure` |
| `routing.fallback` | `control` | `success` |
| `routing.shadow_evaluation` | `control` | `recorded` (pass/fail rides in `detail.passed`) |
| `routing.fallback_failed` | `control` | `failure` |
| `routing.charge_recorded` | `control` | `recorded` |
| `policy.adopted` | `system` (bootstrap performs the adoption) | `success` |
| `gap.recorded`, `gap.updated` | `control` | `recorded` |
| `gap.closed` | `system` when `detail.closed_by` is `bootstrap`, `control` when `routing` | `success` |
| `recovery.point_created`, `recovery.point_verified`, `recovery.promoted`, `recovery.rollback` | `recovery` | `success` |
| `recovery.point_failed`, `recovery.rollback_failed` | `recovery` | `failure` |
| `recovery.point_retired` | `operator` (acknowledgement is the operator's act; doctor performs the write) | `success` |
| `recovery.safe_mode_entered` | `operator` for `doctor --safe`, `recovery` otherwise (`detail.entered_by` agrees) | `success` |
| `recovery.safe_mode_cleared` | `operator` for `doctor --clear-safe`, `recovery` when cleared by rollback/bootstrap | `success` |
| `audit.tail_truncated` | `recovery` | `recorded` |
| `doctor.checked` | `recovery` | `recorded` (verdict in `detail`) |

## RecoveryPoint (SQL `recovery_points` + FS snapshot dir) — FR-011/017

`id` (`S0`, `S1`, …), `state_id` (below), `created_at`, `reason`
(closed enum:
`bootstrap` | `policy_change` | `routing_fallback` | `catalog_change`),
`git_tag` (**`teli-rp-<state_id>-<id>`**, e.g.
`teli-rp-9f2ac41b07e3-S0` — state-dir-scoped, cycle 5), `git_commit`,
`state_snapshot_path` (state-dir-relative, `snapshots/<id>`),
`manifest_hash` (SHA-256 of the snapshot `manifest.json` file bytes;
`null` until the manifest is written), `verified` (bool, live-DB row
only — identity/reconciliation below), `verified_at` (timestamp or
`null`), `config_ref` (the snapshot config's `preset_id`),
`retired_at` / `retired_justification` (timestamp/text or `null` —
set only by operator retirement of a corrupt point, below),
`schema_version` (this row's record format, 1), and
`snapshot_schema_version` (schema version of the snapshotted
config/policy/DB — the field the rollback downgrade check compares;
cycle 4 splits these two, which were one ambiguous field).

**State-dir identity (cycle 5, incarnation rule cycle 6,
normative)**: git tags live in the shared repo checkout, state
dirs do not — so point identity is scoped to the state dir, and
the scope must distinguish *incarnations* of one path: a state
dir deleted and recreated at the same path is a new state dir,
while a state dir moved to a new path is the same one. Path alone
cannot express both, so `state_id` is seeded by path **and** a
random incarnation: at the first state-creating command
(`bootstrap`, or pre-bootstrap `policy set`/`mode set`) Teli
generates a random 128-bit `incarnation_id` (hex) and sets
`state_id` to the first 12 lowercase hex characters of
`SHA-256(canonical_state_dir_path + "\0" + incarnation_id)`. The
pair is recorded immediately, before anything else is written, in
`state/state-id.json` `{schema_version, state_id, incarnation_id,
created_at}` (atomic create-if-absent under the maintenance lock;
a concurrent creator that loses the race adopts the winner's
record). Thereafter the **recorded** `state_id` is authoritative
and the path is never re-hashed: moving/renaming the state dir
retains its identity and tags; deleting and recreating the path
generates a fresh incarnation, hence a fresh `state_id`, so its
first point is `S0` again and the previous incarnation's tags are
foreign (ignored, never adopted); copying a state dir copies its
identity — the copy is the same state dir for tag purposes and
the shared-tag allocator still never reuses an id.
`state_id` is additionally copied into
`OperatingConfiguration.state_id`, `Readiness.state_id`, every
snapshot manifest, the DB's `state_meta` table
(`key='state_id'`), and every `recovery.point_created` detail, so
identity survives loss of any one record. **Recovery** when
`state-id.json` is missing but other traces exist: the id is
recovered from, in order, config+readiness (both, agreeing), any
snapshot manifest, the DB `state_meta` row, then audit
`recovery.point_created` details — and `state-id.json` is
rewritten by the next write-capable command with
`incarnation_id: null` and `recovered: true` (the original
incarnation is unknowable and is never guessed). If the sources
disagree with each other, or traces of points exist (snapshot
dirs, audit point events) but no source yields an id, that is an
integrity problem doctor names as `state_id_agreement`
(`state_id_unrecoverable` / `state_id_mismatch` in `detail` —
DoctorRecord canonical enumeration); no new identity is minted
over existing traces, because that would orphan them silently. A pre-cycle-6
state dir whose config/readiness record a path-derived id and
which has no `state-id.json` adopts that recorded id by the
recovery rule above — migration mints nothing. Read-only commands
never create `state-id.json`; `status` reports the recorded or
recovered id, or `null` when no state exists yet.
**Identity allocation and verified reconciliation (cycle 4,
state-scoped cycle 5, normative)**.
Recovery-point ids are allocated by a monotonic allocator that lives
**outside any single restored DB**, because rollback restores an older
DB whose rows do not know about later points. Allocation happens
under the **exclusive maintenance lock** (every point creation already
runs in an exclusive section) and scans **all** of: the live DB's
`recovery_points` ids, the `snapshots/S<n>` directory names, the git
tags **`teli-rp-<state_id>-S<n>` for this state dir's `state_id`
only**, and the audit log's `recovery.point_created` /
`recovery.point_verified` / `recovery.point_failed` point ids.
Tags belonging to another `state_id`, and **legacy unscoped tags
`teli-rp-S<n>`** (pre-cycle-5 form), are **foreign**: they are
ignored by allocation, listing, rollback, and doctor — never
adopted, never deleted, never counted — so a fresh state dir's
first point is `S0` however many other state dirs (or legacy
points) share the checkout, and quickstart's per-fresh-state-dir
`S0` expectations hold. Migration is therefore explicit and
lossless-by-inaction: legacy points stay in git untouched but are
not rollback targets for any state dir; the next bootstrap/policy
change in a state dir creates its first scoped point. The
allocated id is `S<max + 1>` over every `S<n>` found in any
in-scope source (`S0` only when no in-scope source contains any
point). **An allocated id is
never reused** — not after a failed creation, a corrupt snapshot, a
deleted snapshot directory, or a rollback to an earlier point: the
first act after allocation, still under the lock, is creating the
`snapshots/<id>/` directory as the reservation, so even a crash
mid-creation leaves a trace the next scan sees; an incomplete
reservation directory is listed as an unverified point, refused by
rollback, reported by doctor as the `unverified_points`
advisory (DoctorRecord canonical enumeration), and its id is
burned.
Creation order is exactly: (1) allocate + reserve directory;
(2) insert the `recovery_points` row into the **source generation's
live DB** with `verified = false`, `manifest_hash = null`,
`verified_at = null` and every other field final; (3) checkpoint that
DB into the snapshot (so the snapshot DB contains the point's own
self-row with `verified = false` — it is immutable thereafter and is
never updated inside the snapshot); (4) write the remaining snapshot
files and `manifest.json` (format below), compute `manifest_hash`;
(5) create git tag `teli-rp-<state_id>-<id>` at `git_commit` (a pre-existing tag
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
**Point states (cycle 5, normative)** — every in-scope point is in
exactly one derived state, reported as `state` by
`rollback --list` alongside the boolean `verified`
(`verified` = state is `verified`):
- **Recorded-verified** (the input predicate, not a state): a
  `manifest_hash` for the point is recorded **outside** its
  snapshot — the live DB row's `manifest_hash` with
  `verified = true`, or the audit `recovery.point_verified` (or
  `recovery.point_created` with passed acceptance) event for that
  id. This is evaluated from the audit/live DB **regardless of
  whether the point is currently considered verified** — a point
  does not stop being recorded-verified by becoming corrupt.
- **`verified`**: recorded-verified, **and** (a) its snapshot
  files re-hash to its `manifest.json` entries and the SHA-256 of
  that manifest file equals the recorded `manifest_hash`, **and**
  (b) the audit acceptance result for the point passed, **and**
  (c) tag `teli-rp-<state_id>-<id>` exists and resolves to the
  recorded `git_commit`. (This is what earlier cycles called
  "considered verified"; rollback accepts exactly this state.) A
  snapshot self-row with `verified = false` therefore does **not**
  make its own point unverified after a restore.
- **`corrupt`**: recorded-verified but any of (a)/(b)/(c) now
  fails — snapshot or manifest missing/unparseable, manifest-hash
  mismatch against the recorded hash, any listed file
  missing/hash/size-mismatched, an unlisted file present, tag
  missing or resolving elsewhere. A live row with
  `verified = true` does not make a corrupt snapshot verified; it
  makes it corrupt. **Doctor's snapshot-integrity check re-hashes
  every recorded-verified point** (not only currently-verified
  ones — that distinction is the whole point) and a `corrupt`
  point is an **integrity failure** (`snapshot_rehash`,
  DoctorRecord canonical enumeration): doctor exits 1 and enters
  safe mode (DoctorRecord).
- **`unverified`**: never recorded-verified — a burned reservation,
  a `recovery.point_failed` attempt, an incomplete snapshot, or a
  point with no audit acceptance/manifest record however intact
  its files look. Doctor reports unverified points as the
  `unverified_points` **advisory** only (DoctorRecord canonical
  enumeration); rollback
  refuses them exit 2 like corrupt points, but the report names
  the state so the two are never conflated.
- **`retired`** (cycle 6): a formerly `corrupt` point the operator
  has explicitly acknowledged and retired (retirement below).
  Retirement is checked **before** the corrupt test: a retired
  point's snapshot may still fail re-hash, but its state is
  `retired`, doctor's snapshot-integrity check **excludes** it
  (reported as the `retired_points` advisory naming the
  justification — DoctorRecord canonical enumeration), rollback
  refuses it exit 2
  `invalid_state` with `details.state: retired`, the default
  rollback target skips it like any non-`verified` point, and its
  id remains burned for the allocator. Without retirement a single
  corrupt point would make doctor fail and `--clear-safe`
  impossible forever; retirement is the audited acknowledgement
  that closes that loop without deleting evidence.
**Point retirement (cycle 6, normative)**: `teli doctor
--retire-point S<n> --justification "<text>"` (contracts/cli.md)
is the only path. It holds maintenance **exclusive** (120 s;
timeout exit 2, nothing written), requires a non-empty
`--justification` (missing/empty = exit 2 `usage`, nothing
written), and retires **only a point currently in state
`corrupt`**: an unknown id, or a point in state `verified`,
`unverified`, or already `retired`, refuses exit 2
`invalid_state` with `details.state` naming the state (retiring a
verified point would destroy a rollback target; an unverified
point needs no acknowledgement). On success it appends
`recovery.point_retired` `{point_id, previous_state: corrupt,
justification}` (actor `operator`) under the audit flock, sets
the live DB row's `retired_at`/`retired_justification` when a row
exists and the DB is readable, writes `doctor-last.json` and
appends `doctor.checked` describing the post-retirement checks,
and exits with the doctor verdict (0 when no other integrity
problem remains, 1 otherwise — retirement itself never clears
safe mode; a following `doctor --clear-safe` can then succeed).
The snapshot directory and git tag are **retained untouched** —
retirement is acknowledgement, not deletion, and the corrupt
bytes remain available as evidence. State derivation reads
retirement from the audit `recovery.point_retired` event first
(the DB columns are its index), so retirement survives a corrupt
or restored DB exactly as recorded-verified does; a corrupt audit
log therefore blocks retirement (`integrity_failure`, nothing
written — the acknowledgement could not be recorded).
After a rollback swap, reconciliation updates the
restored DB's self-row for the target point to `verified = true` with
the audit-recorded `manifest_hash` (the snapshot copy is untouched).
Point listing is the **union** of live-DB rows, snapshot directories,
in-scope git tags, and audit point events, so points created after a rollback
target remain listed (and allocatable-around) even though the
restored DB has no rows for them; fields for a point with no live row
come from its audit events and snapshot manifest. Foreign/legacy
tags are not listed (identity above).

**Snapshot manifest format (cycle 4)**: `snapshots/<id>/manifest.json`
is `{schema_version: 1, point_id, state_id, created_at, reason, git_tag,
git_commit, config_ref, snapshot_schema_version, files: {<name>:
{sha256, size_bytes}}}` covering exactly `config.json`, `policy.json`,
`catalog-manifest.json`, `teli.db`, `host-profile.json` (the manifest
excludes itself, like the catalog manifest). `manifest_hash` is the
lowercase hex SHA-256 of the manifest file's exact bytes as written
(UTF-8 JSON, keys sorted, separators `(",", ":")`, trailing newline);
verification re-hashes the file bytes and every listed file, and a
listed file missing, an unlisted file present (other than the
manifest itself), or any hash/size mismatch makes a
recorded-verified point `corrupt` (an unverified point stays
`unverified` — point states above).

**State layout (normative)**:
```text
<state-dir>/
  current -> generations/<gen-id>/   # symlink, swapped atomically
  generations/<gen-id>/              # live generation
    config.json  policy.json  teli.db  host-profile.json
    catalog-manifest.json            # copy of repo catalog/manifest.json at promotion (or legacy-unknown marker)
  snapshots/S<n>/                    # immutable recovery-point snapshot
    config.json  policy.json  teli.db  host-profile.json
    catalog-manifest.json            # generation's copy (or legacy-unknown marker)
    manifest.json                    # per-file SHA-256 of the snapshot set
  audit.jsonl  audit.lock  audit-index.db  maintenance.lock
  state-id.json  maintenance-holder.json  resume-jumps.json  run.pid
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
and **always includes a `catalog-manifest.json` copy** (cycle 5;
carry rule corrected cycle 6): a copy-forward candidate
(policy/routing) carries the **live generation's**
`catalog-manifest.json` **verbatim** — the manifest of the
catalog that generation was promoted under — never the repo's
current manifest, because a policy or routing change must not
silently adopt a changed catalog; the candidate check verifies
equality with the live generation's copy. Only **bootstrap**
adopts the repo catalog: its candidate carries the repo's current
`catalog/manifest.json`, and that adoption is the
`catalog_change` operation (acceptance ordering below). For
rollback the copy is the snapshot's, retained as-is. The snapshot
set's `catalog-manifest.json` is copied from the generation being
snapshotted, never re-read from the repo at snapshot time, so a
point captures the manifest its generation was promoted under
even if the repo catalog has since changed. **Legacy generation
without a manifest copy (normative)**: a pre-cycle-5 generation
lacking `catalog-manifest.json` was promoted under a catalog that
is **unknown**, and no flow may misattribute the repo's current
manifest to it: the repo manifest is never installed beside its
old config in a snapshot, a copy-forward candidate, or a rollback
candidate. Instead the snapshot/candidate carries an explicit
legacy-unknown marker as its `catalog-manifest.json`, exactly
`{schema_version: 1, catalog_version: null, legacy_unknown: true}`
(`LegacyCatalogManifest.schema_version`,
`LegacyCatalogManifest.catalog_version`,
`LegacyCatalogManifest.legacy_unknown` — no `files{}` /
`generated_at`, because it asserts no catalog); a generation
already carrying the marker carries it verbatim like a real copy.
The marker is hashed into a snapshot manifest like any snapshot
file, counts as differing from the repo manifest (so bootstrap
over it is a catalog change with `from_catalog_version: null`),
and is accepted by the candidate check exactly where a carried
copy is required (copy-forward equality with the live copy, or
live copy missing; snapshot-copy re-hash) — never for a bootstrap
candidate, which must carry the repo manifest it adopts. Doctor
reports a live generation with the marker, or with no copy yet,
as the `catalog_changed_since_promotion` advisory naming the
catalog as legacy-unknown (remedy: re-bootstrap to adopt;
DoctorRecord canonical enumeration), never as a known differing
version; the advisory persists across policy/routing/rollback
promotions of that generation until a bootstrap adopts the repo catalog.
Doctor treats a live generation manifest differing from the repo manifest as the
`catalog_changed_since_promotion` advisory (re-bootstrap to
adopt; DoctorRecord canonical enumeration); the repo catalog
files failing complete validation remains integrity. A policy/routing
candidate therefore promotes under the generation's existing
catalog even when the repo catalog has moved on — the advisory
persists until a bootstrap adopts the new catalog, and no
non-bootstrap flow ever rewrites the generation's manifest copy. The temp directory is
`generations/.tmp-<gen-id>`; acceptance checks run against it there
(shadow probes likewise run in their own temp workspace and complete
before install), it is renamed to `generations/<gen-id>` and fsynced,
and only then is `current` swapped (tmp symlink + rename + fsync of
the state dir) under the exclusive maintenance lock. A failure before
the swap removes the temp generation and changes nothing live. The
previous generation is retained until the next successful swap, then
generations older than the previous one are pruned (current + previous
only). **`generation_id` allocation (cycle 5)**: a generation id is
`gen-<ULID>` generated at candidate-build time inside the exclusive
section; if `generations/<gen-id>` or its `.tmp-` form already
exists the id is regenerated (never reused, never overwritten).
The id is recorded in `recovery.promoted.detail.generation_id` and
is the `current` symlink's target name; pruning never removes the
current or previous generation however old their ids are.

**Snapshot set**: `config.json`, `policy.json`, `catalog-manifest.json`,
`teli.db` (SQLite backup-API checkpoint, not a file copy of a live WAL),
`host-profile.json`, plus `manifest.json` hashing them. **Audit is never
snapshotted and never rolled back** — `audit.jsonl` is append-only across
rollback; the rollback itself appends `recovery.rollback`. **Artifacts
are retained** (content-addressed; orphans after rollback are harmless
and remain citable evidence).

**First-point semantics**: the first point allocated **in a state
dir** is `S0` (allocator above, scoped to its `state_id`; if a burned reservation from a failed attempt
exists, the first successful point is `S<n>` with n > 0 and no `S0`
ever appears — ids are never reused to fill the gap). Bootstrap's
post-selection point is taken after config+policy are written to a
new generation, `current` is swapped, and shadow evaluation has
already passed (plan.md Bootstrap), following the creation order
above; a catalog-change pre-change point, when one is due, is
taken before that swap and after shadow + candidate check
(acceptance ordering below). If the pre-change point fails,
bootstrap aborts before the swap; if the post-selection point
fails, bootstrap rolls the `current` swap back (first bootstrap:
no config remains; re-bootstrap: the previous
generation/readiness is intact, and a verified pre-change point
is retained); either way it exits 1, audited
(`recovery.point_failed` + `bootstrap.failed`, each iff the
audit is appendable). If that swap-back (or the candidate
removal after a pre-change point failure) itself fails, the
failed-compensation rule in acceptance ordering below applies:
safe mode entered, `previous_retained: false`, exit 1
`recovery_point_failed`. **Re-bootstrap
allocates the next `S<n>`** by the same scan (two ids on a
catalog change: pre-change first, then post-selection); no point
is ever recreated or overwritten.
A recovery point created *before* a change (policy set, mode set, routing
fallback, catalog-affecting change) snapshots the pre-change live state;
bootstrap's point snapshots the post-bootstrap known-good state;
`reason` records which.

**Rollback order and compensating actions (normative, cycle 3)**:
rollback runs under the exclusive maintenance lock in exactly this
order: (1) interlock checks inside the lock (active goal refuses;
queued/paused/blocked refuse unless `--force`); (2) dirty-tree check on
Teli's checkout (refuse exit 2, paths listed); (3) target point in state `verified` — snapshot
manifest re-hashed against the recorded hash; `corrupt` and
`unverified` points refused exit 2, state named; (4) **schema-version check before any checkout**: the supported
schema version is read from the point's tag without checking it out —
`git show teli-rp-<state_id>-<id>:src/teli/__init__.py` and parse its
`SCHEMA_VERSION = <int>` constant (that constant's location is
normative) — and if the point's `snapshot_schema_version` is newer than the
tagged code supports, refuse exit 2 (no silent downgrade, nothing
touched); (5) record the pre-rollback HEAD (branch name if on one, else
commit) and the pre-rollback `readiness.json`/`safe-mode.json`
contents; (6) build the candidate generation from the snapshot in a
temp directory; (7) check out the point's tag
`teli-rp-<state_id>-<id>` as a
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

**No points**: `rollback --list` with no in-scope points is exit 0 with
`points: []`; a rollback (default or `--to`) when no point is in
state `verified` refuses exit 2, `error.code =
no_recovery_point` (contracts/cli.md) — distinct from an unknown,
`corrupt`, or `unverified` `--to` id (`invalid_state`, state named
in `details`). Foreign/legacy tags do not count as points here. In safe-limited with no config and no points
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

**Acceptance check per change kind and promotion ordering
(cycle 5, normative)** (SC-003; the result rides in
`recovery.point_created`'s `detail.acceptance` as
`{kind, passed, detail}` with `kind` exactly one of
`policy_candidate_check` | `shadow_evaluation` |
`routing_candidate_validation` | `catalog_manifest` |
`schema_compatibility`, and `recovery.promoted` marks the swap).
Acceptance kinds and their flows (cycle 6, closed):
`policy_candidate_check` — policy/mode/AI-revision pre-change
point; `shadow_evaluation` — bootstrap post-selection point;
`routing_candidate_validation` — routing pre-switch point **and**
the `routing.fallback` event at the swap (same object);
`catalog_manifest` — catalog-change pre-change point (bootstrap
adopting a changed catalog); `schema_compatibility` — recorded
in `recovery.rollback` detail at rollback (the target point's own
acceptance passed at its creation; no new point is created by
rollback). No other kind exists and no flow records another
flow's kind.
The ordering rule for every flow: **the acceptance check that
`point_created` records has already passed before the point is
created, and every remaining gate passes before the swap** — a
point never records a hoped-for acceptance, and nothing is
"promote then check".
- **Policy change** (operator `policy set`/`mode set`, AI
  `policy_revise`), exact sequence inside the exclusive section:
  (1) build the candidate generation in its temp directory
  (copy-forward incl. the `catalog-manifest.json` copy, candidate
  `policy.json` installed there — never an in-place edit of the
  live generation); (2) schema + cross-field validation of the
  candidate policy, then the **side-effect-free candidate check**
  (`check_candidate_generation`, SafeMode/DoctorRecord below — not
  plain `doctor`, which writes) against the candidate temp
  directory; (3) only on candidate-check pass, create+verify the
  recovery point of the pre-change live state, recording
  `acceptance {kind: policy_candidate_check, passed: true}` in
  `recovery.point_created`; (4) swap `current` to the candidate;
  (5) audit `policy.revised` (then `budget.override` on a budget
  raise), then `recovery.promoted` (`flow: policy`). A candidate
  check failure at (2) aborts **before any point is allocated**
  (no id burned): operator set exits 1 `integrity_failure`, AI
  revision is refused (`policy.revision_refused`, step consumed,
  loop replans); nothing live changes. A point failure at (3)
  aborts before the swap as before (`recovery.point_failed` +
  `policy.revision_refused`, exit 1 / refused).
- **Bootstrap**: shadow-evaluation probe set passes on the
  selected preset/backend, candidate generation built (incl.
  catalog-manifest copy) and candidate-checked, then — on a
  catalog change only — the pre-change point (catalog-change
  bullet below), swap, then the post-selection point records
  `acceptance {kind: shadow_evaluation, passed: true}`, then
  readiness write, safe-mode clear, `recovery.promoted`,
  `recovery.safe_mode_cleared` iff cleared, the `gap.closed`
  sweep, `policy.adopted` on a first bootstrap adopting a
  pre-bootstrap policy, and `bootstrap.ready`; audit order per
  the canonical AuditEvent audit-order statement. **Swap / readiness /
  safe-clear / append failure compensation (normative, every
  bootstrap — catalog-change, non-catalog re-bootstrap, and
  first bootstrap alike)**: the previous `readiness.json` and
  `safe-mode.json` contents (or their absence) and, on a first
  bootstrap, any pre-bootstrap `state/policy.json` are recorded
  before the swap. A swap failure is decided by re-reading
  `current`: if it still names the previous generation (or, on
  a first bootstrap, no generation), nothing live changed and
  the candidate generation is removed; if the rename landed
  but its fsync failed, it is a post-swap failure and
  compensates as below. A readiness-write failure, a
  safe-mode-clear failure after the readiness write, or an
  append failure for `recovery.promoted`,
  `recovery.safe_mode_cleared`, `policy.adopted`, or
  `bootstrap.ready` after the physical acts they record
  (swap, post-selection point, readiness write, safe-mode
  clear, and any gap closures already appended) likewise
  compensates: swap `current` back to the previous generation
  (first bootstrap: remove `current`, leaving no config),
  restore the recorded readiness/safe-mode files verbatim
  (restoring absence where a file was absent; a pre-bootstrap
  policy file removed by adoption is likewise restored
  verbatim, and is not removed at all if the `policy.adopted`
  append itself failed), remove the candidate generation, and
  retain every verified point already taken (pre-change and/or
  post-selection; ids never reused). Events already appended
  stand and are never rewritten — a `recovery.promoted`,
  `recovery.safe_mode_cleared`, `gap.closed`, or
  `policy.adopted` already in the chain before a later append
  failure is not retracted, and gaps already closed by the
  sweep stay closed (GapRecord lifecycle); no further
  `gap.closed`/`policy.adopted`/`bootstrap.ready` is emitted
  after the failure is detected. (A `gap.closed` append
  failure alone is the stated exception: the swap stands,
  GapRecord lifecycle.) Every such failure exits 1
  `hard_failure` with `details.previous_retained: true` when a
  previous live generation was retained/restored and `false`
  on a first bootstrap (no previous configuration exists to
  retain; no config remains), audits `bootstrap.failed` with
  the same `previous_retained` value iff the audit is
  appendable (an only-torn fragment left by the failed append
  is handled by the usual verify-then-truncate rule before
  that append; a corrupt audit is never appended to), and
  there is no automatic retry — the operator re-runs
  bootstrap, allocating fresh point ids. If a compensating
  action itself fails (swap-back/`current` removal, verbatim
  restore, or candidate removal), safe mode is entered
  (`entered_by: bootstrap`; the
  `recovery.safe_mode_entered`/`bootstrap.failed` audit order,
  including a torn safe-mode-entry append, is the canonical
  AuditEvent failed-compensation order; if that safe-mode
  write itself fails, the report names it), the report states
  integrity is in doubt, and the exit is 1 `hard_failure` with
  `details.previous_retained: false`. The same
  failed-compensation rule applies when the swap-back after a
  post-selection point failure (exit 1
  `recovery_point_failed`, below) or the candidate removal
  after a pre-change point failure itself fails: safe mode
  entered as above, audit order per the same canonical
  statement, and `previous_retained: false`, the point failure
  keeping its `recovery_point_failed` code.
- **Routing fallback**: the pre-switch point is created after
  candidate validation + acquire verification and records
  `acceptance {kind: routing_candidate_validation, passed:
  true}`; the shadow result (`routing.shadow_evaluation`) and the
  candidate-generation check (candidate built incl.
  catalog-manifest copy, checked in its temp directory) are
  later gates that must both pass **before the swap** — a failure
  at either unloads the candidate, reloads the old model, audits
  `routing.fallback_failed`, and never swaps; `routing.fallback`
  + `recovery.promoted` (`flow: routing`) follow the swap, then
  the GapRecord closure sweep (`gap.closed`, GapRecord
  lifecycle) runs before the goal continues.
- **Catalog change** (cycle 6: the producing operation is
  defined, not implied) → the **only** catalog-adopting operation
  is bootstrap. Bootstrap is a catalog change exactly when a live
  generation exists and its `catalog-manifest.json` copy differs
  from the repo catalog manifest (a missing copy or the
  legacy-unknown marker differs — generation carry-over); with no live generation (first
  bootstrap, or safe-limited with no config) there is nothing to
  guard and no pre-change point, and an unchanged manifest takes
  none either. The order is: (1) the repo catalog passes
  **complete** validation (manifest hashes + cross-validation
  list) before selection — failure is `integrity_failure` exit 1,
  no point allocated, previous state retained; (2) selection,
  acquire, and shadow evaluation, then the candidate generation
  (carrying the repo manifest) is built and candidate-checked —
  any failure or exhaustion here follows the usual bootstrap
  exits and likewise allocates **no** catalog-change point and
  adopts nothing; (3) only after shadow + candidate check pass,
  create+verify the pre-change point of the still-live state
  with `reason: catalog_change` recording
  `acceptance {kind: catalog_manifest, passed: true, detail:
  {from_catalog_version, to_catalog_version}}` (`from` = the live
  copy's version, or `null` when the live generation has no
  manifest copy or carries the legacy-unknown marker (legacy
  generation, generation carry-over above — either counts as
  differing), `to` = the repo
  manifest's) — it therefore takes the lower `S<n>` of the two points; (4) swap `current`;
  (5) create+verify the post-selection point (`reason:
  bootstrap`, shadow acceptance) as usual; (6) write
  `readiness.json` (`ready`, selected preset), then clear
  `safe-mode.json` if present; (7) audit `recovery.promoted`,
  then `recovery.safe_mode_cleared` iff safe mode was cleared,
  then any `gap.closed` (GapRecord lifecycle), then
  `bootstrap.ready`. Failure handling: a
  pre-change point failure at (3) aborts before the swap (exit 1
  `recovery_point_failed`, `recovery.point_failed` +
  `bootstrap.failed`, candidate removed, previous
  config/readiness/catalog intact, no `recovery.promoted`); a
  post-selection point failure at (5) rolls the swap back as
  usual (exit 1 `recovery_point_failed`, same audit pair, live
  generation still on the old catalog) and the verified
  pre-change point is **retained** — never deleted, retired, or
  reused; a retry allocates fresh ids for both points. A swap
  failure at (4), a readiness-write or safe-mode-clear failure
  at (6), or a `recovery.promoted`/`recovery.safe_mode_cleared`/
  `bootstrap.ready` append failure at (7) compensates under
  the generalized bootstrap compensation rule above (swap
  back, recorded readiness/safe-mode restored verbatim,
  candidate removed, both verified points retained — the
  post-selection point remains a valid rollback target — exit
  1 `hard_failure`, `details.previous_retained: true`,
  `bootstrap.failed` audited iff appendable, no automatic
  retry; a failed compensation enters safe mode with
  `previous_retained: false`); events already appended before
  the failure stand, and no `bootstrap.ready` follows it. The
  operator's re-run is still a catalog change (the live copy
  still differs) and allocates fresh point ids. Audit order for a
  catalog-change bootstrap, including which events may intervene
  and the failure/failed-compensation order, is the canonical
  AuditEvent audit-order statement, incorporated by reference.
  The reported recovery point — `recovery.promoted.detail.
  point_id`, `bootstrap.ready.detail.recovery_point_id`, and the
  CLI `recovery_point_id` — is always the **post-selection**
  point, never the pre-change point, whose id appears only in
  its own point events and `rollback --list`. A first bootstrap
  records the adopted `catalog_version` in
  `bootstrap.selected`. No other command adopts a catalog:
  policy/routing candidates carry the generation's manifest
  (generation carry-over above), and editing catalog files in
  the repo changes nothing live until a bootstrap adopts them.
- **Code change (rollback checkout)** → schema-version
  compatibility check above (`kind: schema_compatibility`); the
  target point's own recorded acceptance already passed at its
  creation.
A failed acceptance check aborts the change before promotion in
every flow.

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
never clear it.
**Stale record beside a reachable replacement (cycle 6,
normative)**: reachability is a fact about the endpoint, ownership
a fact about the record, and the two are reported independently.
If the recorded pid is dead/start-time-mismatched **but the
endpoint answers**, the daemon now answering is not the recorded
process: the daemon object reports `reachable: true`,
`started_by: external`, `pid: null` (the answering process's pid
is unknown and is never guessed from the stale record),
`startable: false`. Read-only commands report exactly that (plus
a `status` warning / doctor `stale_daemon_record` advisory
— DoctorRecord canonical enumeration); the
next write-capable command that reads the map clears the stale
key under the daemon lock, after which the daemon is simply
external. `--stop-daemon` in this state refuses exit 2
`daemon_external` — the reachable daemon is external and is never
stopped — and the stale key is cleared during that eligibility
check even though the refusal writes no `doctor-last.json`/
`doctor.checked` (clearing a stale key is housekeeping, not a
doctor verdict). A stale record with an **unreachable** endpoint
reports `reachable: false`, `started_by: null`, `pid: null`, and
`--stop-daemon` refuses exit 2 `daemon_not_recorded`, likewise
clearing the key. A record whose pid+start time verify **and**
whose endpoint answers is the only `started_by: teli` case; a
verified record whose endpoint does not answer reports
`started_by: teli`, `reachable: false`, `pid` as recorded (the
process lives; the daemon is not answering) and `--stop-daemon`
may stop that verified pid.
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
object reports `endpoint: null`, `pid: null`, `started_by: null`
(the child's actual loopback URL is recorded only in the
model-lock registry's `resident.endpoint`, ModelLock below, so
`status`/`doctor` in another process can probe it read-only).
`mlx`/`stub` — in-process (MLX has no daemon kind, cycle 5);
`endpoint: null`, `pid: null`, `started_by: null`, `startable:
false` (`stub` is test-only).
**`reachable`/`startable` — exact definitions (cycle 5)** for the
contracted daemon object (`startable` is true exactly when
down-but-startable, so `reachable: true` implies `startable:
false` in every row):
| Backend | `reachable` | `startable` |
|---|---|---|
| `ollama` | a one-off GET of the normalised endpoint's version route answers within 2 s | not reachable **and** `ollama` binary present+executable, version in range, and endpoint host loopback |
| `llama.cpp` / `vllm` | the model-lock registry verifies a live owner whose `resident.backend_id` is this backend and a one-off GET of `resident.endpoint`'s health route answers within 2 s; no live registry/resident ⇒ `false` | not reachable **and** the server binary (`llama-server`/`vllm`) is present+executable with version in range (the adapter can start its per-model child; no pre-existing daemon is needed or adopted) |
| `mlx` / `stub` | the model-lock registry verifies a live owner whose `resident.backend_id` is this backend (the model is loaded in that process); otherwise `false` | always `false` — in-process, there is no daemon to start; availability is the package/platform rule (Catalog) |
| `api` | `null` — never probed by status/doctor | always `false` |
Selection availability uses the same facts: `ollama` =
reachable-or-startable as defined; `llama.cpp`/`vllm` = binary +
version (reachable-or-startable collapses to startable, since the
child is per-model); `mlx` = package + version + platform;
`api` = endpoint + credential + `allow_api`; `stub` = test flag.
`api` daemon object: `endpoint` = normalised policy endpoint or
`null`, `reachable: null` (status/doctor never probe the API — no
network call is made to answer), `startable: false`, `started_by:
null`, `pid: null`. `teli status`/`doctor` show daemon
reachability + ownership in the contracted daemon object
(contracts/cli.md); `doctor` reports down-but-startable without
starting it (a reachability probe is a one-off check, never a daemon
start).

## Readiness (JSON: `state/readiness.json`) — persisted readiness

`{schema_version, state_id, state, reasons[], at, preset_id}` where
`state_id` is the state-dir identity (RecoveryPoint identity;
always recorded — copied from `state/state-id.json` when first
written, including a safe-limited record with no config; a
pre-cycle-5 record missing the field is read as the recorded/
recovered id, reported by doctor as the
`legacy_readiness_state_id` advisory (DoctorRecord canonical
enumeration), and rewritten on the next readiness write),
`state` is exactly `ready` | `safe-limited`, `reasons[]` is a (possibly empty)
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
**Readiness combinations — complete table (cycle 5, normative)**.
Effective readiness and the headline behaviours for every
combination of persisted record × config × safe-mode overlay
(`preset mismatch` = a `ready` record whose `preset_id` differs
from the config's `preset_id`, or whose `state_id` differs from
the config's — an integrity problem, effective `safe-limited`
with reason `readiness_preset_mismatch`, never silently ready):
| Record | Config | Safe-mode | Effective | `run`/`resume` | `doctor` |
|---|---|---|---|---|---|
| absent | absent | absent | `unbootstrapped` | exit 2 | exit 2 `not_bootstrapped` (all forms; creates nothing) |
| absent | absent | present | `safe-mode` | exit 3 `safe_mode`, no goal | works (safe-limited check set); `--clear-safe` can clear it |
| absent | present | absent | `safe-limited` (`readiness_record_missing`, integrity) | exit 3, no goal | integrity failure, enters safe mode |
| absent | present | present | `safe-mode` | exit 3 | integrity failure named; safe mode remains |
| `safe-limited` | absent | absent | `safe-limited` | exit 3 | works, safe-limited check set; `--safe` enters safe mode overlay exit 0; `--stop-daemon` exit 2 `daemon_not_recorded`; `--clear-safe` no-op form (DoctorRecord) |
| `safe-limited` | absent | present | `safe-mode` (record still safe-limited underneath) | exit 3 | works; `--clear-safe` on zero integrity returns to `safe-limited`, not ready |
| `safe-limited` | present | either | `safe-limited` (integrity: config beside safe-limited record) | exit 3 | integrity failure; safe mode entered/remains |
| `ready` | present, preset+state match | absent | `ready` | proceeds | full check set |
| `ready` | present, preset/state mismatch | either | `safe-limited` (integrity) unless safe-mode present, then `safe-mode` | exit 3, reason named | integrity failure; safe mode entered/remains; bootstrap/rollback rewrites the record |
| `ready` | absent | either | `safe-limited` (integrity: ready record, no config) unless safe-mode, then `safe-mode` | exit 3 | integrity failure |
| corrupt | any | either | `safe-limited` (`readiness_record_corrupt`, integrity) unless safe-mode, then `safe-mode` | exit 3, reason named, no goal | integrity failure; bootstrap/rollback is the repair |
| any | corrupt | either | `safe-limited` (`config_corrupt`, integrity) unless safe-mode, then `safe-mode` | exit 3, no goal | integrity failure (contracts/cli.md corrupt-state table) |
| any | any | corrupt file | `safe-mode` (fail closed: a corrupt safe-mode record is treated as safe mode present, reason `safe_mode_record_corrupt`) | exit 3 | `safe_mode_record` integrity failure (DoctorRecord canonical enumeration, incl. healthy/`--clear-safe` behaviour) |
Bootstrap and rollback are the repairs that rewrite the record in
every integrity row; neither is blocked by safe mode or
safe-limited (their own interlocks still apply).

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

**Doctor check classification (canonical enumeration, normative —
the sole statement of doctor checks and their severities;
plan.md, contracts/cli.md, tasks.md, and every other section of
this document incorporate it by reference and state only local
context; the closed `check` vocabulary in contracts/cli.md is
exactly the check names below)**: every doctor check is exactly
one of **integrity** or **advisory**, each reported entry is
`{check, severity, detail, remedy}`, and every normative doctor
outcome anywhere is one of these named checks — no other check
name or severity exists. A check whose subject is expectedly
absent in the current shape (no config/DB/generation/daemon in
safe-limited or safe-mode-without-config, Doctor in safe-limited
below) is not run and is not a problem; every other check runs
in every form that runs checks.
Integrity checks:
- `catalog_manifest` — catalog manifest hashes / complete
  validation (mismatch/missing/unlisted file, malformed catalog).
- `audit_chain` — audit hash-chain verification (corrupt
  non-tail line or hash mismatch, including a corrupt prefix with
  a torn fragment trailing it).
- `snapshot_rehash` — re-hash of **every recorded-verified
  recovery point**; a point in state `corrupt` (RecoveryPoint
  point states) is an integrity failure even though it is no
  longer considered verified, doctor never scopes this check to
  currently-verified points only, and it excludes exactly the
  `retired` points (operator-acknowledged, advisory below).
- `config_valid` / `policy_valid` — config/policy schema +
  cross-field validity (incl. the `api_credential_env` name
  rules; a stored policy violating them is `policy_valid`).
- `readiness_record` — readiness record present/valid and
  preset-and-state matching when a config exists, and the other
  integrity rows of the readiness combinations table (missing/
  corrupt record, mismatch, `safe-limited` record beside a
  config, `ready` record with no config).
- `db_integrity` — DB `integrity_check`.
- `current_generation` — `current` symlink resolves to a
  complete generation.
- `state_id_agreement` — `state_id` agreement between config
  and readiness and among the identity traces; disagreeing
  sources, or point traces with no recoverable id
  (`state_id_unrecoverable` / `state_id_mismatch`, named in
  `detail`), are this check.
- `safe_mode_record` — `safe-mode.json` present but
  corrupt/unparseable/schema-invalid. It fails closed as safe
  mode present (readiness combinations table): `healthy: false`,
  plain doctor exits 1, and `--clear-safe` cannot clear it
  (exit 1, record untouched) — doctor never overwrites, repairs,
  or deletes a corrupt safe-mode record, and plain/`--safe`
  treat it as safe mode already present (original file kept, no
  duplicate `recovery.safe_mode_entered`); it clears only once
  the record parses again (operator repair, after which
  `--clear-safe` applies its usual zero-integrity rule) or a
  successful bootstrap/rollback removes it. `doctor-last.json`/
  `doctor.checked` are still written/appended naming it, subject
  to the corrupt-audit rules below.
Advisory checks:
- `daemon_reachable` — daemon down-but-startable, or daemon
  unreachable/external (detail distinguishes; doctor never
  starts a daemon).
- `stale_daemon_record` — stale daemon record beside a
  reachable replacement (DaemonRecord), including a failed
  clear of the stale key (detail names the failure).
- `model_resident` — model not resident.
- `stale_claim` — stale claim awaiting reclaim.
- `unverified_points` — `unverified` (never recorded-verified)
  recovery points present, incl. an incomplete reservation.
- `retired_points` — `retired` recovery points present
  (justification named).
- `catalog_changed_since_promotion` — live generation
  `catalog-manifest.json` differing from the repo manifest
  (including the legacy-unknown marker / missing copy —
  generation carry-over).
- `audit_index` — missing (beside an existing audit log)/
  stale/corrupt rebuildable audit index.
- `resume_jump_counter` — corrupt resume-jump counter (treated
  as `{null, 0}`, rewritten on the next claim, plan.md writer
  matrix).
- `disk_headroom` — disk headroom below the state ceiling but
  approaching it.
- `stale_pre_bootstrap_policy` — stale pre-bootstrap
  `policy.json` beside a live generation, including a failed
  removal of it (detail names the failure).
- `torn_audit_tail` — torn audit tail (doctor verifies the
  prefix, truncates an only-torn tail first — below — and
  reports the truncation as this advisory).
- `legacy_readiness_state_id` — legacy readiness record
  missing `state_id` (Readiness): read as the recorded/
  recovered id, rewritten on the next readiness write, never
  an integrity failure on its own (a `state_id` that then
  disagrees is `state_id_agreement`/`readiness_record` above).
- `gap_index_row` — a GapRecord index row missing for an
  audit-recorded gap, pending reconciliation by the next
  write-capable command that reads gaps (plan.md writer
  matrix); doctor reports it and does not itself insert the
  row, so the advisory persists across doctor runs until that
  reconciliation.
- `stale_pidfile` — stale pidfile (pid dead or start-time
  mismatched); doctor, as a write-capable observer, removes it
  and reports this advisory, and a failed removal is this same
  advisory with the failure named in `detail`, the record left
  for the next write-capable observer.
- `stale_holder_record` — stale maintenance holder record (a
  dead holder entry, or an expired release grace); doctor, as a
  write-capable observer, synthesizes/clears it per the plan.md
  lock protocol and reports this advisory, and a failed
  clear/synthesis is this same advisory with the failure named
  in `detail`, the record left for the next write-capable
  observer. A live holder and an unexpired grace are not this
  advisory.
**Healthy means exactly: zero integrity problems.** Advisories
never make doctor unhealthy and never change its exit code
(0 healthy even with advisories; 1 iff an integrity problem
exists), never block `--clear-safe`, and never enter safe mode;
a down-but-startable daemon is advisory, full stop. A failed
stale-record clear/synthesis is advisory under the check above,
never fatal. Doctor is a **write-capable command**:
under the audit flock it first **verifies** the audit chain
(complete-line prefix, read-only — AuditEvent torn-tail rule),
and only if the sole defect is a torn final fragment does it
truncate that fragment before checking; then it runs checks,
writes `doctor-last.json`, and appends `doctor.checked` —
verify-then-truncate-then-report, so the report describes the
state after any truncation it performed. The
`audit.tail_truncated` placement, including the doctor
terminal-truncation exception, is the canonical AuditEvent
audit-order statement. A corrupt prefix,
with or without a torn fragment, is never truncated or
appended to (corrupt-audit rules below).
**Doctor lock protocol (cycle 4, normative)** — lock ordering is
maintenance → daemon → audit, never the reverse (plan.md):
plain `doctor` takes the maintenance lock **shared** (wait bound
120 s; timeout exits 2, `error.code = maintenance_timeout`, writing
nothing — no truncation, no `doctor-last.json`, no audit event), then
the audit flock to verify the chain and truncate an only-torn
tail (above), runs checks against the
generation `current` resolves to under that shared hold (so no swap
can interleave — **snapshot consistency**: every check in one
doctor run reads that one resolved generation plus the state files
as read under the same hold; a check never mixes two generations),
clears stale daemon keys under the daemon lock. **Ordering of
`doctor-last.json` vs audit (cycle 5)**: `doctor-last.json` is
written first (atomically), then `doctor.checked` is appended —
exactly once per invocation, describing the final check run. If
the shared-hold checks find no integrity problem, that is the
final run: write `doctor-last.json`, append `doctor.checked`,
exit 0. If they find integrity problems, doctor must enter safe
mode, which a shared hold cannot do: it writes **nothing yet**,
releases shared, acquires **exclusive** (wait 120 s; no
shared→exclusive upgrade), re-resolves `current`, re-verifies
the audit chain under the audit flock (a corrupt prefix found
now — torn fragment or not — puts the remaining writes under
the corrupt-audit rules below: safe-mode file still written,
no truncation, no `doctor-last.json`, no append; an only-torn
tail found now is truncated and reported as the
`torn_audit_tail` advisory of the final run), and **re-runs the
integrity checks** under the exclusive hold, and the recheck is the final run: if the
recheck is clean (the fault was repaired concurrently), no safe mode is entered, `doctor-last.json` +
`doctor.checked` record the clean recheck, exit 0; if problems
remain, it writes `safe-mode.json`, then `doctor-last.json`, then
appends `doctor.checked` followed by
`recovery.safe_mode_entered`, exit 1. If safe mode is already
present, its `entered_at`/`entered_by`/`reason` are left
unchanged and no duplicate `safe_mode_entered` is appended. If
the exclusive acquisition times out, doctor writes
`doctor-last.json` from the shared-hold results and appends
`doctor.checked` (audit flock), still exits 1 naming the
problems, and warns in `warnings[]` that safe mode was **not**
entered (retry is the operator's move) — unless the audit log
is corrupt, in which case the corrupt-audit rules below win:
no `doctor-last.json`, no append, and `warnings[]` names both
the unentered safe mode and the skipped writes.
`doctor --safe` takes **exclusive** from the start (wait 120 s, else
exit 2 writing nothing), verifies the audit chain and truncates
an only-torn tail, runs checks, writes
`safe-mode.json` (`entered_by: operator`) regardless of the check
result — if safe mode is already present the original record is
kept and no duplicate event is appended — writes `doctor-last.json`,
audits `doctor.checked` then `recovery.safe_mode_entered` (when
newly entered), and exits 0 (safe mode applied) with
`healthy` reporting the checks honestly. It works in safe-limited
and in safe-mode-without-config (Readiness table); truly
unbootstrapped (no config, no readiness record, no safe-mode
record) it exits 2 `not_bootstrapped` and creates nothing.
`doctor --clear-safe` takes **exclusive** (wait 120 s, else exit 2, safe mode untouched),
verifies the audit chain and truncates an only-torn tail, checks,
and clears `safe-mode.json` + audits
`doctor.checked` then `recovery.safe_mode_cleared` only on zero integrity problems
(exit 0); on any integrity problem it exits 1 and safe mode remains.
**With no safe mode present (cycle 5)** it is not a silent no-op:
it still runs the full checks, writes `doctor-last.json`, and
audits `doctor.checked`; exit 0 when healthy, and on an integrity
problem it behaves like plain doctor — enters safe mode
(`entered_by: doctor`, `recovery.safe_mode_entered` after
`doctor.checked`) and exits 1, because the exclusive hold it
already has is exactly what safe-mode entry needs. Clearing safe
mode over a safe-limited record returns effective readiness to
`safe-limited`, never to ready.
`doctor --stop-daemon` takes **exclusive** (wait 120 s, else exit 2,
daemon untouched) so no claim can start a goal against the daemon
between the active-goal check and the kill. Inside the lock it
first verifies the audit chain under the audit flock: a corrupt
prefix (torn fragment or not) refuses exit 1 `integrity_failure`
before eligibility or any act, with nothing truncated or
written; an only-torn tail is truncated there and that
truncation stands even if eligibility then refuses (the doctor
terminal-truncation exception in the canonical AuditEvent
audit-order statement).
**Eligibility first (cycle 5)**: it then re-resolves
`current`, reads the config's backend@endpoint, and refuses — exit 2 `goal_active` if a
goal is `planning`/`running` in this state dir, exit 2
`daemon_external` for a reachable daemon with no record here,
exit 2 `daemon_not_recorded` when no Teli-started record exists
for the current backend@endpoint (including safe-limited/no-config,
where there is no backend at all) — **before** running checks or
writing `doctor-last.json`/`doctor.checked` (the verified
only-torn truncation above stands and is audited). On the
success path it then runs the full checks (snapshot-consistent, as plain doctor),
verifies pid + start time, SIGTERMs the daemon, waits up to 10 s,
SIGKILLs if still alive, clears that one map key under the daemon
lock, writes `doctor-last.json`, and audits `doctor.checked` then
`backend.daemon_stopped`. `healthy` reports the checks honestly:
exit 0 only when the daemon was stopped **and** zero integrity
problems were found; if integrity problems exist the daemon is
still stopped, safe mode is entered under the same exclusive hold
(`recovery.safe_mode_entered` after `doctor.checked`), and the
exit is 1 with the doctor object.
`doctor --retire-point S<n> --justification "<text>"` takes
**exclusive** (wait 120 s, else exit 2, nothing written) and
follows RecoveryPoint retirement above: eligibility (point
currently `corrupt`, justification non-empty, audit chain
verified appendable) is checked inside the hold before any
write or truncation — a corrupt prefix, torn fragment or not,
refuses exit 1 `integrity_failure` with nothing truncated or
written; on success it first truncates an only-torn tail
(placement per the canonical AuditEvent audit-order statement),
then appends `recovery.point_retired`, updates the DB row
index, re-runs the checks, writes `doctor-last.json`, appends
`doctor.checked`, and exits with the post-retirement verdict
(0/1, doctor object). It never enters or clears safe mode by
itself.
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
equality with the **live generation's** copy for copy-forward
candidates (cycle 6 — the candidate carries that manifest, above;
equality with the *repo* manifest is required only of a bootstrap
candidate, which is the catalog-adopting flow), the candidate
config's `preset_id` **exists in the repo catalog** under complete
validation (a catalog edit that removed the live preset therefore
fails a policy/routing candidate check with `integrity_failure`
and the remedy is re-bootstrap to adopt the new catalog — the
change is never promoted against a preset that no longer exists;
a malformed repo catalog fails the same way), and (for a
snapshot-copy candidate) snapshot manifest re-hash, its retained
manifest checked by re-hash rather than equality — an older
catalog is not a candidate failure, and the preset-exists check
for a rollback candidate runs against the tagged checkout's
catalog. A candidate missing `catalog-manifest.json` fails the
check; the legacy-unknown marker (generation carry-over) passes
exactly the carried-copy / snapshot-copy checks above and fails a
bootstrap candidate, which must carry the repo manifest. Pre-existing live-state checks
(audit chain, readiness record, safe-mode overlay, daemon
reachability, older recovery points, stale claims) are **not**
candidate checks and cannot fail a candidate. Plain `doctor` reuses
the same pure check functions over the live generation and adds the
live-only checks plus its writes.
**Doctor on a corrupt audit log (cycle 6, normative)** — a
corrupt non-tail line / hash mismatch is an integrity problem,
but the audit log is also doctor's own recording medium, so the
writes are defined exactly. Plain `doctor`, `--safe`, and
`--clear-safe` still run their checks; plain/`--safe` still
write `safe-mode.json` (**safe-mode entry still happens** on
the integrity failure — the overlay is a file, and failing
closed must not depend on the corrupt medium), but
`--clear-safe` **cannot clear safe mode while the audit is
corrupt** (the corruption is itself an integrity problem, so
safe mode remains), and no form
writes `doctor-last.json` or appends an audit event
(no `doctor.checked`, no `recovery.safe_mode_entered`/`_cleared`):
appending to a corrupt chain would extend the corruption, and a
`doctor-last.json` claiming a checked state the audit cannot
corroborate would be a false heartbeat. The doctor object is
still emitted (exit 1 plain/`--clear-safe` — `--clear-safe`
cannot succeed while the audit is corrupt, safe mode remains;
exit 0 `--safe` with `healthy: false`) with `warnings[]` naming
`audit_corrupt` and the skipped writes. `--stop-daemon` and
`--retire-point` on a corrupt audit refuse **before acting**
(exit 1 `integrity_failure`, error object; daemon untouched, point
not retired) because their acts require their audit events
(`backend.daemon_stopped`, `recovery.point_retired`) to be
recordable. Verification precedes any truncation in every
form (lock protocol above), so this is decided before doctor
writes anything audit-side: an **only-torn** tail (complete-line
prefix verifies) is not corruption and follows the
verify-then-truncate-then-report rules; a corrupt prefix with
a torn fragment trailing it is corrupt, full stop — the
fragment is left in place, `warnings[]` names the skipped
truncation alongside the other skipped writes, and no form
truncates or appends. The same verification gate is re-applied
immediately before each form's act and again before the final
run's `doctor-last.json` write and audit append, so corruption
appearing after the initial checks is caught the same way (an
only-torn tail then is truncated and reported as the
`torn_audit_tail` advisory of that final run, placement per the
canonical AuditEvent audit-order statement, and the form
proceeds normally). **Mid-run corruption, per form (normative)**: in every case below the
doctor object (where stated) carries an `audit_chain` integrity
entry in `problems[]`, `healthy: false`, and a `warnings[]` entry
`audit_chain: audit_corrupt …` naming the skipped
`doctor-last.json` write and audit append(s); no event is
appended after the corruption is detected, and events already
appended stand (an `audit.tail_truncated` appended before
detection is then the run's last event — the doctor
terminal-truncation exception in the canonical AuditEvent
audit-order statement). `--safe`: the safe-mode file is still
written (or the existing record kept), no `doctor-last.json`, no
`doctor.checked`/`recovery.safe_mode_entered` append, exit 0
doctor object. `--clear-safe`: corruption at the pre-act gate
means safe mode is **not** cleared, exit 1 doctor object; if it
is detected only after the clear, the recorded previous
safe-mode record is restored verbatim (or, when none was
present, safe mode is entered `entered_by: doctor`), no
`doctor-last.json`/`doctor.checked`/`recovery.safe_mode_cleared`
append, exit 1 doctor object, warnings naming the restored/
entered safe mode. `--stop-daemon`: corruption at the pre-act
gate (after eligibility and checks, before SIGTERM) refuses
exit 1 `integrity_failure` error object, daemon untouched, no
`doctor-last.json` or append; if detected only after the daemon
was stopped and its map key cleared, that act stands (it cannot
be un-stopped; the next start re-ensures it), safe mode is
entered by file under the same exclusive hold, no
`doctor-last.json`/`doctor.checked`/`backend.daemon_stopped`
append, exit 1 doctor object, warnings naming the stopped-but-
unaudited daemon. `--retire-point`: corruption at the pre-act
gate (before `recovery.point_retired` is appended) refuses
exit 1 `integrity_failure` error object, nothing written or
truncated, point not retired; if detected only after
`recovery.point_retired` was appended, the retirement stands
(the DB row index update still completes), no
`doctor-last.json`/`doctor.checked` append, exit 1 doctor
object carrying `retired_point_id`, and safe mode is neither
entered nor cleared by the retirement itself. Plain `doctor`
follows its exclusive-recheck rules above to the same end state
(safe-mode file written, no `doctor-last.json`, no append,
exit 1 doctor object). Repair of a
corrupt audit is manual/operator (restore from backup); no command truncates,
rewrites, or rolls back a corrupt audit log.
**Doctor in safe-limited (cycle 4)**: with a `safe-limited` readiness
record and no config, doctor still runs the canonical check
enumeration above, with the applicability rule stated there:
absent config/DB/`current` is the expected safe-limited shape,
not an integrity problem, the daemon object is `null` and daemon
reachability is not checked, and the checks that do run keep
their canonical severities (a `corrupt` point, a corrupt
readiness record, a config present beside a safe-limited record,
and a corrupt safe-mode record are integrity here too).

## ModelLock registry (JSON: `state/model-lock.json` + `state/model-lock.lock`)

One resident local model (FR-009). Ownership is an `flock` on
`model-lock.lock` held for the whole residency/switch; the registry
file is `{schema_version, owner_pid, owner_start_time, goal_id,
claim_generation, resident, acquired_at, updated_at}` where
`resident` is `{model_id, digest, backend_id, context_tokens,
endpoint}` or
`null` exactly during an unload→load transition (cycle 4).
`resident.endpoint` (cycle 5) is the adapter-managed child's
loopback URL for `llama.cpp`/`vllm` and `null` for every other
backend; it exists so `status`/`doctor` can compute
`reachable` exactly (DaemonRecord) without owning the child.
Every field is cited as `ModelLock.<field>` in tasks.md
(`ModelLock.resident.model_id` etc. for the nested record). The owner
writes the registry atomically on acquire, on every resident
transition (`current → null → candidate` during a routing switch,
same owner throughout — the lock is never released between unload and
load), and removes it on release only if pid + start time still match
itself. A registry file whose flock is free or whose owner is
dead/start-time-mismatched is stale: read-only commands report no
resident model, and the next acquirer overwrites it. `status` reports
residency from this registry only when the owner verifies alive.

## State-dir records (JSON: holder / identity / resume-jump / pidfile)

Four small state-dir files are named records, cited in tasks.md
as `Entity.field` like every other constrained record; their
protocols are normative where stated and are not restated here.
**MaintenanceHolderRecord** (`state/maintenance-holder.json`):
`schema_version`, `holder`, `last_released`, where each of
`holder`/`last_released` is `null` or an entry
`{holder_kind, operation, pid, process_start_time, goal_id,
goal_id_unknown, acquired_at, released_at}` cited as
`MaintenanceHolderRecord.holder.holder_kind`,
`MaintenanceHolderRecord.holder.operation`,
`MaintenanceHolderRecord.holder.pid`,
`MaintenanceHolderRecord.holder.process_start_time`,
`MaintenanceHolderRecord.holder.goal_id`,
`MaintenanceHolderRecord.holder.goal_id_unknown`,
`MaintenanceHolderRecord.holder.acquired_at`,
`MaintenanceHolderRecord.holder.released_at`, and likewise
`MaintenanceHolderRecord.last_released.holder_kind`,
`MaintenanceHolderRecord.last_released.operation`,
`MaintenanceHolderRecord.last_released.pid`,
`MaintenanceHolderRecord.last_released.process_start_time`,
`MaintenanceHolderRecord.last_released.goal_id`,
`MaintenanceHolderRecord.last_released.goal_id_unknown`,
`MaintenanceHolderRecord.last_released.acquired_at`,
`MaintenanceHolderRecord.last_released.released_at`
(`holder_kind` closed enum, `goal_id`/`released_at`
nullability, and `goal_id_unknown` — `true` exactly when
`goal_id` is `null` because the active goal was unreadable at
acquisition, `false` for a recorded goal and for known-none:
plan.md lock protocol). **StateIdentityRecord**
(`state/state-id.json`): `schema_version`, `state_id`,
`incarnation_id` (hex, or `null` exactly on a recovery rewrite),
`created_at`, `recovered` (`true` only on a recovery rewrite,
absent otherwise — RecoveryPoint identity above).
**ResumeJumpCounter** (`state/resume-jumps.json`):
`schema_version`, `oldest_queued_goal_id` (goal id or `null`
exactly when `count` is 0), `count` (int ≥ 0), `updated_at`
(plan.md writer-matrix stores). **PidfileRecord**
(`state/run.pid`): `schema_version`, `pid`,
`process_start_time`, `goal_id` (plan.md pidfile lifecycle).

## GapRecord (SQL `gap_records`) — FR-014/015 (data only in v1)

`schema_version`, `id`, `detected_at` (first occurrence),
`last_seen_at` (latest occurrence), `capability`, `cause` (closed
enum: `unsupported` | `unavailable` | `repeated_failure` |
`routing_exhausted` | `reload_failed`), `dedup_key` (below),
`occurrence_count` (int ≥ 1), `evidence[]` (audit seqs / artifact
hashes, appended across occurrences), `needed`, `existed`,
`why_failed`, `acceptance_criteria`, `status` (closed enum:
`open|acknowledged|deferred|addressed|closed`), `closed_at`
(timestamp or `null`), `resolution` (text or `null`).
**Lifecycle (cycle 6, normative)**: a gap is created `open`. In v1
no command transitions it further by hand — `acknowledged` and
`deferred` are the recorded states a later operator/evolution
surface sets (acknowledged = seen and accepted as real; deferred
= acknowledged and deliberately postponed), kept as data seams.
`addressed` is terminal: a later release's promoted change claims
to fix it (`resolution` names the change). `closed` is terminal:
the capability is provisioned again — a successful bootstrap or
routing swap whose selected preset provides the capability
(its control model lists the capability in
`ModelRecord.capabilities[]`; a `deferred` capability is
therefore never closed in v1) closes every non-terminal gap for
that capability, whatever its `cause` — or the record is
superseded. **Closure sweep (normative)**: every successful
bootstrap and every successful routing swap runs the sweep, so
a closure missed by an earlier failure is retried by the next
swap. Bootstrap closes inside its exclusive hold, at the
`gap.closed` position in the canonical AuditEvent audit-order
statement — a bootstrap that fails before the sweep
closes nothing; closures already appended before a later
`bootstrap.ready` append failure stand and are not reopened
when that failure's compensation rolls the swap back
(acceptance ordering). Routing closes at the position that
statement states, before the goal continues. Per gap, in
`detected_at` order: append `gap.closed` `{gap_id, capability,
cause, dedup_key, preset_id, closed_by}` (material, fsynced;
actor per AuditEvent), then write the row — `status: closed`,
`closed_at` = the event's `ts`, `resolution` =
`provisioned by <preset_id> via bootstrap` / `via routing`
exactly. The row write follows the gap writer rule (plan.md
writer matrix): audit first, a failed/deferred row write is
reconciled from the `gap.closed` event by the next write-capable
command that reads gaps, never double-closed. If the
`gap.closed` append itself fails, the swap stands (closure never
rolls back a promotion), the gap stays non-terminal, the
failure is reported in the operation's output, and the next
successful swap's sweep retries it.
Terminal records never reopen; a recurrence after `addressed`/
`closed` creates a fresh `open` record. `status` `open_gaps`
counts exactly the non-terminal records
(`open`+`acknowledged`+`deferred`).
**Dedup (cycle 6, normative)**: `dedup_key` is
`<capability>:<cause>`; at most one non-terminal record exists per
dedup key (unique partial index over non-terminal rows). A repeat
trigger with an existing non-terminal key **updates that record**
— `occurrence_count` incremented, `last_seen_at` refreshed, new
evidence appended, `needed`/`why_failed` refreshed to the latest
observation — and audits `gap.updated`; only a trigger with no
non-terminal match inserts a row and audits `gap.recorded`. The
audit event is appended before the row write (plan.md writer
matrix); a deferred insert reconciles insert-if-absent by audit
seq, and an update reconciles by dedup key + occurrence count, so
reconciliation never double-counts an occurrence. v1 records gaps
(e.g. unsupported capability requested, repeated verification
failure); no evolution engine acts on them yet (Principle III
substrate).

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
