# Contract: `teli` CLI (v1)

**Feature**: `001-self-evolving-agent-system` | **Requirement**: FR-024

The CLI is v1's only operator interface. Commands are stable contract:
names, arguments, exit codes, and `--json` output shapes may be extended but
not broken within v1. Human output goes to stdout; progress/diagnostics to
stderr. Every state-changing command writes an audit event.

Global options: `--state-dir DIR` (default `$XDG_STATE_HOME/teli`),
`--json` (machine-readable output on stdout), `--quiet`.

Exit codes: `0` success · `1` failure (goal failed, check failed) ·
`2` usage/config error · `3` safe-limited mode refusal · `4` approval
required but no interactive terminal (action queued, goal paused).

## Commands

### `teli bootstrap [--offline] [--preset ID] [--allow-offload] [--allow-api]`
Probe host, select operating configuration from catalog, acquire/verify
model, run the shadow-evaluation probe set (plan.md Bootstrap step 4 — bounded,
versioned, deterministic-decoding admission gate),
write config + recovery point S0.
- **Interlock**: while a goal is active (`planning`/`running`), bootstrap
  refuses — exit 2, message naming the active goal; stop/pause-and-wait
  first. If recovery-point creation (S0) fails, bootstrap aborts before
  writing config, exit 1, audited.
- `--offline`: never touch network; use cached models only.
- `--preset`: operator override of selection (still validated). An
  explicit preset that fails validation is a **hard error: exit 2** with
  the rejection reasons, no fallback, no config written — the operator
  asked for that preset, silently substituting another would lie. The
  fallback chain applies only to automatic selection.
- `--allow-offload` / `--allow-api`: one-run overrides permitting hybrid
  offload presets / the remote-API backend for this bootstrap. Flags never
  persist: the persisted defaults are `Policy.allow_offload` /
  `Policy.allow_api` (set via `teli policy set`, below); a flag overrides
  policy for this invocation only, and the config snapshot records the
  effective values **and their source** (`flag` vs `policy`) so snapshot/
  policy divergence from a flag is explained, not an audit anomaly.
  Offload still refused unless the validator RAM-headroom check passes
  (research.md R-04).
- Explicit `--preset` whose model is not cached under `--offline` is a
  validation failure: **exit 2**, reason named, no config written (a known
  digest is not a cached model). Automatic selection instead walks the
  chain past uncached presets when offline.
  Backend is selected by the deterministic ordered-preference algorithm
  (R-03), none primary, and reported in the output with the rejection
  reasons for every eliminated preset/backend candidate.
- Output: host profile summary, selected preset/model/backend, rejected
  presets and backend candidates with reasons, shadow-evaluation result,
  readiness state (`ready` | `safe-limited`).
- Exit 0 if ready; 3 if safe-limited (still a successful bootstrap);
  2 if an explicit `--preset` is invalid; 1 on hard failure.

### `teli run "<goal>" [--cwd DIR] [--accept "<command>"] [--mode MODE] [--allow-api]`
Submit a goal and execute it in the foreground. Streams work-unit
progress; approval prompts appear inline in ask modes. Ends with
verified-completion evidence summary or failure report naming the
blocking step.
- **Queueing**: one goal is active at a time (single-active claim,
  plan.md cross-process mechanics). If another goal is active, this goal
  is persisted `queued` — with its effective `allow_api`/`allow_offload`/
  `mode_override` persisted on the Goal at submission — and the invocation
  **blocks in the foreground**, polling, until its turn, then executes and
  exits with its own outcome — there is no "queued" exit code and no
  daemon. Claim order is FIFO by (`queued_at`, `seq`), enforced inside
  the claim transaction: a younger invocation cannot claim ahead of an
  older queued goal. Queue persistence in SQLite is crash recovery: if a
  blocking invocation dies, its goal stays `queued` and the next
  `run`/`resume` claims the oldest queued goal first before starting new
  work, so queued goals are never stranded. A stale claim (owner dead or
  heartbeat > 120 s) is reclaimed to `blocked`/`interrupted` on claim
  attempt (plan.md), so a killed run never wedges the queue.
