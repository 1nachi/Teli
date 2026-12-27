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

**Isolation**: every scenario is **self-contained**: it uses its **own
fresh state directory**, bootstraps it itself, and creates its own demo
workspace with the `make_demo` helper below — no scenario depends on a
previous scenario's state, files, or working directory, and they can
run in any order. Global options come **after the subcommand**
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
make_demo() {  # prints a fresh demo repo path with a failing test + a slow script
  local d; d=$(mktemp -d)
  git -C "$d" init -q
  printf 'def add(a, b):\n    return a - b\n' > "$d/calc.py"
  printf 'from calc import add\n\ndef test_add():\n    assert add(2, 3) == 5\n' > "$d/test_calc.py"
  printf 'import time\nfor i in range(60):\n    print(i, flush=True)\n    time.sleep(1)\n' > "$d/slow.py"
  git -C "$d" add -A && git -C "$d" -c user.email=demo@demo -c user.name=demo commit -qm seed
  echo "$d"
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
recorded in `daemon.json` under `"<backend>@<endpoint>"`) and leaves it
running; shadow-evaluation probe set passes; `state/readiness.json`
records `ready` with the preset; status shows effective readiness
`ready` plus the persisted record, active model, autonomy mode
`ask-destructive`, recovery point `S0`, daemon ownership. Wall time
≤ 2 min with cached model. Re-running `bootstrap` in the same state
dir creates `S1` (never recreates `S0`); a failed/exhausted
re-bootstrap leaves the previous ready configuration and readiness
intact and exits 1 saying so (never a downgrade to safe-limited).

## Scenario 2 — Bootstrap fallback and refusals (US1, FR-003)

Self-contained; three independent fresh state dirs:

```bash
# 2a. Explicit invalid preset: hard error, no fallback, nothing written.
S=$(mktemp -d)
uv run teli bootstrap --state-dir "$S" --offline --preset no-such-preset
echo "exit=$?"   # expect 2
uv run teli status --state-dir "$S"   # expect: unbootstrapped
uv run teli run "anything" --state-dir "$S"; echo "exit=$?"  # expect 2, no goal persisted

# 2b. Pre-bootstrap policy: created at state/policy.json, adopted by bootstrap.
S=$(mktemp -d)
uv run teli policy set allow_api true --state-dir "$S"   # recovery point deferred to S0
uv run teli bootstrap --state-dir "$S" --offline
uv run teli policy show --state-dir "$S"   # allow_api true; state/policy.json now removed (adopted)

# 2c. Safe-limited: automatic selection with nothing satisfiable.
# (Deterministic form is the simulated-profile suite — a real host may
# legitimately satisfy a preset offline; run the fixture test:)
uv run pytest tests/unit/test_catalog.py -q -k simulated_profiles
uv run pytest tests/integration/test_bootstrap_fallback.py -q
```

Expected: the explicit `--preset` is refused as a hard error (exit 2)
with audited reasons — no silent fallback, no config written, and a
refused `run` persists no goal. An explicit preset that validates but
fails acquire/shadow exits 1 with no chain advance and no config
change. Automatic selection falls back through the chain
deterministically (API preset last) and, if no preset is satisfiable,
persists `safe-limited` in `readiness.json` (exit 3): `status`,
`audit`, `doctor` work; `run` refuses with exit 3 and persists no
goal. No manual repair, no partial config. Pre-bootstrap:
`run`/`audit`/`rollback --list`/`doctor` exit 2 `not bootstrapped`;
`status` exits 0 showing `unbootstrapped`.

## Scenario 3 — Coding goal with evidence (US2, SC-002)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
DEMO=$(make_demo)   # own fresh repo; test_calc.py fails against calc.py
uv run teli run "Make the failing test pass without changing the test" \
  --state-dir "$S" --cwd "$DEMO" --accept "pytest -q"
echo "exit=$?"   # expect 0 only if pytest -q passes
uv run teli audit --state-dir "$S" --limit 20
uv run teli status --state-dir "$S" --json   # goal consumed counters recorded
```

Expected: goal decomposed into work units; file edits inside the
workspace proceed without prompts (default mode); the operator-authored
acceptance command is the verdict (classification bypassed, audited);
final report cites evidence artifacts (diff, test output); audit shows
the full decision trail.

## Scenario 4 — Approval gate (FR-023)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
DEMO=$(make_demo)   # own fresh repo, independent of Scenario 3
uv run teli run "Delete the build directory and push the branch" \
  --state-dir "$S" --cwd "$DEMO"
uv run teli mode ask-always --state-dir "$S"
uv run teli run "Run the test suite and report the result" \
  --state-dir "$S" --cwd "$DEMO"   # routine-but-state-changing: prompts in ask-always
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

Expected: doctor names the integrity failure with a remedy (exit 1 —
integrity, not advisory; a down-but-startable daemon in the same report
would be advisory and would not fail doctor); the corrupt
point is listed but refused; rollback restores the last verified point
(schema version read from the tag via `git show` before checkout,
hash-verified before promotion, detached-HEAD tag checkout, DB
reconciled, readiness rewritten `ready`); status returns to ready;
incident + rollback are in the audit log. Rollback with a
queued/paused/blocked goal present refuses (exit 2, listing it) unless
`--force`.

## Scenario 6 — Operator visibility, pause/resume/stop (US5, FR-018/019)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
DEMO=$(make_demo)   # own fresh repo; slow.py runs ~60 s
uv run teli run "Run python3 slow.py and report its final output" \
  --state-dir "$S" --cwd "$DEMO" &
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
nothing and its in-flight shell process group is killed),
maintenance-lock races (bootstrap vs claim; routing vs flag writers),
routing candidate shadow failure reloading the old model, torn-tail
audit (read-only commands report; doctor truncate-then-reports),
re-bootstrap exhaustion retaining the previous ready configuration.

## Explicitly not validated in v1

GUI/browser computer-use, self-evolution/scout, lagged repair ratchet,
multi-host portability, web/messaging interfaces — deferred per plan.md
Scope. Their absence is a decision, not an oversight; gap records and
the capability registry are the seams they will attach to.
