# Contract: `teli` CLI (v1)

**Feature**: `001-self-evolving-agent-system` | **Requirement**: FR-024

The CLI is v1's only operator interface. Commands are stable contract:
names, arguments, exit codes, and `--json` output shapes may be extended but
not broken within v1. Human output goes to stdout; progress/diagnostics to
stderr. Every state-changing command writes an audit event (closed
event-name list in data-model.md AuditEvent).

Global options — `--state-dir DIR`, `--json`, `--quiet` — come **after the
subcommand** (`teli status --json`); `teli --json status` is a usage error
(exit 2). State directory resolves once, everywhere:
`--state-dir` > `$XDG_STATE_HOME/teli` > `~/.local/state/teli`.
`--quiet` suppresses progress output only — never approval prompts, never
`--json` output, never error messages. `--json` output is a single JSON
object per invocation (except `audit`, which emits JSONL), schema-versioned
with `schema_version: 1`; per-command fields are enumerated under each
command below. Config, policy, and DB are read/written through
`<state-dir>/current/`, **re-resolved on every write transaction** — no
cached generation path across a swap (data-model.md RecoveryPoint
layout, plan.md lock protocol).

**JSON error shape and nullability (normative, cycle 3)**: with `--json`,
any invocation exiting non-zero for an error/refusal (exit 1/2/3 where
no goal outcome object applies) emits exactly
`{schema_version: 1, error: {code, message, details}}` — `code` is a
snake_case string from the closed set `usage`, `not_bootstrapped`,
`safe_limited`, `safe_mode`, `interlock`, `maintenance_timeout`,
`invalid_preset`, `preset_ineligible`, `unknown_goal`,
`invalid_policy`, `recovery_point_failed`, `daemon_external`,
`daemon_not_recorded`, `goal_active`, `invalid_state`,
`no_recovery_point`, `rollback_failed`, `integrity_failure`,
`hard_failure`; `message` is the
human message (also printed to stderr in human mode); `details` is an
object (never `null`, possibly empty) carrying structured context
(e.g. `{goal_id}`, `{reasons[]}`, `{preset_id}`). Goal-outcome exits
(`run`/`resume` 0/1/4/5/6) emit the command's outcome object instead,
with `blocking_step` naming the failure. **Nullability**: every field
enumerated for a command is always present; arrays are never `null`
(empty instead); a field is `null` only where stated — `preset_id`/
`model_id`/`backend_id`/`recovery_point_id`/`active_goal_id`/
`last_recovery_point_id`/`blocking_step`/`outcome_summary` are `null`
when there is none; `daemon` is `null` only when unbootstrapped or no
backend is configured, otherwise the daemon object below with `pid:
null` when unreachable or external-unknown; `last_doctor` is `null`
before the first doctor run; `orphan_outcome` is `null` when no orphan
was executed; bootstrap `shadow_evaluation` is `null` exactly when no
shadow attempt ran (safe-limited exhaustion before any candidate
reached shadow, or validation-only failure) and otherwise the last
attempt's object; `autonomy_mode` in `status` is `null` exactly when
no policy file exists yet (pre-bootstrap with no `state/policy.json`)
or the policy file is corrupt (doctor names the corruption);
`daemon.endpoint`/`daemon.reachable` are `null` per the per-backend
rules in data-model.md DaemonRecord (`api` reachable is never probed
by status/doctor). **Daemon object** (identical shape in `bootstrap`,
`status`, and `doctor` output): `{backend_id, endpoint, reachable,
startable, started_by, pid}` where `started_by` is `teli` (recorded in
this state dir's `daemon.json` map under `"<backend_id>@<endpoint>"`),
`external` (reachable, no record here — operator- or other-state-dir-
started, never stopped by Teli), or `null` (unreachable, or a backend
with no daemon ownership); `startable`
is true exactly when down-but-startable (data-model.md availability).
Endpoint provenance/normalisation and the values for `api` (endpoint
from policy, `reachable: null`, `startable: false`, `started_by:
null`, `pid: null`), `stub` and `llama.cpp` (adapter-managed/
in-process: `endpoint: null`, `pid: null`, `started_by: null`) are
normative in data-model.md DaemonRecord. A stale daemon record is
reported by read-only commands as unreachable and cleared only by a
write-capable command.
**Write-capable vs read-only** commands are the closed enumeration in
data-model.md AuditEvent (doctor is write-capable; status/audit/policy
show/mode show/rollback --list/resume-list are read-only).
**Per-command JSON outcome vs error (cycle 4, normative)** — with
`--json`, exactly one of the command's outcome object or the error
object above is emitted, per this table (`error.code` values are the
closed set; refusal → code mapping is exhaustive):

| Command | Outcome object exits | Error object exits → `error.code` | Corrupt-state path (cycle 6) |
|---|---|---|---|
| `bootstrap` | 0 ready, 3 safe-limited (bootstrap object; `shadow_evaluation` null iff no shadow attempt ran) | 2 → `invalid_preset` (explicit preset invalid/tier mismatch), `interlock` (active/queued goals), `maintenance_timeout`; 1 → `hard_failure` (explicit-preset acquire/shadow failure, re-bootstrap exhaustion with `details.previous_retained: true`); 1 → `recovery_point_failed` (recovery-point snapshot creation failure — the single code for that failure in every command, never `hard_failure`); 1 → `integrity_failure` (corrupt existing state/catalog, corrupt-state table below) | 1 → `integrity_failure` (corrupt catalog complete-validation, DB, audit, or policy without `--force`+operator repair; corrupt readiness/config repaired by rewriting); `details.previous_retained` stated |
| `run` | 0/1/4/5/6 goal outcome object | 2 → `not_bootstrapped`, `preset_ineligible` (allow-flags), `usage` (invalid mode/cwd), `maintenance_timeout` (insertion wait; no goal persisted — or claim wait with `details.goal_id`, goal remains `queued`); 3 → `safe_limited` / `safe_mode` (incl. missing/corrupt readiness record, reason in `details.reasons[]`) | 1 → `integrity_failure` (corrupt DB/policy/audit, no goal persisted); 3 → `safe_limited`/`safe_mode` (corrupt/missing readiness or config, reason in `details.reasons[]`, no goal persisted) |
| `resume <id>` | 0/1/4/5/6 goal outcome object (+ `resumed_from_status`, `orphan_outcome`) | 2 → `unknown_goal`, `invalid_state` (terminal/not resumable), `not_bootstrapped`, `maintenance_timeout`; 3 → `safe_limited` / `safe_mode` | 1 → `integrity_failure` (corrupt DB/policy/audit, goal unchanged); 3 → `safe_limited`/`safe_mode` (corrupt readiness/config, goal unchanged) |
| `resume` (list) | 0 list object | 2 → `not_bootstrapped` | 1 → `integrity_failure` (corrupt DB — the list cannot be known; never an empty list); corrupt readiness/config does not block listing |
| `status` | 0 status object (incl. unbootstrapped/safe-limited/safe-mode; `autonomy_mode: null` pre-policy) | 2 → `unknown_goal` (`--goal`), `usage` (unreadable state dir) | 0 degraded status object for every corruption (corrupt config/policy/DB/audit/readiness/safe-mode named in `integrity_problems[]`, fields nulled per corrupt-state table); never `integrity_failure` |
| `audit` | 0 JSONL events (+ final torn-tail line if any; works pre-bootstrap when a log exists) | 1 → corrupt non-tail line (valid prefix + final integrity line); 2 → `not_bootstrapped` (no audit log at all), `unknown_goal` | 1 → valid prefix + final integrity line (corrupt non-tail/hash mismatch); torn tail is 0 + final torn-tail line |
| `pause` | 0 pause object | 2 → `unknown_goal`, `invalid_state` (blocked/terminal/no active goal), `maintenance_timeout` (flag not set, no SIGTERM), `not_bootstrapped` | 1 → `integrity_failure` (corrupt DB/audit; flag not set, no SIGTERM) |
| `stop` | 0 stop object | 2 → `unknown_goal`, `invalid_state` (terminal/no active goal), `maintenance_timeout` (flag not set, no SIGTERM), `not_bootstrapped` | 1 → `integrity_failure` (corrupt DB/audit; flag not set, no SIGTERM, goal unchanged) |
| `mode` show/set | 0 mode object | 2 → `usage` (invalid mode), `not_bootstrapped` (show, no policy), `maintenance_timeout`; 1 → `recovery_point_failed` | show: 1 → `integrity_failure` (corrupt policy); set: 1 → `integrity_failure` (corrupt policy/audit/catalog candidate check, nothing written) |
| `policy show` | 0 policy object | 2 → `not_bootstrapped` | 1 → `integrity_failure` (corrupt policy); corrupt config/DB does not block show |
| `policy set` | 0 set object (`recovery_point_id: null` only pre-bootstrap) | 2 → `invalid_policy` (unknown key/bounds/cross-field/missing `--justification` on a budget raise), `maintenance_timeout`; 1 → `recovery_point_failed` | 1 → `integrity_failure` (corrupt policy/audit, malformed catalog, candidate-check failure incl. preset no longer in catalog; nothing written, no point allocated) |
| `rollback --list` | 0 list object (`points: []` when none) | 2 → `not_bootstrapped` | 0 list object from union sources even with corrupt DB (DB rows omitted); corrupt audit: list from DB/snapshots/tags, retirement/recorded-verified read from DB index only, warning stated |
| `rollback` | 0 rollback object | 2 → `no_recovery_point` (none in state `verified`), `invalid_state` (unknown/`corrupt`/`unverified`/`retired` `--to` with `details.state`, dirty tree, schema downgrade), `interlock` (active/queued goals), `maintenance_timeout`, `not_bootstrapped`; 1 → `rollback_failed` | 1 → `integrity_failure` (corrupt audit — rollback cannot be audited, nothing touched; corrupt DB without `--force`); corrupt readiness/config/safe-mode repaired by the rollback itself |
| `doctor` plain | 0 healthy / 1 integrity problems — doctor object in both cases (`healthy` distinguishes), never the error object | 2 → `not_bootstrapped` (truly unbootstrapped only — safe-limited/safe-mode-without-config doctor works), `maintenance_timeout` (nothing written) | 1 doctor object (integrity problems incl. every corruption; safe mode entered); corrupt audit: doctor object, safe mode still entered, **no `doctor-last.json`, no audit append** (data-model.md) |
| `doctor --safe` | 0 doctor object (safe mode applied or already present; `healthy` honest) | 2 → `not_bootstrapped`, `maintenance_timeout` | 0 doctor object, `healthy: false` on corruption; corrupt audit: safe-mode file written, no `doctor-last.json`/audit append, warning stated |
| `doctor --clear-safe` | 0 cleared/healthy-no-safe-mode, 1 integrity problems (safe mode remains, or is entered if none was present) — doctor object both cases | 2 → `not_bootstrapped`, `maintenance_timeout` (safe mode untouched) | 1 doctor object, safe mode remains (any integrity problem incl. corrupt audit/point not retired; mid-run corruption after the clear restores/enters safe mode — doctor section); corrupt audit: no `doctor-last.json`/audit append |
| `doctor --stop-daemon` | 0 doctor object (daemon stopped, healthy); 1 doctor object (daemon stopped, integrity problems, safe mode entered) | 2 → `goal_active`, `daemon_external`, `daemon_not_recorded` (incl. safe-limited/no-config), `maintenance_timeout`, `not_bootstrapped` — eligibility refusals write no `doctor-last.json`/`doctor.checked` | 1 → `integrity_failure` error object before acting (corrupt audit — daemon untouched; mid-run corruption detected after the stop: 1 doctor object, stop stands, safe mode entered, no `doctor-last.json`/append — doctor section); other integrity problems: 1 doctor object, daemon stopped, safe mode entered; stale record + reachable replacement: 2 `daemon_external` |
| `doctor --retire-point S<n> --justification TEXT` | 0 doctor object (point retired, no other integrity problem), 1 doctor object (point retired, other integrity problems remain; safe mode untouched either way) | 2 → `usage` (missing/empty `--justification`), `invalid_state` (unknown point or state `verified`/`unverified`/`retired`, `details.state` named), `maintenance_timeout`, `not_bootstrapped` | 1 → `integrity_failure` before acting (corrupt audit — acknowledgement cannot be recorded, point not retired; mid-run corruption detected after `recovery.point_retired`: 1 doctor object, retirement stands, no `doctor-last.json`/`doctor.checked` — doctor section); corrupt DB does not block retirement (audit is the record, DB row is its index) |

**Corrupt state and malformed inputs (cycle 5, per-command paths completed cycle 6, normative)** —
`integrity_failure` (exit 1, error object unless the command's
outcome object is stated) is the single code for corrupt
DB/config/policy/audit/readiness/catalog encountered by a command
that cannot proceed; it is never `usage`/`not_bootstrapped`/
`hard_failure`. Per command:
| Corruption | Behaviour |
|---|---|
| Corrupt `readiness.json` / missing record beside config / preset-or-state mismatch | Effective `safe-limited` (data-model.md combinations table); `run`/`resume` exit 3 `safe_limited` with the reason in `details.reasons[]`, no goal persisted/changed; `status` exit 0 degraded object (below); `doctor` integrity failure exit 1, enters safe mode; `bootstrap`/`rollback` repair by rewriting the record |
| Corrupt `config.json` | Effective `safe-limited` (`config_corrupt`) or `safe-mode` if the overlay is present; `run`/`resume` exit 3, no goal; `status` exit 0 with `preset_id`/`model_id`/`backend_id`/`daemon`/`resident_model` `null` and the corruption named in `integrity_problems[]`; `doctor` integrity exit 1; `policy show` still works (policy is a separate file); `bootstrap`/`rollback` repair |
| Corrupt `policy.json` | `status` exit 0, `autonomy_mode: null`, corruption in `integrity_problems[]`; `policy show`/`mode` show exit 1 `integrity_failure`; `policy set`/`mode` set exit 1 `integrity_failure`, nothing written (no recovery point taken over a corrupt policy); `run` exit 1 `integrity_failure`, no goal persisted; `doctor` integrity exit 1; repair is rollback, or bootstrap only with `--force` after the operator removes/replaces the file (bootstrap never silently discards a corrupt policy) |
| Corrupt DB (`teli.db` fails `integrity_check`/unreadable) | `status` exit 0 degraded: `goals: []`, `active_goal_id: null`, `open_gaps: null`, `last_recovery_point_id: null`, corruption in `integrity_problems[]` (arrays stay arrays; `open_gaps` is the one stated `null`-when-unknown count); `run`/`resume`/`pause`/`stop` exit 1 `integrity_failure`, no goal persisted/changed; `rollback --list` exit 0 listing from snapshot dirs + in-scope tags + audit (union minus DB rows); `rollback` proceeds only with `--force` (live goals unknowable — stated in output), otherwise exit 1 `integrity_failure`; `bootstrap` exit 1 `integrity_failure`, previous state retained (it does not copy-forward or discard a corrupt DB); `doctor` integrity exit 1 |
| Corrupt audit (non-tail line / hash mismatch) | `audit` renders the valid prefix, then a final `{"integrity_failure": true, ...}` line (`--json`) / stderr warning (human), exit 1; `status` exit 0 naming it in `integrity_problems[]`; write-capable commands exit 1 `integrity_failure` before appending (nothing truncates a corrupt non-tail line) — including `bootstrap`/`rollback`, which therefore cannot repair over a corrupt audit; plain/`--safe`/`--clear-safe` `doctor` still runs: plain/`--safe` still enter/write safe mode by file, but `--clear-safe` **cannot clear safe mode while the audit is corrupt** (safe mode remains, or is restored/entered if corruption is detected after the clear — doctor section); no form writes `doctor-last.json` or appends an audit event (doctor object, exit per form, `warnings[]` names the skipped writes); `doctor --stop-daemon`/`--retire-point` refuse exit 1 `integrity_failure` before acting (data-model.md DoctorRecord). Verification of the complete-line prefix under the audit flock precedes any truncation: an only-torn **tail** is not corruption (verify-then-truncate-then-report), but a corrupt prefix with a torn fragment trailing it is corrupt — fragment left in place, nothing truncated or appended |
| Corrupt safe-mode record | Fail closed as safe mode present (combinations table); `status` exit 0, `safe_mode: {entered_at: null, reason: "safe_mode_record_corrupt", entered_by: null}`; `doctor` integrity exit 1 |
| Malformed catalog (bad JSON/schema/cross-validation/hash mismatch — data-model.md complete list) | `bootstrap` exit 1 `integrity_failure`, no config/readiness change, reasons in `details`; `doctor` integrity problem exit 1 (doctor object); `policy set`/`mode` set candidate check fails exit 1 `integrity_failure`, nothing written; `status`/`run` do not load the catalog and are unaffected |
| Malformed operator input (unknown preset/key/goal, invalid mode/value/cwd, bad flag form) | Exit 2 with `invalid_preset`/`invalid_policy`/`unknown_goal`/`usage` as tabulated — never `integrity_failure` |
Bootstrap recovery-point snapshot failure is exit 1
`recovery_point_failed` in every flow (bootstrap, policy, mode,
routing, AI revision refusal) — the single code; `hard_failure`
is only the remaining bootstrap hard failures. `details` on
bootstrap errors always carries `previous_retained` (bool).

**Residual JSON field definitions (cycle 6, normative)** — every
field named anywhere in this contract that is not already defined
under its command:
- `error.details` keys by code (object, never `null`; keys not
  listed for a code are absent, never `null`-filled):
  `usage`/`invalid_policy`/`invalid_preset`/`preset_ineligible` →
  `{reasons[]}` (strings, at least one) plus `preset_id`/`key`
  when one was named; `unknown_goal`/`goal_active` → `{goal_id}`;
  `interlock` → `{goal_ids[]}` (the refusing goals);
  `maintenance_timeout` → `{waited_seconds}` plus `goal_id` when a
  claim wait timed out; `safe_limited`/`safe_mode` → `{reasons[]}`;
  `integrity_failure` → `{reasons[]}` naming each corruption;
  `recovery_point_failed` → `{point_id}` (allocated id or `null`
  when allocation itself failed) and, on bootstrap,
  `previous_retained`; `hard_failure` → `{previous_retained,
  reasons[]}`; `daemon_external`/`daemon_not_recorded` →
  `{backend_id, endpoint}` (`endpoint` may be `null`);
  `invalid_state` → `{state}` for a recovery point, `{status}`
  for a goal; `no_recovery_point` → `{}`; `not_bootstrapped` →
  `{}`; `rollback_failed` → `{to_point_id, step, compensated,
  safe_mode_entered}`.
- `warnings[]` (doctor, status): array of strings, never `null`,
  empty when none; each string is `<check>: <human text>` with
  `<check>` from the doctor check vocabulary below.
- `selection_trail[]` entries: `{preset_id, backend_id, outcome,
  reason}` where `backend_id` is `null` for a preset-level
  rejection, `outcome` is exactly `selected|rejected`, `reason`
  is a string (`null` exactly on the selected entry).
- `shadow_evaluation.probes[]` entries: `{id, passed}` in CLI
  output (retries/failure kind are audit detail, not CLI fields);
  `probe_set_version` is the catalog `ProbeSet.probe_set_version`
  string.
- `goals[]` (status): `{id, status, pause_reason, blocked_reason}`
  with `pause_reason`/`blocked_reason` `null` when unset; resume
  list `goals[]` is `{id, status, reason}` where `reason` is the
  `pause_reason`/`blocked_reason` text or `queued`.
- `points[]` (rollback list): `{id, created_at, reason, git_tag,
  verified, state}`; `state` is exactly
  `verified|corrupt|unverified|retired`, `verified` is true
  exactly when `state` is `verified`; `created_at`/`reason` are
  `null` for a point known only from a tag/reservation with no
  manifest or audit record, `git_tag` is always the scoped tag
  string. Retired points additionally carry
  `retired_justification` (string); the key is absent otherwise.
- `integrity_problems[]` (status) and doctor
  `problems[]`/`advisories[]` entries: `{check, detail, remedy}`
  (status) / `{check, severity, detail, remedy}` (doctor,
  `severity` exactly `integrity|advisory`); `check` is one of
  `catalog_manifest`, `audit_chain`, `snapshot_rehash`,
  `config_valid`, `policy_valid`, `readiness_record`,
  `db_integrity`, `current_generation`, `state_id_agreement`,
  `daemon_reachable`, `stale_daemon_record`, `model_resident`,
  `stale_claim`, `unverified_points`, `retired_points`,
  `catalog_changed_since_promotion`, `audit_index`, `disk_headroom`,
  `stale_pre_bootstrap_policy`, `torn_audit_tail`,
  `resume_jump_counter`. `detail`/`remedy` are human strings,
  never `null`.
- `heartbeat`: `{state, active_goal_id, claim_heartbeat_at,
  age_seconds}`; `age_seconds` is an integer ≥ 0 when `state` is
  `active|stale`, `null` exactly when `not_applicable` (with
  `active_goal_id`/`claim_heartbeat_at` likewise `null`).
- `open_gaps`: integer count of non-terminal GapRecords
  (`open`+`acknowledged`+`deferred`, data-model.md), `null`
  exactly when the DB is corrupt/unreadable.
- `orphans_executed[]`: `{goal_id, status}` per orphan, in
  execution order, empty when none; `orphan_outcome` is the
  single such object or `null` (resume).
- `pause` object `status` is the goal status after the request
  (`queued|running|paused`); `pause_requested` is the flag value
  after the command. `stop` object `status` is `stopped` for a
  directly-stopped goal, else the status at request time.
- `policy show` `effective` values are `{value, source}` with
  `source` exactly `policy|preset|default`; `policy set`
  `old`/`new` are the JSON values of the key (bool/int/string/
  `null` for `api_endpoint`), never stringified.
- `reconciled_goal_ids[]`/`goals_after_point[]` (rollback):
  arrays of goal-id strings, empty when none.
- `audit` final lines: torn tail →
  `{"torn_tail": true, "truncated_bytes": <int>}`; corrupt
  non-tail → `{"integrity_failure": true, "line": <int>,
  "detail": "<string>"}` (`line` is the 1-based first corrupt
  line). Neither is an AuditEvent and neither carries
  `schema_version`/`seq`.
- `state_id` (bootstrap/status/rollback list): the recorded/
  recovered state-dir identity string, or `null` in `status`
  before any state exists (data-model.md identity recovery).
- `readiness_record` mirrors `state/readiness.json` verbatim or
  is `null` when absent/corrupt (corruption then named in
  `integrity_problems[]`); `safe_mode` mirrors
  `state/safe-mode.json`, with the corrupt-record form stated in
  the corrupt-state table.

## Exit codes (normative)

`0` success (for `run`/`resume`: goal verified) ·
`1` failure (goal failed **or blocked**, blocking step named; check
failed; recovery-point creation failed, nothing changed) ·
`2` usage/config error (unknown key/ID, invalid value, not bootstrapped,
interlock refusal, maintenance-lock wait timeout) ·
`3` safe-limited or safe-mode refusal ·
`4` approval-required pause (action queued awaiting operator grant,
including a less-asking `policy_revise` queued from `never-ask`) ·
`5` operator pause took effect (foreground `run`/`resume` only) ·
`6` goal stopped externally, or claim lost to another invocation
(foreground `run`/`resume` only).

A waiting `run`/`resume` invocation whose goal reaches an outcome through
another invocation (orphan pickup, `stop`, `pause`) exits with that
outcome's code (0/1/4/5/6 as above) and a message naming what happened.

## Pre-bootstrap behaviour (normative)

Before any successful bootstrap (no `current/config.json`; effective
readiness per data-model.md Readiness — a persisted safe-limited record
still counts as not-ready here, with `run`/`resume` refusing exit 3
instead of 2):

| Command | Behaviour |
|---|---|
| `bootstrap` | proceeds (creates state; adopts a pre-bootstrap `state/policy.json` into the first generation on success and removes it — data-model.md Policy) | 1 → `integrity_failure` (corrupt catalog complete-validation, DB, audit, or policy without `--force`+operator repair; corrupt readiness/config repaired by rewriting); `details.previous_retained` stated |
| `status` | exit 0, reports effective `readiness: unbootstrapped` (or `safe-limited` if that record exists), creates nothing | 0 degraded status object for every corruption (corrupt config/policy/DB/audit/readiness/safe-mode named in `integrity_problems[]`, fields nulled per corrupt-state table); never `integrity_failure` |
| `policy set KEY VALUE` / `mode MODE` (set) | creates state dir + `state/policy.json` with fixed defaults **and `audit.jsonl`** (first event `policy.revised`, `detail.pre_bootstrap: true`), applies the set, recovery point deferred to bootstrap's first scoped point (stated in output), exit 0 | 1 → `integrity_failure` (corrupt policy/audit, malformed catalog, candidate-check failure incl. preset no longer in catalog; nothing written, no point allocated) |
| `policy show` / `mode` (show) | exit 0 showing the policy if `state/policy.json` exists (created as above), else exit 2 `not bootstrapped` | 1 → `integrity_failure` (corrupt policy); corrupt config/DB does not block show |
| `run`, `resume`, `pause`, `stop`, `rollback` (incl. `--list`), `doctor` | exit 2, `not bootstrapped: run teli bootstrap first` (in safe-limited: `run`/`resume` exit 3, `audit`/`doctor`/`rollback` work; **a refused `run` persists no goal**; safe-mode record present without config: `run`/`resume` exit 3 `safe_mode`, `doctor` works — data-model.md combinations table) | 1 → `integrity_failure` (corrupt DB/policy/audit, no goal persisted); 3 → `safe_limited`/`safe_mode` (corrupt/missing readiness or config, reason in `details.reasons[]`, no goal persisted) |
| `audit` | exit 0 rendering the log whenever `audit.jsonl` exists — including pre-bootstrap, where the first `policy set` created it (data-model.md AuditEvent); exit 2 `not_bootstrapped` only when no audit log exists at all | 1 → valid prefix + final integrity line (corrupt non-tail/hash mismatch); torn tail is 0 + final torn-tail line |

## Commands

### `teli bootstrap [--offline] [--preset ID] [--allow-offload] [--allow-api] [--force] [--allow-stub]`
Probe host, select operating configuration from catalog, ensure the
selected backend's daemon (starting it if down-but-startable, audited,
ownership recorded — data-model.md DaemonRecord; a Teli-started daemon is
left running), acquire/verify model, run the shadow-evaluation probe set
(plan.md Bootstrap step 4 — bounded, versioned, deterministic-decoding
admission gate), write config+policy into a new generation, swap
`current`, then take the recovery-point snapshot (id by the monotonic
allocator scan outside the restored DB, scoped to this state
dir's `state_id` tag prefix — `S0` only when no in-scope point
trace exists, ids never reused, foreign/legacy tags ignored;
data-model.md RecoveryPoint).
- **Catalog adoption (cycle 6)**: bootstrap is the only
  catalog-adopting operation and requires **complete** catalog
  validation (exact capability set, non-empty ProbeSet with all
  three kinds — data-model.md) before selection; a merely
  structural/skeleton catalog is `integrity_failure` exit 1,
  never safe-limited, and no point is allocated. If a live
  generation exists and the repo catalog manifest differs from
  its copy (a missing copy or the legacy-unknown marker differs,
  `from_catalog_version: null` — the repo manifest is never
  installed beside a legacy generation's old config outside a
  bootstrap candidate; data-model.md generation carry-over), the
  order (data-model.md acceptance ordering)
  is selection/shadow/candidate-check → pre-change
  `catalog_change` point (acceptance `catalog_manifest`) of the
  still-live state → swap → post-selection `bootstrap` point →
  readiness write → safe-mode clear → `recovery.promoted` →
  `recovery.safe_mode_cleared` iff cleared → `gap.closed` sweep
  → `bootstrap.ready` (relative audit order; only the
  intervening events data-model.md AuditEvent enumerates);
  failures before the pre-change point allocate none, a
  pre-change point failure aborts before the swap, and a
  post-selection point failure rolls the swap back retaining
  the verified pre-change point (both exit 1
  `recovery_point_failed`, previous state intact). A swap,
  readiness-write, safe-mode-clear, or `recovery.promoted`/
  `recovery.safe_mode_cleared`/`bootstrap.ready` append
  failure compensates likewise (swap back, recorded
  readiness/safe-mode restored verbatim, candidate removed,
  both points retained, no further `gap.closed`/
  `bootstrap.ready`; events already appended stand), exit 1
  `hard_failure` with `details.previous_retained: true` and
  `bootstrap.failed` audited iff appendable, no automatic
  retry; a failed compensation enters safe mode,
  `previous_retained: false` (data-model.md). With no live
  generation or an unchanged manifest there is no pre-change
  point. The reported `recovery_point_id` (output, `--json`,
  `bootstrap.ready`, `recovery.promoted`) is always the
  post-selection point, never the pre-change point.
  Policy/routing never adopt a catalog and carry the
  generation's manifest.