- `--accept`: deterministic acceptance command run in `--cwd`; exit 0 =
  criterion met. Without it, acceptance is the work units' own checks.
- `--mode`: per-goal autonomy mode override (`Goal.mode_override`,
  audited; does not change the policy default).
- `--allow-api`: one-run override as on `bootstrap`; never persists.
  Permits an API backend **only if the bootstrapped preset declares an
  API backend eligible**; otherwise exit 2 with an explanation naming the
  preset — no silent preset switch (re-bootstrap explicitly instead).
- Exit 0 verified · 1 failed · 3 safe-limited refusal · 4 paused
  awaiting approval (non-interactive; the queued action and goal state
  persist — continue with `teli resume`).

### `teli status [--goal ID]`
System state: readiness, active configuration, model residency, active/
queued goals, autonomy mode, last recovery point. With `--goal`, that
goal's work units and evidence references.
Exit 0 (including safe-limited and no active goal) · 2 unknown `--goal`
ID or unreadable state dir.

### `teli audit [--goal ID] [--since TS] [--limit N]`
Render audit history (human table or `--json` lines). Read-only; works in
safe-limited mode.

### `teli pause [--goal ID]`
Operator pause (FR-019): sets `Goal.pause_requested` in SQLite; the
control loop pauses at the next step boundary (current action finishes,
no new action starts), persists state, marks the goal `paused` with
`pause_reason = operator`, audit-logs `goal.paused`, and the foreground
`run`/`resume` invocation exits 4. Without `--goal`, pauses the active
goal. By goal state: `queued` → `pause_requested` recorded, honoured at
claim (starts paused before its first step), exit 0; `paused` → no-op,
exit 0; `blocked` → exit 2 (resolve via `teli resume`); terminal → exit
2. Exit 0 pause requested/recorded/no-op · 2 no such/active goal or
state does not accept pause. Continue with `teli resume`.

### `teli stop [--goal ID]`
Stop active work safely: current action finishes or is killed per
budget rules, goal marked `stopped` (terminal), interruption
audit-logged (FR-019). Without `--goal`, stops the active goal; stopping
a `queued`/`paused`/`blocked` goal marks it `stopped` directly.
Cross-process: `stop`/`pause` run as their own invocations; they set
`Goal.stop_requested`/`Goal.pause_requested` in SQLite and, if the
pidfile (below) names a verified live control process, send it SIGTERM
as a latency optimisation only — the DB flag is the mechanism, the loop
polls it between actions and before each model turn, and SIGTERM is
handled by finishing/killing the current action per budget rules, never
by dying mid-write.
Exit 0 stop requested/recorded (including queued/paused/blocked marked
`stopped` directly) · 2 no such goal, no active goal (without `--goal`),
or goal already terminal.

### `teli resume [GOAL_ID]`
Continue a `queued`/`paused`/`blocked` goal (FR-019). With no ID, lists
queued/paused/blocked goals with their reason and exits 0. With an ID,
that goal is resumed **ahead of the FIFO queue** — an explicitly
requested resume is operator intent and takes priority over queued
goals (still under the single-active claim; it blocks while another goal
is active). A `blocked` goal with `blocked_reason = interrupted`
(stale-claim reclaim) re-presents like any blocked goal:
retry/replan/abandon is also the operator force-release path. Resume
reconstructs goal/work-unit/action state from SQLite + audit (works
after the original `run` process has exited) and continues in the
foreground under the single-active claim; a second concurrent `resume`
of the same goal, or `resume` while another goal is active, blocks
until its turn like `run` (it never runs two loops on one goal).
- Queued approval: the action is **re-classified** against current
  workspace/policy/mode and shown with its classification. If
  classification or context changed since queueing, the change is shown
  and grant must be given afresh; grant then executes that exact action
  and the loop continues. Deny marks the action denied and the loop
  replans; each deny/replan consumes goal step budget.
