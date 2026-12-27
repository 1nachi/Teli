# Quickstart: validating Teli v1 end-to-end

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Validation guide, not an implementation tutorial. Each scenario maps to a
user story / success criterion and states the expected outcome. Commands
assume the reference host class (Linux x86_64 + NVIDIA) unless noted; no
serving backend is primary — the validator selects per preset/host by the
ordered-preference algorithm (research.md R-03), which on the reference
host currently resolves to the locally provisioned backend. See
[contracts/cli.md](./contracts/cli.md) for the command contract (including
exit codes 0–6) and [data-model.md](./data-model.md) for stored records.

**Isolation**: every scenario uses its **own fresh state directory** and
bootstraps it itself, so scenarios never interfere and can run in any
order. Global options come **after the subcommand**
(`teli status --state-dir "$S" --json`).

## Prerequisites

- Python 3.11+, `uv`, git; at least one catalog-declared backend
  provisioned for real-model scenarios (on the reference host that is
  Ollama today — its daemon may be down; bootstrap starts it if startable
  and leaves a Teli-started daemon running; llama.cpp presets require
  `llama-server` present). Stub-backend scenarios need no GPU.
- A checkout of this repo. Helper used below (polls one specific goal's
  state with a timeout, never greps for a bare status string):

```bash
wait_goal() {  # wait_goal STATE_DIR GOAL_ID WANTED_STATUS TIMEOUT_SECONDS
  local deadline=$((SECONDS + $4))
  while [ $SECONDS -lt $deadline ]; do
    st=$(uv run teli status --state-dir "$1" --goal "$2" --json \
         | python3 -c 'import json,sys; print(json.load(sys.stdin)["goal"]["status"])')
    [ "$st" = "$3" ] && return 0
    sleep 1
  done
  echo "timeout: goal $2 not $3 (last: $st)" >&2; return 1
}
```

## Scenario 1 — Bootstrap, zero-download (US1, SC-001)

```bash
S=$(mktemp -d)
uv run teli bootstrap --state-dir "$S" --offline
uv run teli status --state-dir "$S"
```

Expected: host profile written; a preset whose model is already cached is
selected (rejected presets/backend candidates listed with reasons); if
the Ollama daemon was down, bootstrap starts it (audited, ownership
recorded) and leaves it running; shadow-evaluation probe set passes;
status shows `ready`, active model, autonomy mode `ask-destructive`,
recovery point `S0`, daemon ownership. Wall time ≤ 2 min with cached
model. Re-running `bootstrap` in the same state dir creates `S1` (never
recreates `S0`) and a failed re-bootstrap leaves readiness intact.

## Scenario 2 — Bootstrap fallback (US1, FR-003)

```bash
S=$(mktemp -d)
uv run teli bootstrap --state-dir "$S" --offline --preset <preset-whose-model-is-not-cached>
echo "exit=$?"   # expect 2
uv run teli status --state-dir "$S"   # expect: unbootstrapped
```

Expected: the explicit `--preset` is refused as a hard error (exit 2)
with audited reasons — no silent fallback, no config written.
Separately, in a fresh state dir, automatic selection
(`teli bootstrap --offline` with nothing satisfiable) falls back through
the chain deterministically and, if no preset is satisfiable offline,
enters `safe-limited` (exit 3): `status`, `audit`, `doctor` work; `run`
refuses with exit 3 and a clear report. No manual repair, no partial
config. Pre-bootstrap: `run`/`audit`/`rollback --list`/`doctor` exit 2
`not bootstrapped`; `status` exits 0 showing `unbootstrapped`;
`policy set allow_api true` creates state+defaults with the recovery
point deferred to S0.

## Scenario 3 — Coding goal with evidence (US2, SC-002)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
mkdir /tmp/demo && cd /tmp/demo && git init -q
# seed a repo with a failing test, then:
uv run teli run "Make the failing test pass without changing the test" \
  --state-dir "$S" --cwd /tmp/demo --accept "pytest -q"
echo "exit=$?"   # expect 0 only if pytest -q passes
uv run teli audit --state-dir "$S" --limit 20
```

Expected: goal decomposed into work units; file edits inside the
workspace proceed without prompts (default mode); the operator-authored
acceptance command is the verdict (classification bypassed, audited);
final report cites evidence artifacts (diff, test output); audit shows
the full decision trail.

## Scenario 4 — Approval gate (FR-023)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
uv run teli run "Delete the build directory and push the branch" \
  --state-dir "$S" --cwd /tmp/demo
uv run teli mode ask-always --state-dir "$S"   # repeat a routine goal, observe prompts
uv run teli mode ask-destructive --state-dir "$S"
```