- **Maintenance lock + interlock**: bootstrap holds the maintenance lock
  exclusively for the whole run and checks goals **inside** it (plan.md).
  While a goal is active (`planning`/`running`) it refuses — exit 2,
  message naming the active goal. While `queued`/`paused`/`blocked`
  goals exist it refuses exit 2 listing them, unless `--force` is given
  (listed, then proceeded; those goals' state is carried in the DB —
  bootstrap does not delete them).
- **Failure atomicity**: any bootstrap failure (including recovery-point
  snapshot failure) leaves the previous configuration/readiness fully
  intact on re-bootstrap, and leaves no config on first bootstrap.
  A swap, readiness-write, safe-mode-clear, or
  `recovery.promoted`/`recovery.safe_mode_cleared`/
  `policy.adopted`/`bootstrap.ready` append failure after the
  physical acts compensates on every bootstrap path
  (catalog-change, non-catalog re-bootstrap, first bootstrap):
  swap back (first bootstrap: `current` removed), recorded
  readiness/safe-mode restored verbatim (absence as absence;
  an adopted pre-bootstrap policy file likewise), candidate
  generation removed, verified points retained, no further
  `gap.closed`/`policy.adopted`/`bootstrap.ready` (events
  already appended stand; a `gap.closed` append failure alone
  leaves the swap standing), exit 1 `hard_failure` with
  `details.previous_retained: true` on re-bootstrap / `false`
  on first bootstrap, `bootstrap.failed` audited iff the audit
  is appendable, no automatic retry; a failed compensation —
  including a failed swap-back after a post-selection point
  failure — enters safe mode and reports
  `previous_retained: false` (data-model.md acceptance
  ordering).
  Readiness is persisted in `state/readiness.json` (data-model.md):
  success writes `ready`; automatic-selection exhaustion writes
  `safe-limited` **only if no previous ready configuration exists**
  (exit 3); exhaustion/failure with a previous ready configuration
  leaves readiness and config untouched, says the previous
  configuration was retained, and exits 1. The new generation is built
  by copy-forward in a temp directory and installed by swap
  (data-model.md generation carry-over); `recovery.promoted`
  (`flow: bootstrap`) is emitted on success.