- `blocked` goal (no queued approval): re-presents the failure/blocking
  step and offers retry (same work unit), replan (new decomposition), or
  abandon (goal `failed` with the blocking step named); non-interactive
  resume of a blocked goal exits 4 without guessing.
- Operator-paused goal: simply continues the loop.
In a non-interactive shell with a queued approval still pending, exits
4 again without guessing. Exit 0 verified · 1 failed · 2 unknown goal or
goal not in a resumable state · 3 safe-limited · 4 still awaiting
approval/operator choice. Resume is audit-logged (`goal.resumed`,
actor=operator).

### `teli mode [ask-always|ask-destructive|never-ask]`
Show or set the default autonomy mode (FR-023; sugar for
`teli policy set autonomy_mode …`). Setting is audit-logged with
actor=operator and creates a recovery point first (T056 path); during an
active goal it applies at the next step boundary (below).
Exit 0 shown/set · 2 invalid mode value.

### `teli policy [show | set KEY VALUE]`
Show the effective policy, or set one persisted policy key (FR-021/023).
Settable keys are exactly the closed enumeration in data-model.md Policy
(`autonomy_mode`, `allow_api`, `allow_offload`, the seven `budgets.*`
keys, both `license_policy.*` bools, `gap_failure_threshold`,
`routing_fallback_threshold`), each validated to its type/bounds;
unknown keys or invalid values exit 2 with the reason, nothing written.
Setting is audit-logged (`policy.revised`, actor=operator, old → new)
and creates a recovery point first; **if recovery-point creation fails,
the set aborts before changing anything, exit 1, audited**. During an
active goal, `policy set`/`mode` are accepted and audited but apply at
the **next step boundary** (mode and budgets alike, never mid-action).
Before first bootstrap, `policy set` creates the state directory and a
policy file with defaults, then applies the set; the recovery point is
deferred to bootstrap's S0 (stated in output) since no prior state
exists. This is the only persisted-policy surface;
`--allow-api`/`--allow-offload`/`--mode` flags are one-run overrides and
never write policy. Exit 0 shown/set · 2 unknown key/invalid value ·
1 recovery-point failure (nothing changed).

### `teli rollback [--to POINT] [--list]`
List verified recovery points, or roll back code/config/state pointer to
one (default: last verified). Works in safe-limited mode; never requires
the control model. Rollback acts on **Teli's own repo checkout and state
directory only** — never on a goal workspace. If Teli's checkout has a
dirty working tree, rollback refuses (exit 2, listing the dirty paths)
rather than discarding operator work; commit/stash first, then retry.
Unverified points are listed but refused (exit 2). **Interlock**: while
a goal is active, rollback (not `--list`) refuses — exit 2, message
naming the active goal. Exit 0 listed/rolled back · 2 dirty tree,
unverified/unknown point, or active-goal interlock · 1 rollback failure
(state left at the pre-rollback point, audited).

### `teli doctor`
Deterministic health checks: catalog hashes, audit chain integrity,
snapshot verification, model/backend reachability, disk/budget headroom,
heartbeat. Exit 0 healthy · 1 problems found (each named with remedy).
Works in safe-limited mode; this is the recovery core's front door.

## Guarantees

- `status`, `audit`, `doctor`, `rollback` never require a loaded model.
- No command silently changes policy, mode, or configuration: every change
  is an audit event with actor and justification.
- State directory resolves once (`--state-dir` > `$XDG_STATE_HOME/teli` >
  `~/.local/state/teli`); the pidfile is `<state-dir>/run.pid` containing
  `{pid, process_start_time, goal_id}`. A pidfile is trusted only if the
  pid is alive **and** its start time matches (pid-reuse check); stale
  pidfiles are ignored and removed. Audit appends from concurrent
  invocations are serialised by the flock protocol in plan.md — no
  invocation writes `audit.jsonl` outside it.
- `--json` output is a single JSON object per invocation (except `audit`,
  which emits JSONL), schema-versioned with `schema_version: 1`.
