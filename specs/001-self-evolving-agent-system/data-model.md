# Data Model: Teli v1

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Entities from the spec's Key Entities, concretised for v1. Storage column:
**JSON** = file, **JSONL** = append-only audit, **SQL** = SQLite table,
**FS** = content-addressed artifact store. All records carry
`schema_version`. Timestamps are UTC ISO-8601. IDs are ULID-style strings
(sortable, generated locally, no coordination needed).

## HostProfile (JSON: `state/host-profile.json`) — FR-001

| Field | Type | Notes |
|---|---|---|
| `schema_version` | int | |
| `host_id` | string | opaque local ID, generated once, persisted |
| `probed_at` | timestamp | |
| `gpu[]` | list | name, vendor, `vram_total_mib`, `vram_used_mib`, compute_capability, driver_version |
| `memory` | object | `total_gib`, `available_gib`, `swap_gib`, `unified` (bool) |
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
Bootstrap verifies every file hash before use (FR-020).

**ModelRecord**: `id`, `name`, `source` (registry + repo), `digest`
(sha256), `size_bytes`, `quantization`, `context_max`, `license`
(spdx + commercial_use bool + notes), `capabilities[]` (coding, planning,
vision…), `provenance[]` (benchmark, version, date, score, source URL),
`runtime_requirements` (eligible_backends[], min_vram_mib incl. KV at preset
context, cpu_ram_mib when hybrid offload, required backend features).

**Preset** (operating configuration candidate): `id`, `tier`,
`control_model` (ModelRecord id), `context_tokens`, `fallback_preset_id`,
`budgets` (see Policy), `requires[]` (runtime names),
`eligible_backends[]` (**ordered preference list** — validator eliminates
by policy → availability → memory fit → required features and picks the
first survivor; research.md R-03), `offload` (none | hybrid; hybrid
requires `allow_offload` + validator RAM-headroom pass, research.md
R-04). Reference-tier presets declare `[ollama]` only until llama.cpp
provisioning exists; hybrid-offload presets declare `[llama.cpp]`
(R-03 provisioning note).

**Capability catalog file**: `catalog/abilities.json` (see Capability
below) is a catalog file like any other — listed in `Manifest.files`
with its SHA-256 and verified at bootstrap (FR-020).

**Profile/Tier**: `id`, match rules (min VRAM, ISA, RAM), `preset_chain[]`
(ordered fallback), `envelope` (usable VRAM budget, KV headroom).

## OperatingConfiguration (JSON: `state/config.json`) — FR-002

Selected preset + resolved values: `preset_id`, `control_model` (id +
digest), `backend`, `context_tokens`, `autonomy_mode`, `allow_api` (bool,
default false), `allow_offload` (bool, default false), `budgets`, `selected_at`, `selection_trail[]`
(ordered records of every rejected preset **and** every rejected backend
candidate, each with its rejection reason, plus the winning preset/backend
and the rule that selected it). Written by bootstrap; changes create a
recovery point first (FR-011).

**Source of truth**: `Policy` (below) is canonical for `autonomy_mode`,
`allow_api`, `allow_offload`, and `budgets`. The copies here are the
**resolved snapshot at selection time** (what bootstrap actually ran
with), kept for audit/reproducibility; they are never read back as live
policy. Live reads always go to `state/policy.json`; if the two differ,
Policy wins and the divergence is audit-logged.

## Policy (JSON: `state/policy.json`, versioned in git when in-repo)

`autonomy_mode` (`ask-always` | `ask-destructive` | `never-ask`, default
`ask-destructive`), `allow_api` (default false), `allow_offload`
(default false), `license_policy`, `budgets`. **Policy is the canonical
source** for these fields (see OperatingConfiguration snapshot note).
Revisable by operator command or audited AI revision with justification
(Principle I, FR-021/023).

Defaults (v1, written by bootstrap when no policy file exists):
`license_policy`: `{require_known_license: true,
require_commercial_use: false}` — a model with unknown/unrecorded license
is rejected; commercial-use permission is recorded in the catalog but
not required for the single-operator local default (tighten via policy).
`budgets`: `max_steps_per_goal: 100`, `max_wall_seconds_per_goal: 3600`,
`max_download_bytes: 21474836480` (20 GiB per acquire),
`max_disk_bytes_state: 53687091200` (50 GiB state ceiling),
`max_shell_seconds: 600` per shell action. Thresholds:
`gap_failure_threshold: 3` (verified failures of the same capability /
acceptance check before a GapRecord is created; an unsupported-capability
request records a gap immediately), `routing_fallback_threshold: 2`
(consecutive verification failures before preset/capability fallback,
FR-008).

## Goal (SQL: `goals`) — FR-004

`id`, `text`, `cwd`, `acceptance` (operator check command / criteria text),
`status` (`queued|planning|running|paused|blocked|verified|failed|stopped`),
`created_at`, `finished_at`, `outcome_summary`, `evidence_refs[]`,
`stop_requested` (bool, default false — set by `teli stop` in a separate
process, polled by the control loop; see plan.md cross-process mechanics).

State transitions: queued → planning → running ⇄ paused/blocked →
verified | failed | stopped. Terminal states are final; a retry is a new
goal linked by `retry_of`. `paused` (approval queued, or operator pause)
is exited only via `teli resume`, which reconstructs goal state from
SQLite + audit after process exit and re-presents any queued approval
for grant/deny (contracts/cli.md).

## WorkUnit (SQL: `work_units`) — FR-004/007

`id`, `goal_id`, `seq`, `title`, `capability` (coding|terminal|verify|…),
`acceptance_criteria`, `status`
(`pending|running|verified|failed|blocked|skipped`), `budget`
(steps/seconds), `attempts`, `result_ref` (artifact hash), `depends_on[]`
(v1: linear chain, field kept for DAG later).

## Action (JSONL audit + SQL `actions`) — FR-023 gate

Typed proposal from the control model: `id`, `work_unit_id`, `kind`
(`shell|file_edit|file_read|network|system`), `payload` (command / path +
diff / URL), `classification`
(`routine|destructive|irreversible|outward`, set by deterministic
classifier, never by model), `approval` (`not_required|approved|denied|
queued`), `executed_at`, `exit_code`, `output_ref` (artifact hash,
truncated inline preview).

## Capability (JSON: `catalog/abilities.json`, manifest-checksummed) — FR-008

`id` (coding, terminal, verification; gui/browser present as
`status: deferred`), `description`, `providers[]` (model ids / tool names),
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
Append-only; hash chain makes truncation/tampering detectable. Material
events fsync before the action they describe proceeds. **Material
(fsync) events**: `bootstrap.*` selection/readiness, `goal.*` lifecycle
transitions, `action.classified` when classification ≠ routine,
`action.approved`/`action.denied`/`action.queued`, `policy.*` revisions,
`mode.changed`, `recovery.*` (point created/verified, promote, rollback,
safe-mode), `gap.recorded`, `budget.override`, `goal.stopped`,
`goal.resumed`. Routine action completions and progress events append
without fsync.

## RecoveryPoint (SQL `recovery_points` + FS snapshot dir) — FR-011/017

`id` (`S0`, `S1`, …), `created_at`, `reason`, `git_tag`, `git_commit`,
`state_snapshot_path`, `manifest_hash` (hash of snapshot file manifest),
`verified` (bool, set only after re-hash check), `config_ref`.
Promotion pointer: `state/current` symlink → active snapshot. Rollback
requires `verified = true`; unverified points are listed but not promotable.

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
- Budgets enforced before execution, not after (FR-021).
- Terminal goal states immutable (FR-007).
