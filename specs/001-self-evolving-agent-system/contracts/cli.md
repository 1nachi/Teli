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
`<state-dir>/current/` (data-model.md RecoveryPoint layout).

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

Before any successful bootstrap (no `current/config.json`):

| Command | Behaviour |
|---|---|
| `bootstrap` | proceeds (creates state) |
| `status` | exit 0, reports `readiness: unbootstrapped` (creates nothing) |
| `policy set KEY VALUE` / `mode MODE` (set) | creates state dir + policy with fixed defaults, applies the set, recovery point deferred to bootstrap's S0 (stated in output), exit 0 |
| `policy show` / `mode` (show) | exit 0 showing the policy if a policy file exists (created as above), else exit 2 `not bootstrapped` |
| `run`, `resume`, `pause`, `stop`, `audit`, `rollback` (incl. `--list`), `doctor` | exit 2, `not bootstrapped: run teli bootstrap first` |

## Commands

### `teli bootstrap [--offline] [--preset ID] [--allow-offload] [--allow-api] [--force] [--allow-stub]`
Probe host, select operating configuration from catalog, ensure the
selected backend's daemon (starting it if down-but-startable, audited,
ownership recorded — data-model.md DaemonRecord; a Teli-started daemon is
left running), acquire/verify model, run the shadow-evaluation probe set
(plan.md Bootstrap step 4 — bounded, versioned, deterministic-decoding
admission gate), write config+policy into a new generation, swap
`current`, then take the recovery-point snapshot (`S0` first bootstrap
only; re-bootstrap takes the next `S<n>`).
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
  uncached presets when offline.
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
- `--json` fields: `{schema_version, readiness, preset_id, model_id,
  backend_id, recovery_point_id, selection_trail[], shadow_evaluation:
  {probe_set_version, probes[{id, passed}]}, daemon: {backend_id,
  reachable, started_by, pid} | null}`.
- Exit 0 if ready; 3 if safe-limited (still a successful bootstrap);
  2 if an explicit `--preset` is invalid or an interlock refuses;
  1 on hard failure (previous readiness intact).

### `teli run "<goal>" [--cwd DIR] [--accept "<command>"] [--mode MODE] [--allow-api] [--allow-offload]`
Submit a goal and execute it in the foreground. Streams work-unit
progress; approval prompts appear inline in ask modes. Ends with
verified-completion evidence summary or failure report naming the
blocking step.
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
  goals require explicit `teli resume`. A stale claim (owner dead or
  heartbeat > 120 s) is reclaimed to `blocked`/`interrupted` on claim
  attempt. While a maintenance operation holds the lock, claim attempts
  wait up to 30 minutes, then exit 2 (goal remains queued).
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
System state: readiness (`unbootstrapped` | `ready` | `safe-limited` |
`safe-mode`), active configuration, model residency, daemon
reachability + ownership (`started_by`, pid — a down-but-startable
daemon is reported as such, never started by `status`), active/queued/
paused/blocked goals, autonomy mode, last recovery point, open gap
count, last doctor check. With no active goal, claim heartbeat is
reported not-applicable. With `--goal`, that goal's work units and
evidence references. Read-only; never requires or starts a model/daemon.
- `--json` fields: `{schema_version, readiness, preset_id, model_id,
  backend_id, autonomy_mode, daemon, goals[{id, status, pause_reason,
  blocked_reason}], active_goal_id, last_recovery_point_id,
  open_gaps, last_doctor: {checked_at, problems[]} | null}` (with
  `--goal`, plus `goal: {id, status, work_units[], evidence_refs[]}`).
- Exit 0 (including unbootstrapped, safe-limited, safe-mode, and no
  active goal) · 2 unknown `--goal` ID or unreadable state dir.

### `teli audit [--goal ID] [--since TS] [--limit N]`
Render audit history (human table or `--json` JSONL, one AuditEvent per
line, fields per data-model.md). Read-only — in particular it **never
truncates a torn tail**: a torn last line is reported as a warning
(stderr; with `--json`, a final `{"torn_tail": true, ...}` line) and the
valid prefix is rendered; the next write-capable command truncates it
(data-model.md). Works in safe-limited and safe mode.
Exit 0 · 2 not bootstrapped / unknown `--goal`.

### `teli pause [--goal ID]`
Operator pause (FR-019): sets `Goal.pause_requested` in SQLite; the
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
  does not accept pause, or not bootstrapped. Continue with
  `teli resume`.

### `teli stop [--goal ID]`
Stop active work safely: current action finishes or is killed per
budget rules, goal marked `stopped` (terminal, flags cleared),
interruption audit-logged (FR-019); the foreground invocation exits 6.
Without `--goal`, stops the active goal; stopping a
`queued`/`paused`/`blocked` goal marks it `stopped` directly.
Cross-process: `stop`/`pause` run as their own invocations; they set
`Goal.stop_requested`/`Goal.pause_requested` in SQLite and, if the
pidfile (below) names a verified live control process, send it SIGTERM
as a latency optimisation only — the DB flag is the mechanism, the loop
polls it between actions and before each model turn, and SIGTERM is
handled by finishing/killing the current action per budget rules, never
by dying mid-write.
- `--json` fields: `{schema_version, goal_id, status}`.
- Exit 0 stop requested/recorded (including queued/paused/blocked marked
  `stopped` directly) · 2 no such goal, no active goal (without
  `--goal`), goal already terminal, or not bootstrapped.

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
4 again without guessing.
- `--json` fields: as `run` (plus `resumed_from_status`); with no ID,
  `{schema_version, goals[{id, status, reason}]}`.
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
creates a recovery point first under the maintenance lock, and applies
per the mid-goal timing table (data-model.md Policy; a goal's
`mode_override` beats it). A mode change is never a separate
`mode.changed` event.
- `--json` fields: `{schema_version, autonomy_mode}`.
- Exit 0 shown/set · 2 invalid mode value, or show before any policy
  exists · 1 recovery-point failure (nothing changed).