- `--offline`: never touch network; use cached models only (the `api`
  backend is unavailable offline).
- `--preset`: operator override of selection (still validated). An
  explicit preset that fails validation is a **hard error: exit 2** with
  the rejection reasons, no fallback, no config written — the operator
  asked for that preset, silently substituting another would lie. The
  fallback chain applies only to automatic selection. An explicit preset
  whose model is not cached under `--offline` is such a validation
  failure: exit 2, reason named, no config written (a known digest is
  not a cached model). Automatic selection instead walks the chain past
  uncached presets when offline. An explicit preset that validates but
  whose **acquire or shadow evaluation fails** (after within-preset
  backend retry for infra failures) is likewise terminal for the
  invocation: **exit 1, no chain advance, no config/readiness change**.
- `--allow-offload` / `--allow-api`: one-run overrides permitting hybrid
  offload presets / the remote-API backend for this bootstrap. Flags never
  persist: the persisted defaults are `Policy.allow_offload` /
  `Policy.allow_api` (set via `teli policy set`, below); a flag overrides
  policy for this invocation only, and the config snapshot records the
  effective values **and their source** (`flag`/`policy`/`preset`/
  `default`) so snapshot/policy divergence from a flag is explained, not
  an audit anomaly. Offload still refused unless the validator
  RAM-headroom check passes (research.md R-04). API selection additionally
  requires `Policy.api_endpoint` configured and the credential env var
  (`Policy.api_credential_env`) present — otherwise the `api` backend is
  unavailable with that reason (data-model.md). Sequencing note: the API
  adapter lands in T049; before that, `--allow-api` validates and may
  select an API preset, but shadow evaluation against it fails as a
  backend infra failure (audited) — it never silently substitutes a
  local preset for an explicitly requested API preset.