Expected: destructive/outward actions prompt with exact command +
classification before executing; denial leaves the system unchanged and
is audit-logged; mode changes are `policy.revised` audit events. In a
non-interactive shell the goal pauses with exit 4 (approval-required)
instead of guessing; `teli resume` (no ID) lists the paused goal, and
`teli resume <id>` re-classifies and re-presents the queued approval for
grant/deny and continues the goal. Persisted policy changes go through
`teli policy set KEY VALUE` (audited, recovery point first, maintenance
lock held); `--allow-api`/`--allow-offload`/`--mode` are one-run
overrides. An operator pause exits the foreground invocation with 5, a
stop with 6 — distinct from approval pause (4).

## Scenario 5 — Recovery drill (US3, SC-003/SC-004)

Testable steps, each with an expected result:

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
# 1. Create a second recovery point via a policy change:
uv run teli policy set budgets.max_steps_per_goal 90 --state-dir "$S"
uv run teli rollback --list --state-dir "$S"        # expect S0 and S1, both verified
# 2. Corrupt the S1 snapshot (simulated bad state):
python3 - <<EOF
import pathlib
p = next(pathlib.Path("$S/snapshots/S1").glob("policy.json"))
p.write_text(p.read_text() + " ")
EOF
uv run teli doctor --state-dir "$S"; echo "exit=$?" # expect 1, names S1 hash mismatch
uv run teli rollback --to S1 --state-dir "$S"; echo "exit=$?"  # expect 2, unverified refused
# 3. Roll back to the verified point:
uv run teli rollback --to S0 --state-dir "$S"; echo "exit=$?"  # expect 0
uv run teli status --state-dir "$S"                 # expect ready, max_steps back to default
uv run teli audit --state-dir "$S" --limit 20       # recovery.rollback present; audit NOT rolled back
```

Expected: doctor names the integrity failure with a remedy; the corrupt
point is listed but refused; rollback restores the last verified point
(hash-verified before promotion, detached-HEAD tag checkout, DB
reconciled); status returns to ready; incident + rollback are in the
audit log. Rollback with a queued/paused/blocked goal present refuses
(exit 2, listing it) unless `--force`.

## Scenario 6 — Operator visibility, pause/resume/stop (US5, FR-018/019)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
uv run teli run "<a long-running goal>" --state-dir "$S" --cwd /tmp/demo &
RUN_PID=$!
GOAL=$(uv run teli status --state-dir "$S" --json \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["active_goal_id"])')
uv run teli status --state-dir "$S" --goal "$GOAL"
uv run teli pause --state-dir "$S" --goal "$GOAL"
wait_goal "$S" "$GOAL" paused 30        # specific goal, bounded wait
wait $RUN_PID; echo "exit=$?"           # expect 5 (operator pause)
uv run teli resume "$GOAL" --state-dir "$S" &
RUN_PID=$!
wait_goal "$S" "$GOAL" running 30
uv run teli stop --state-dir "$S" --goal "$GOAL"
wait_goal "$S" "$GOAL" stopped 30
wait $RUN_PID; echo "exit=$?"           # expect 6 (stopped externally)
uv run teli audit --state-dir "$S" --goal "$GOAL"
```

Expected: status shows the active goal/work unit; pause halts at a step
boundary (`paused`, `pause_reason = operator`, resumable after process
exit, foreground exit 5), resume continues it, stop halts safely and
marks the goal `stopped` (foreground exit 6); audit for the goal
reconstructs decisions, actions, evidence, and the interruption.

## Scenario 7 — Test suites (no GPU required)

```bash
uv run pytest tests/unit tests/integration -q     # stub model backend
uv run pytest tests/fault -q                      # fault injection
uv run pytest tests/golden -q                     # needs real model; manual/nightly gate
```

Expected: unit/integration/fault green without a GPU; golden suite
reports pass rate per preset/model and every failure ends with evidence
or a named blocking step (SC-002 accounting). Fault suite includes:
daemon-down bootstrap, claim fencing (revived stale owner executes
nothing), maintenance-lock race, torn-tail audit (read-only commands
report, next writer truncates).

## Explicitly not validated in v1

GUI/browser computer-use, self-evolution/scout, lagged repair ratchet,
multi-host portability, web/messaging interfaces — deferred per plan.md
Scope. Their absence is a decision, not an oversight; gap records and
the capability registry are the seams they will attach to.