### `teli policy [show | set KEY VALUE]`
Show the effective policy, or set one persisted policy key (FR-021/023).
Settable keys are exactly the closed enumeration in data-model.md Policy
(`autonomy_mode`, `allow_api`, `allow_offload`, `api_endpoint`,
`api_credential_env`, the nine `budgets.*` keys, both
`license_policy.*` bools, `gap_failure_threshold`,
`routing_fallback_threshold`), each validated to its type/bounds plus
cross-field rules (data-model.md); unknown keys or invalid values exit
2 with the reason, nothing written. `show` prints effective values with
their sources (`policy`/`preset` cap/`default`).
Setting holds the maintenance lock, is audit-logged (`policy.revised`,
actor=operator, old → new), and creates a recovery point first; **if
recovery-point creation fails, the set aborts before changing anything,
exit 1, audited**. During an active goal, `policy set`/`mode` are
accepted and audited but apply per the mid-goal timing table
(data-model.md Policy). Before first bootstrap, `policy set` creates
the state directory and a policy file with fixed defaults, then applies
the set; the recovery point is deferred to bootstrap's S0 (stated in
output) since no prior state exists. This is the only persisted-policy
surface; `--allow-api`/`--allow-offload`/`--mode` flags are one-run
overrides and never write policy. The API key itself is never a policy
value — only the env-var name (`api_credential_env`).
- `--json` fields: show — `{schema_version, policy{...},
  effective{key: {value, source}}}`; set — `{schema_version, key, old,
  new, recovery_point_id | null}`.
- Exit 0 shown/set · 2 unknown key/invalid value/show before any policy
  exists · 1 recovery-point failure (nothing changed).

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
first, then retry. Rollback checks out the point's tag `teli-rp-<id>`
as a detached HEAD and refuses exit 2 if the snapshot schema version is
newer than the checked-out code supports. Unverified points are listed
but refused (exit 2).
- `--json` fields: list — `{schema_version, points[{id, created_at,
  reason, git_tag, verified}]}`; rollback — `{schema_version,
  to_point_id, reconciled_goal_ids[], goals_after_point[]}`.
- Exit 0 listed/rolled back · 2 dirty tree, unverified/unknown point,
  active/queued-goal interlock, schema downgrade, or not bootstrapped ·
  1 rollback failure (state left at the pre-rollback point, audited;
  safe mode entered if integrity is in doubt).

### `teli doctor [--safe | --clear-safe | --stop-daemon]`
Deterministic health checks: catalog hashes (manifest excludes itself),
audit chain integrity (a torn tail is named as a problem — doctor never
truncates it; any write-capable command does), snapshot verification,
model/backend reachability (a down-but-startable daemon is reported as
such — doctor never starts a daemon), disk/budget headroom, claim
heartbeat (not-applicable with no active goal; a stale claim is
reported for reclaim, and safe mode follows only if an integrity check
also fails). Records `state/doctor-last.json` and audits
`doctor.checked`. Works in safe-limited and safe mode; this is the
recovery core's front door.
- `--safe`: operator-entered safe mode (audited
  `recovery.safe_mode_entered`, `entered_by: operator`).
- `--clear-safe`: exit safe mode, only if all checks pass (audited
  `recovery.safe_mode_cleared`); if checks fail, exit 1, safe mode
  remains.
- `--stop-daemon`: stop the recorded **Teli-started** daemon only
  (pid + start-time verified, audited `backend.daemon_stopped`); an
  operator-started daemon is never stopped — exit 2 naming it.
- `--json` fields: `{schema_version, healthy, readiness,
  problems[{check, detail, remedy}], daemon}`.
- Exit 0 healthy / safe-mode change applied / daemon stopped ·
  1 problems found (each named with remedy) · 2 not bootstrapped, or
  `--stop-daemon` with no Teli-started daemon.

## Guarantees

- `status`, `audit`, `doctor`, `rollback` never require a loaded model
  and never start a daemon.
- No command silently changes policy, mode, or configuration: every
  change is an audit event with actor and justification.
- State directory resolves once (`--state-dir` > `$XDG_STATE_HOME/teli` >
  `~/.local/state/teli`); the pidfile is `<state-dir>/run.pid` containing
  `{pid, process_start_time, goal_id}`. A pidfile is trusted only if the
  pid is alive **and** its start time matches (pid-reuse check); stale
  pidfiles are ignored and removed. Audit appends from concurrent
  invocations are serialised by the flock protocol in plan.md — no
  invocation writes `audit.jsonl` outside it. Bootstrap/rollback/
  recovery-point-creating policy changes hold the maintenance lock
  exclusively; claim transactions hold it shared (plan.md).
- Config/policy/daemon writes are atomic (tmp + fsync + rename + fsync
  dir); `current` generation swaps are atomic the same way.