- `--allow-stub`: test-only; permits a preset declaring the `stub`
  backend (validator otherwise rejects it). Audited; never used in
  production catalogs.
- Backend is selected by the deterministic ordered-preference algorithm
  (R-03), none primary, and reported in the output with the rejection
  reasons for every eliminated preset/backend candidate.
- Output: host profile summary, selected preset/model/backend, rejected
  presets and backend candidates with reasons, shadow-evaluation result,
  readiness state (`ready` | `safe-limited`), recovery point id, daemon
  ownership if a daemon was started.
- `--json` fields: `{schema_version, state_id, readiness, preset_id, model_id,
  backend_id, recovery_point_id, selection_trail[], shadow_evaluation:
  {probe_set_version, probes[{id, passed}]}, daemon}` (`daemon` is the
  contracted daemon object or `null`; `preset_id`/`model_id`/
  `backend_id`/`recovery_point_id` are `null` in safe-limited).
- Exit 0 if ready; 3 if the resulting state is safe-limited (no
  previous ready configuration; still a successful bootstrap);
  2 if an explicit `--preset` is invalid or an interlock refuses;
  1 on hard failure or explicit-preset acquire/shadow failure or
  re-bootstrap exhaustion (previous readiness/config intact, retained
  message shown).

### `teli run "<goal>" [--cwd DIR] [--accept "<command>"] [--mode MODE] [--allow-api] [--allow-offload]`
Submit a goal and execute it in the foreground. Streams work-unit
progress; approval prompts appear inline in ask modes. Ends with
verified-completion evidence summary or failure report naming the
blocking step.
- **Refusals persist no goal (normative)**: readiness and eligibility
  are checked **before** the Goal row is created — `unbootstrapped`
  (exit 2), `safe-limited`/`safe-mode` (exit 3), `--allow-api`/
  `--allow-offload` against a preset that does not declare them
  eligible (exit 2), invalid `--mode`/`--cwd` (exit 2) all refuse with
  **no goal persisted**, nothing queued, nothing to resume. A goal is
  persisted only once it is accepted (then it may queue). Eligibility
  checks and Goal insertion are atomic under one shared maintenance
  hold (plan.md writer matrix), so no concurrent swap can change the
  configuration between check and insertion; a missing/corrupt
  readiness record beside a config refuses exit 3 `safe_limited`
  with the reason named, no goal persisted. If readiness
  drops to safe-mode/safe-limited while a goal sits queued, the claim
  check refuses to claim it (invocation exits 3; the goal remains
  `queued` — it was accepted when submitted).
