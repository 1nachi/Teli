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

### `teli bootstrap [--offline] [--preset ID] [--allow-offload]`
Probe host, select operating configuration from catalog, acquire/verify
model, smoke test, write config + recovery point S0.
- `--offline`: never touch network; use cached models only.
- `--preset`: operator override of selection (still validated; invalid
  preset is refused with reasons, not forced).
- `--allow-offload`: permit hybrid CPU/GPU offload presets; still refused
  unless the validator RAM-headroom check passes (research.md R-04).
  Backend is selected per preset+host, none primary (R-03), and reported
  in the output with selection reasons.
- Output: host profile summary, selected preset/model, rejected presets
  with reasons, readiness state (`ready` | `safe-limited`).
- Exit 0 if ready; 3 if safe-limited (still a successful bootstrap);
  1 on hard failure.

### `teli run "<goal>" [--cwd DIR] [--accept "<command>"] [--mode MODE]`
Submit a goal and execute it in the foreground (queueing if another goal is
active). Streams work-unit progress; approval prompts appear inline in ask
modes. Ends with verified-completion evidence summary or failure report
naming the blocking step.
- `--accept`: deterministic acceptance command run in `--cwd`; exit 0 =
  criterion met. Without it, acceptance is the work units' own checks.
- `--mode`: per-goal autonomy mode override (audited).
- Exit 0 verified · 1 failed · 4 paused awaiting approval (non-interactive).

### `teli status [--goal ID]`
System state: readiness, active configuration, model residency, active/
queued goals, autonomy mode, last recovery point. With `--goal`, that
goal's work units and evidence references.

### `teli audit [--goal ID] [--since TS] [--limit N]`
Render audit history (human table or `--json` lines). Read-only; works in
safe-limited mode.

### `teli stop [--goal ID]`
Pause/stop active work safely: current action finishes or is killed per
budget rules, goal marked `stopped`, interruption audit-logged (FR-019).
Without `--goal`, stops the active goal.

### `teli mode [ask-always|ask-destructive|never-ask]`
Show or set the default autonomy mode (FR-023). Setting is audit-logged
with actor=operator.

### `teli rollback [--to POINT] [--list]`
List verified recovery points, or roll back code/config/state pointer to
one (default: last verified). Works in safe-limited mode; never requires
the control model.

### `teli doctor`
Deterministic health checks: catalog hashes, audit chain integrity,
snapshot verification, model/backend reachability, disk/budget headroom,
heartbeat. Exit 0 healthy · 1 problems found (each named with remedy).
Works in safe-limited mode; this is the recovery core's front door.

## Guarantees

- `status`, `audit`, `doctor`, `rollback` never require a loaded model.
- No command silently changes policy, mode, or configuration: every change
  is an audit event with actor and justification.
- `--json` output is a single JSON object per invocation (except `audit`,
  which emits JSONL), schema-versioned with `schema_version: 1`.