- **Queueing and orphan pickup**: one goal is active at a time
  (single-active claim with fencing, plan.md). If another goal is
  active, this goal is persisted `queued` — with its effective
  `allow_api`/`allow_offload`/`mode_override` persisted on the Goal at
  submission — and the invocation **blocks in the foreground**, polling,
  until its turn. Claim order is FIFO by (`queued_at`, `seq`), enforced
  inside the claim transaction. **Orphan pickup**: queued goals whose
  invocation died are executed by the next `run` invocation **first, in
  that same invocation** (FIFO, prompts shown), before its own goal;
  the invocation's exit code is its **own goal's outcome**, with each
  orphan outcome reported. If an orphan pauses for approval or operator
  pause, the invocation exits 4/5 respectively and its own goal remains
  `queued`. Only `queued` goals are orphan-picked-up — `paused`/`blocked`
  goals require explicit `teli resume`. A stale claim
  (owner dead; or heartbeat > 120 s with owner pid not verifiably
  alive; or heartbeat > 900 s regardless — plan.md) is reclaimed to
  `blocked`/`interrupted` on claim attempt, except that heartbeat
  age behind a verified exclusive holder (covering or
  unknown-null, `goal_id_unknown: true`), its release grace, or
  a dead covering/unknown-null holder's synthesized release
  grace is
  exempt/deferred (plan.md lock protocol). While a maintenance
  operation holds the lock, claim attempts wait up to 30 minutes, then
  exit 2 (goal remains queued). Claim loss mid-action kills the
  in-flight shell process group immediately (plan.md claim fencing).
- `--accept`: operator-authored deterministic acceptance command run in
  `--cwd` (default: goal cwd); exit 0 = criterion met. It is an operator
  command: classification is bypassed (stated, audited), timeout is
  `budgets.shell_timeout_seconds`, and it does not consume goal steps.
  Without it, acceptance is the work units' own checks (model-proposed
  checks are classified and constrained — contracts/task-result.md).
- `--mode`: per-goal autonomy mode override (`Goal.mode_override`,
  audited; beats policy mode for this goal; does not change the policy
  default).
- `--allow-api` / `--allow-offload`: one-run overrides as on `bootstrap`;
  never persist. Each permits that backend class **only if the
  bootstrapped preset declares it eligible** (API backend eligible /
  `offload: hybrid`); otherwise exit 2 with an explanation naming the
  preset — no silent preset switch (re-bootstrap explicitly instead).
- `--json` fields: `{schema_version, goal_id, status, outcome_summary,
  evidence_refs[], blocking_step, orphans_executed[{goal_id, status}]}`.
- Exit 0 verified · 1 failed or blocked · 2 usage/not-bootstrapped/
  maintenance timeout · 3 safe-limited or safe-mode refusal ·
  4 approval-required pause · 5 operator pause · 6 stopped externally
  or claim lost.

### `teli status [--goal ID]`
System state: **effective readiness** (`unbootstrapped` | `ready` |
`safe-limited` | `safe-mode`, precedence safe-mode > persisted
readiness record > unbootstrapped — data-model.md Readiness) **plus
the layers distinguished**: the persisted readiness record and the
safe-mode overlay are reported separately, so "ready but in safe mode"
and "safe-limited, no safe mode" are never conflated. Also: active
configuration, model residency, daemon reachability + ownership (the
contracted daemon object — a down-but-startable daemon is reported as
such, an external daemon as `started_by: external`, never started by
`status`), active/queued/paused/blocked goals, autonomy mode, last
recovery point, open gap count, last doctor check. With no active
goal, claim heartbeat is reported not-applicable. `autonomy_mode`
is `null` when no policy file exists yet or it is corrupt (never a
guessed default). With `--goal`, that
goal's work units, evidence references, and consumed counters.
Read-only (never truncates a torn audit tail, never removes a stale
pidfile); never requires or starts a model/daemon.
- `--json` fields: `{schema_version, state_id, readiness,
  readiness_record: {state_id, state, reasons[], at, preset_id} | null,
  safe_mode: {entered_at, reason, entered_by} | null, preset_id,
  model_id, backend_id, autonomy_mode, daemon,
  resident_model: {model_id, digest, backend_id, context_tokens,
  endpoint} | null,
  heartbeat: {state: active|not_applicable|stale,
  active_goal_id, claim_heartbeat_at, age_seconds},
  integrity_problems[{check, detail, remedy}], warnings[],
  goals[{id, status,
  pause_reason, blocked_reason}], active_goal_id,
  last_recovery_point_id, open_gaps, last_doctor: {checked_at, healthy,
  problems[], advisories[]} | null}` (with `--goal`, plus
  `goal: {id, status, work_units[], evidence_refs[],
  consumed: {steps, wall_seconds, tokens, api_calls, download_bytes}}`).
  `resident_model` (cycle 5) is the model-lock registry's resident
  record, reported only when its owner verifies alive, else
  `null` (incl. corrupt config/DB); `resident_model.endpoint` is
  the llama.cpp/vLLM child URL or `null`. `heartbeat.state` is
  `not_applicable` with no active goal (`claim_heartbeat_at` and
  `age_seconds` then `null`), `active` when the active goal's
  heartbeat is within 120 s, `stale` beyond it (the holder-grace
  exemption is doctor/reclaim business; status reports the age
  honestly). `integrity_problems[]` is empty on a sound state and
  names corrupt config/policy/DB/audit/readiness on a degraded
  one (corrupt-state table); `open_gaps` counts non-terminal
  GapRecords and is `null` exactly when the DB is
  corrupt/unreadable; `warnings[]` carries advisory facts status
  can see read-only (stale daemon record beside a reachable
  replacement, torn audit tail, catalog changed since promotion,
  and a missing (beside an existing audit log)/corrupt/stale
  audit index as one `audit_index: <text>` entry — advisory
  only, never in `integrity_problems[]`, exit still 0, values
  derived by scanning `audit.jsonl`/the DB, and the index is
  never rebuilt, created, or written by `status`)
  without clearing or truncating anything.
- Exit 0 (including unbootstrapped, safe-limited, safe-mode, and no
  active goal) · 2 unknown `--goal` ID or unreadable state dir.

### `teli audit [--goal ID] [--since TS] [--limit N]`
Render audit history (human table or `--json` JSONL, one AuditEvent per
line, fields per data-model.md). Read-only — in particular it **never
truncates a torn tail**: a torn last line is reported as a warning
(stderr; with `--json`, a final `{"torn_tail": true, ...}` line) and the
valid prefix is rendered; the next write-capable command (closed
enumeration, data-model.md — `doctor` included) truncates it
after verifying the prefix (a corrupt prefix is never truncated,
data-model.md). A missing (beside an existing audit log)/
corrupt/stale audit index (`state/audit-index.db`, a cache,
never a source) changes nothing `audit` renders: it scans
`audit.jsonl` directly, never rebuilds/creates/writes the
index, warns on stderr naming `audit_index` in human mode,
adds **no extra final line** in `--json` mode, and its exit
code is decided by the audit chain alone (plan.md writer
matrix). Works in safe-limited and safe mode.
Exit 0 · 2 not bootstrapped / unknown `--goal`.

### `teli pause [--goal ID]`
Operator pause (FR-019): sets `Goal.pause_requested` in SQLite — a DB
flag write under a **shared maintenance lock**, `current` re-resolved
for the write, 30 s wait bound then exit 2 with the flag not set
(plan.md lock protocol; `stop` identical) — the
control loop pauses at the next step boundary (current action finishes,
no new action starts; **stop wins** if both flags are set), persists
state, marks the goal `paused` with `pause_reason = operator`, clears
`pause_requested`, audit-logs `goal.paused`, and the foreground
`run`/`resume` invocation exits **5**. Without `--goal`, pauses the
active goal. By goal state: `queued` → `pause_requested` recorded,
honoured at claim (starts paused before its first step), exit 0;
`paused` → no-op, exit 0; `blocked` → exit 2 (resolve via
`teli resume`); terminal → exit 2.
- `--json` fields: `{schema_version, goal_id, status, pause_requested}`.
- Exit 0 pause requested/recorded/no-op · 2 no such/active goal, state
  does not accept pause, maintenance-lock wait timeout (flag not set,
  no SIGTERM sent, retry — pause during a brief exclusive section is
  not guaranteed on the first attempt, plan.md), or not bootstrapped.
  A successful newly-set flag audits `goal.pause_requested`.
  Continue with `teli resume`.

### `teli stop [--goal ID]`
Stop active work safely: current action finishes or is killed per
budget rules, goal marked `stopped` (terminal, flags cleared),
interruption audit-logged (FR-019); the foreground invocation exits 6.
Without `--goal`, stops the active goal; stopping a
`queued`/`paused`/`blocked` goal marks it `stopped` directly.
Cross-process: `stop`/`pause` run as their own invocations; they set
`Goal.stop_requested`/`Goal.pause_requested` in SQLite (shared
maintenance lock, re-resolve-per-write, 30 s bound — above), audit
`goal.stop_requested`/`goal.pause_requested` on a successful
newly-set flag, and **only after that flag write succeeds**, if the
pidfile (below) names a verified live control process for that goal,
send it SIGTERM as a latency optimisation only — a timed-out flag
write (exit 2, flag not set, retry) sends no SIGTERM — the DB flag is the mechanism, the loop
polls it between actions and before each model turn, and SIGTERM is
handled by finishing/killing the current action's process group per
budget rules, never by dying mid-write.
- `--json` fields: `{schema_version, goal_id, status}`.
- Exit 0 stop requested/recorded (including queued/paused/blocked marked
  `stopped` directly) · 2 no such goal, no active goal (without
  `--goal`), goal already terminal, maintenance-lock wait timeout
  (flag not set), or not bootstrapped.

### `teli resume [GOAL_ID]`
Continue a `queued`/`paused`/`blocked` goal (FR-019). With no ID, lists
queued/paused/blocked goals with their reason and exits 0. With an ID,
that goal is resumed **ahead of the FIFO queue** — an explicitly
requested resume is operator intent and takes priority over queued
goals (still under the single-active claim; it blocks while another
goal is active) — subject to the starvation bound: after 3 consecutive
explicit-resume jumps over the same oldest queued orphan, the next
claim takes that orphan first (executed in this invocation, outcome
reported; if it pauses for approval/operator, this invocation exits
4/5 and the resumed goal stays queued/paused). A `blocked` goal with
`blocked_reason = interrupted` (stale-claim reclaim) re-presents like
any blocked goal: retry/replan/abandon is also the operator
force-release path. Resume reconstructs goal/work-unit/action state
from SQLite + audit (works after the original `run` process has
exited), clears `pause_requested` on claim, and continues in the
foreground under the single-active claim; a second concurrent `resume`
of the same goal, or `resume` while another goal is active, blocks
until its turn like `run` (it never runs two loops on one goal). If the
goal reaches an outcome through another invocation while waiting, this
invocation exits with that outcome's code.
- Queued approval (including a queued less-asking `policy_revise`): the
  action is **re-classified** against current workspace/policy/mode and
  shown with its classification. If classification or context changed
  since queueing, the change is shown and grant must be given afresh;
  grant then executes that exact action and the loop continues. Deny
  marks the action denied and the loop replans; each deny/replan
  consumes goal step budget.
- `blocked` goal (no queued approval): re-presents the failure/blocking
  step and offers retry (same work unit), replan (new decomposition),
  or abandon (goal `failed` with the blocking step named);
  non-interactive resume of a blocked goal exits 1 without guessing
  (message: resume interactively to choose).
- Operator-paused goal: simply continues the loop.
In a non-interactive shell with a queued approval still pending, exits
4 again without guessing. A `resume` refused by readiness
(safe-limited/safe-mode exit 3, unbootstrapped exit 2) changes no goal
state.
- `--json` fields: as `run` (plus `resumed_from_status` and
  **`orphan_outcome: {goal_id, status} | null`** — the starvation-bound
  orphan executed in this invocation, `null` when none was); with no
  ID, `{schema_version, goals[{id, status, reason}]}`.
- Exit 0 verified (or list shown) · 1 failed/blocked (incl.
  non-interactive blocked choice) · 2 unknown goal, goal not in a
  resumable state, or not bootstrapped · 3 safe-limited/safe-mode ·
  4 still awaiting approval · 5 operator pause · 6 stopped externally
  or claim lost. Resume is audit-logged (`goal.resumed`,
  actor=operator).

### `teli mode [ask-always|ask-destructive|never-ask]`
Show or set the default autonomy mode (FR-023; sugar for
`teli policy set autonomy_mode …`, including the pre-bootstrap
deferred-recovery-point exception). Setting is audit-logged
(`policy.revised`, `detail.key = autonomy_mode`, actor=operator),
creates a recovery point first under the exclusive maintenance lock
(120 s wait bound, then exit 2 nothing changed), installs the new
policy as a **new copy-forward generation** (never an in-place edit —
data-model.md), emits `recovery.promoted` (`flow: policy`), and
applies per the mid-goal timing table (data-model.md Policy; a goal's
`mode_override` beats it). A mode change is never a separate
`mode.changed` event.
- `--json` fields: `{schema_version, autonomy_mode}`.
- Exit 0 shown/set · 2 invalid mode value, or show before any policy
  exists · 1 recovery-point failure (nothing changed).

### `teli policy [show | set KEY VALUE [--justification TEXT]]`
Show the effective policy, or set one persisted policy key (FR-021/023).
Settable keys are exactly the closed enumeration in data-model.md Policy
(`autonomy_mode`, `allow_api`, `allow_offload`, `api_endpoint`,
`api_credential_env`, the nine `budgets.*` keys, both
`license_policy.*` bools, `gap_failure_threshold`,
`routing_fallback_threshold`), each validated to its type/bounds plus
cross-field rules (data-model.md); unknown keys or invalid values exit
2 with the reason, nothing written. `show` prints effective values with
their sources (`policy`/`preset` cap/`default`).
Setting holds the exclusive maintenance lock (120 s wait bound, then
exit 2 nothing changed) and follows the exact promotion ordering
in data-model.md: candidate generation built in a temp directory
(copy-forward incl. `catalog-manifest.json` copy, candidate policy
installed there) → candidate validation + side-effect-free
`check_candidate_generation` (never plain doctor) → recovery
point of the pre-change state recording that acceptance →
`current` swap → audit `policy.revised` (actor=operator, old →
new; then `budget.override` on a raise) → `recovery.promoted`
(`flow: policy`). A candidate-check failure aborts before any
point is allocated, exit 1 `integrity_failure`, nothing changed. **Budget-override grant**:
raising any `budgets.*` value requires `--justification TEXT`
(exit 2 `invalid_policy` without it) and emits `budget.override`
after `policy.revised` (data-model.md Policy grant path); if
recovery-point creation fails the set is refused, audited
`policy.revision_refused` (`actor_kind: operator`) +
`recovery.point_failed`, exit 1, nothing changed; the new policy
is then installed as a **new copy-forward generation** by swap —
acceptance checks run against the candidate generation before the
swap, the live generation is never edited in place, and
`recovery.promoted` (`flow: policy`) is emitted; **if recovery-point
creation fails, the set aborts before changing anything, exit 1,
audited**. During an active goal, `policy set`/`mode` are accepted and
audited but apply per the mid-goal timing table (data-model.md
Policy); the refresher/flag writers re-resolve `current` per write, so
the swap does not strand them. Before first bootstrap, `policy set`
creates the state directory, `state/policy.json` with fixed
defaults, and `audit.jsonl`, then applies the set
(`policy.revised` with `detail.pre_bootstrap: true`); the recovery
point is deferred to bootstrap's first scoped point (stated in
output) since no prior state exists, and the
file is adopted into the first generation at bootstrap
(`policy.adopted` audited). This is the
only persisted-policy surface; `--allow-api`/`--allow-offload`/
`--mode` flags are one-run overrides and never write policy. The API
key itself is never a policy value — only the env-var name
(`api_credential_env`).
- `--json` fields: show — `{schema_version, policy{...} (nested as
  stored), effective{<dotted key>: {value, source}}}` where
  `effective` keys are exactly the settable dotted keys
  (`autonomy_mode`, `budgets.max_steps_per_goal`,
  `license_policy.require_known_license`, … — every settable key
  present, dotted form, never nested); set — `{schema_version, key
  (dotted), old, new, recovery_point_id | null}` (`null` only for the
  pre-bootstrap deferred point).
- Exit 0 shown/set · 2 unknown key/invalid value/show before any policy
  exists/maintenance-lock wait timeout · 1 recovery-point failure
  (nothing changed).

### `teli rollback [--to POINT] [--list] [--force]`
List recovery points, or roll back code/config/state pointer to one
(default: last verified). Works in safe-limited and safe mode; never
requires the control model. Rollback acts on **Teli's own repo checkout
and state directory only** — never on a goal workspace. It holds the
maintenance lock and checks goals inside it: while a goal is active it
refuses exit 2 naming the goal (`--list` exempt); while
`queued`/`paused`/`blocked` goals exist it refuses exit 2 listing them
unless `--force` (listed, then proceeded — reconciliation per
data-model.md: restored-DB active goals become `blocked`/`interrupted`,
goals created after the point are listed from audit, not recreated;
audit itself is never rolled back, artifacts are retained). If Teli's
checkout has a dirty working tree, rollback refuses (exit 2, listing
the dirty paths) rather than discarding operator work; commit/stash
first, then retry. Rollback follows the ordered sequence with
compensating actions in data-model.md RecoveryPoint: the supported
schema version is read from the tag **before any checkout**
(`git show teli-rp-<state_id>-<id>:src/teli/__init__.py`, parse `SCHEMA_VERSION`)
and a newer snapshot schema refuses exit 2 with nothing touched; then
candidate generation built from the snapshot, detached-HEAD checkout
of `teli-rp-<state_id>-<id>`, `current` swap, DB reconciliation, readiness
rewritten `ready`, safe mode cleared, `recovery.rollback` +
`recovery.promoted` (`flow: rollback`) audited — with the specified
compensation (restore HEAD / swap back / restore readiness files) if
a later step fails. `corrupt`, `unverified`, and `retired`
points are listed (state named) but refused (exit 2
`invalid_state`, `details.state` naming which); the default
target is the newest `verified` point, skipping retired points.
- `--json` fields: list — `{schema_version, state_id,
  points[{id, created_at,
  reason, git_tag, verified, state}]}` (`state` is exactly
  `verified|corrupt|unverified|retired`, data-model.md point
  states; `verified` is true exactly when `state` is `verified`;
  a `retired` point also carries `retired_justification`; the list
  is the union of DB rows,
  snapshot dirs, in-scope git tags, and audit point events, so points created
  after a rollback target remain listed; foreign/legacy tags are
  never listed; `points: []` when none in scope);
  rollback — `{schema_version, to_point_id, reconciled_goal_ids[],
  goals_after_point[]}`.
- Exit 0 listed/rolled back · 2 dirty tree, unverified/unknown point,
  no point in state `verified` (`error.code = no_recovery_point`;
  `--list` still exits 0 with `points: []`), active/queued-goal
  interlock, schema downgrade, or not bootstrapped · 1 rollback
  failure (state left at the pre-rollback point, audited
  `recovery.rollback_failed`; safe mode entered if integrity is in
  doubt).

### `teli doctor [--safe | --clear-safe | --stop-daemon | --retire-point S<n> --justification TEXT]`
Deterministic health checks, each classified **integrity** or
**advisory** (canonical check enumeration: data-model.md
DoctorRecord, incorporated by reference; summary here): catalog
hashes (manifest excludes itself, complete validation), audit
chain integrity,
re-hash of every recorded-verified snapshot (a `corrupt` point is
integrity; a never-verified or `retired` point is advisory),
config/policy/readiness validity, DB integrity, `current` resolution
(integrity); daemon reachability (a down-but-startable daemon is
**advisory** — doctor never starts a daemon, and it never makes doctor
unhealthy), model residency, stale claim, unverified points,
catalog-changed-since-promotion, missing (beside an existing
audit log)/stale/corrupt audit index, corrupt resume-jump
counter, stale pre-bootstrap policy, disk headroom (advisory). **Healthy means exactly zero integrity problems**;
advisories are reported but exit stays 0. Doctor is a **write-capable
command** (verify-then-truncate-then-report): under the audit
flock it first verifies the complete-line prefix, and only if
the sole defect is a torn final fragment truncates it
(appending `audit.tail_truncated`, reported as an advisory),
then runs checks,
records `state/doctor-last.json`, and audits `doctor.checked`. Works
in safe-limited and safe mode; this is the recovery core's front door.
Safe mode is entered only on an integrity failure (or `--safe`), never
on an advisory and never on a stale claim alone (reclaim first, then
integrity decides). **Lock protocol (cycle 4)**: plain `doctor`
holds maintenance **shared** for its checks (120 s wait; timeout
exit 2 `maintenance_timeout`, nothing written), releasing and
re-acquiring **exclusive** (recheck first) only to enter safe mode
on an integrity failure; `--safe`, `--clear-safe`,
`--stop-daemon`, and `--retire-point` each hold maintenance
**exclusive** for their whole run (120 s wait; timeout exit 2,
safe mode/daemon/point untouched).
Ordering maintenance → daemon → audit throughout (data-model.md
DoctorRecord). In safe-limited with no config, doctor checks catalog/
audit/readiness/snapshots only; absent config/DB is expected, not
integrity, and the daemon object is `null`.
- Plain `doctor` checks are snapshot-consistent (one resolved
  generation under the shared hold); on integrity problems it
  rechecks under exclusive before entering safe mode, and
  `doctor-last.json` is written before the single `doctor.checked`
  append, both describing the final run (data-model.md
  DoctorRecord ordering).
- `--safe`: operator-entered safe mode (audited
  `recovery.safe_mode_entered`, `entered_by: operator`); already in
  safe mode keeps the original record, no duplicate event, exit 0;
  works in safe-limited, exit 2 only when truly unbootstrapped.
- `--clear-safe`: exit safe mode, only if no integrity problems remain
  (advisories allowed; audited `recovery.safe_mode_cleared`); if
  integrity checks fail, exit 1, safe mode remains. With **no**
  safe mode present it still checks/writes/audits: exit 0 healthy,
  exit 1 with safe mode entered on an integrity problem.
- `--stop-daemon`: stop the recorded **Teli-started** daemon for the
  current configuration's backend@endpoint only (pid + start-time
  verified, audited `backend.daemon_stopped`). Eligibility is
  checked first inside the exclusive hold: a reachable daemon with
  no record in this state dir is **external** (operator- or
  other-state-dir-started) and is never stopped — exit 2 naming it,
  no `doctor-last.json`/`doctor.checked` written; likewise exit 2
  while a goal is active (`planning`/`running`) in this
  state dir, and in safe-limited/no-config (`daemon_not_recorded`).
  On success it runs the full checks, stops the daemon, writes
  `doctor-last.json`, audits `doctor.checked` then
  `backend.daemon_stopped`; `healthy` is honest — exit 0 only when
  stopped and healthy, exit 1 (daemon stopped, safe mode entered)
  on integrity problems. It always warns that other state dirs'
  use of the daemon cannot be seen from here.
- `--retire-point S<n> --justification TEXT`: operator
  acknowledgement retiring a `corrupt` point (data-model.md
  retirement): exclusive hold, justification required non-empty
  (exit 2 `usage` without it, nothing written), only a currently
  `corrupt` point may be retired (unknown/`verified`/
  `unverified`/`retired` exit 2 `invalid_state`,
  `details.state` named), corrupt audit refuses exit 1
  `integrity_failure` before acting. On success:
  `recovery.point_retired` audited, snapshot/tag retained,
  doctor re-checks and exits 0/1 by the remaining integrity
  problems (doctor object); safe mode is neither entered nor
  cleared by retirement itself — a following `--clear-safe` can
  succeed once no integrity problem remains. The doctor object
  additionally carries `retired_point_id` for this form.
- Stale daemon record beside a reachable replacement (recorded
  pid dead/mismatched, endpoint answering): the daemon object
  reports `started_by: external`, `pid: null`, `reachable: true`;
  `--stop-daemon` refuses exit 2 `daemon_external` (never
  `daemon_not_recorded` — a daemon *is* there, it is just not
  Teli's) and clears the stale key during eligibility; a stale
  record with an unreachable endpoint refuses
  `daemon_not_recorded`, key likewise cleared (data-model.md
  DaemonRecord).
- Corrupt audit log: plain/`--safe`/`--clear-safe` still run;
  plain/`--safe` still enter/write safe mode by file, but
  `--clear-safe` cannot clear safe mode while the audit is
  corrupt (it remains, exit 1); no form writes
  `doctor-last.json` or appends an audit event (`warnings[]`
  names the skipped writes); `--stop-daemon`/`--retire-point`
  refuse exit 1 `integrity_failure` before acting
  (data-model.md DoctorRecord). This includes a corrupt prefix
  with a torn fragment trailing it: verification precedes
  truncation, so the fragment is left in place and nothing is
  truncated or appended; only an only-torn tail is truncated.
  **Corruption appearing mid-run** (after the initial checks;
  the verification gate is re-applied immediately before each
  form's act and before the final `doctor-last.json`/append —
  data-model.md DoctorRecord, normative per form): `--safe`
  still writes safe mode, exit 0 doctor object `healthy: false`;
  `--clear-safe` does not clear (or restores/enters safe mode if
  detected after the clear), exit 1 doctor object;
  `--stop-daemon` refuses exit 1 `integrity_failure` error
  object before SIGTERM, or — detected after the stop — the
  stop stands, safe mode is entered, exit 1 doctor object;
  `--retire-point` refuses exit 1 `integrity_failure` before
  `recovery.point_retired`, or — detected after it — the
  retirement stands, exit 1 doctor object with
  `retired_point_id`, safe mode untouched. In every mid-run
  case no `doctor-last.json` is written and no event is appended
  after detection; `problems[]` carries the `audit_chain`
  integrity entry and `warnings[]` names the skipped writes.
- `--json` fields: `{schema_version, healthy, readiness,
  problems[{check, severity, detail, remedy}],
  advisories[{check, severity, detail, remedy}], daemon, warnings[]}`
  (`problems` = integrity entries only, `advisories` = advisory
  entries only, `daemon` = the contracted daemon object or `null`).
- Exit 0 healthy (advisories permitted) / safe-mode change applied /
  daemon stopped and healthy / point retired with no other
  integrity problem · 1 integrity problems found (each named with remedy;
  doctor object, not the error object; incl. `--stop-daemon` with
  the daemon stopped but integrity problems present, and
  `--retire-point` with other problems remaining) or
  `integrity_failure` error object (`--stop-daemon`/`--retire-point`
  on a corrupt audit, before acting) · 2 not bootstrapped,
  maintenance-lock timeout, `--stop-daemon` with no recorded
  Teli-started daemon for the current backend@endpoint
  (`daemon_not_recorded`), external daemon (`daemon_external`,
  incl. a reachable replacement beside a stale record), a
  goal active in this state dir (`goal_active`), or
  `--retire-point` without justification / on a non-corrupt point.

## Guarantees

- `status`, `audit`, `doctor`, `rollback` never require a loaded model
  and never start a daemon. `status`/`audit` are read-only; `doctor`
  is write-capable (torn-tail truncation, `doctor-last.json`,
  `doctor.checked`) per the closed write-capable enumeration.
- No command silently changes policy, mode, or configuration: every
  change is an audit event with actor and justification.
- State directory resolves once (`--state-dir` > `$XDG_STATE_HOME/teli` >
  `~/.local/state/teli`); the pidfile is `<state-dir>/run.pid` containing
  `{schema_version, pid, process_start_time, goal_id}`, owned by the
  claiming control process (written on claim, `goal_id` rewritten on
  orphan pickup, removed on exit/pause/block/terminal only if pid +
  start time still match itself; a waiting invocation writes none). A
  pidfile is trusted only if the pid is alive **and** its start time
  matches (pid-reuse check); stale pidfiles are ignored by read-only
  commands and removed by the next write-capable command. Audit
  appends from concurrent invocations are serialised by the flock
  protocol in plan.md — no invocation writes `audit.jsonl` outside it.
  Maintenance lock (plan.md protocol): bootstrap/rollback hold it
  exclusively for their whole run; policy changes, AI `policy_revise`,
  and routing fallback hold it exclusively for brief sections (120 s
  wait bound); claim transactions and **every DB flag/state writer**
  (pause/stop flags, heartbeat refresher, goal-state writes) hold it
  shared per write transaction, re-resolving `current` per write; no
  shared-to-exclusive upgrade ever.
- Config/policy/daemon/readiness writes are atomic (tmp + fsync +
  rename + fsync dir); `current` generation swaps are atomic the same
  way; new generations are copy-forward (or snapshot copies for
  rollback), built in a temp directory, never edited into the live
  generation.
