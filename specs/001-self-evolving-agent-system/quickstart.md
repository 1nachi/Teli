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
`ask-destructive`, recovery point `S0` (first allocated id in a fresh
state dir; its git tag is state-dir-scoped,
`teli-rp-<state_id>-S0`, so another fresh state dir against the
same checkout also starts at `S0` under its own tag, and
foreign/legacy tags are ignored), daemon ownership. Wall time
≤ 2 min with cached model. Re-running `bootstrap` in the same state
dir with an unchanged catalog creates `S1` (a changed catalog
takes a pre-change point first, so that run reports the
post-selection point `S2`; ids are allocated by scanning DB + snapshots +
in-scope git tags + audit and are never reused, even after a rollback); a failed/exhausted
re-bootstrap leaves the previous ready configuration and readiness
intact and exits 1 saying so (never a downgrade to safe-limited).

## Scenario 2 — Bootstrap fallback and refusals (US1, FR-003)

Self-contained; three independent fresh state dirs:

```bash
# 2a. Explicit invalid preset: hard error, no fallback, no config/
# readiness/generation written (the audit log records the refusal).
S=$(mktemp -d)
uv run teli bootstrap --state-dir "$S" --offline --preset no-such-preset
echo "exit=$?"   # expect 2
uv run teli status --state-dir "$S"   # expect: unbootstrapped
uv run teli run "anything" --state-dir "$S"; echo "exit=$?"  # expect 2, no goal persisted

# 2b. Pre-bootstrap policy: created at state/policy.json, adopted by bootstrap.
S=$(mktemp -d)
uv run teli policy set allow_api true --state-dir "$S"   # recovery point deferred to the first bootstrap point
uv run teli bootstrap --state-dir "$S" --offline
uv run teli policy show --state-dir "$S"   # allow_api true; state/policy.json now removed (adopted)

# 2c. Safe-limited: automatic selection with nothing satisfiable.
# (Deterministic form is the simulated-profile suite — a real host may
# legitimately satisfy a preset offline; run the fixture test:)
uv run pytest tests/unit/test_catalog.py -q -k simulated_profiles
uv run pytest tests/integration/test_bootstrap_fallback.py -q
```

Expected: the explicit `--preset` is refused as a hard error (exit 2)
with audited reasons — no silent fallback, no config/readiness/
generation written (the audit chain, created by the attempt,
records `bootstrap.started` and the rejection), and a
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

Testable steps, each with an expected result and its side effects:

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
# 1. Create a second recovery point via a policy change. The point
#    snapshots the PRE-change state, so S1 holds the default
#    max_steps_per_goal=100 while the live policy becomes 90:
uv run teli policy set budgets.max_steps_per_goal 90 --state-dir "$S"
uv run teli rollback --list --state-dir "$S"        # expect S0 and S1, both verified
uv run teli policy show --state-dir "$S"            # expect max_steps_per_goal 90 (live)
# 2. Corrupt the S1 snapshot (simulated bad state):
python3 - <<EOF
import pathlib
p = pathlib.Path("$S/snapshots/S1/policy.json")
p.write_text(p.read_text() + " ")
EOF
uv run teli doctor --state-dir "$S"; echo "exit=$?" # expect 1, names S1 hash mismatch
uv run teli status --state-dir "$S"                 # expect effective readiness safe-mode
                                                    # (doctor integrity failure entered it;
                                                    #  readiness record itself still ready)
uv run teli rollback --to S1 --state-dir "$S"; echo "exit=$?"  # expect 2, corrupt point refused,
                                                    # nothing changed, still safe-mode
# 3. Roll back to the verified point (works in safe mode):
uv run teli rollback --to S0 --state-dir "$S"; echo "exit=$?"  # expect 0
uv run teli status --state-dir "$S"                 # expect ready, safe mode cleared
uv run teli policy show --state-dir "$S"            # expect max_steps back to default 100
uv run teli rollback --list --state-dir "$S"        # S0 verified; S1 still listed, state corrupt
                                                    # (recorded-verified, hash now fails;
                                                    #  union listing — ids are never reused)
uv run teli audit --state-dir "$S" --limit 20       # recovery.rollback present; audit NOT rolled back
# 4. The next point allocated is S2, never a reused S1:
uv run teli policy set budgets.max_steps_per_goal 90 --state-dir "$S"
uv run teli rollback --list --state-dir "$S"        # expect S2 verified alongside S0/S1
# 5. S1 is still corrupt, so doctor still fails on it — until the
#    operator acknowledges and retires it (audited, snapshot kept):
uv run teli doctor --state-dir "$S"; echo "exit=$?" # expect 1, S1 corrupt, safe mode entered
uv run teli doctor --clear-safe --state-dir "$S"; echo "exit=$?"
                                                    # expect 1, safe mode remains (S1 corrupt)
uv run teli doctor --retire-point S1 --justification "snapshot corrupted in drill; S0/S2 verified" --state-dir "$S"
                                                    # expect exit 0, recovery.point_retired audited
uv run teli doctor --clear-safe --state-dir "$S"; echo "exit=$?"
                                                    # expect 0, safe mode cleared
uv run teli rollback --list --state-dir "$S"        # S1 state retired; S0/S2 verified
uv run teli rollback --to S1 --state-dir "$S"; echo "exit=$?"
                                                    # expect 2, retired point refused
```

Expected: doctor re-hashes every recorded-verified point, names
S1's hash mismatch as the `snapshot_rehash` integrity failure
with a remedy (exit 1; check names/severities per the canonical
data-model.md DoctorRecord enumeration) and enters safe mode;
the corrupt point is listed (`state: corrupt`, `verified: false`)
but refused with no state change;
rollback to the verified point works from safe mode, clears it, and
restores the pre-change policy value (schema version read from the
tag via `git show` before checkout, snapshot re-hashed and reconciled
against the audit-recorded manifest hash before promotion,
detached-HEAD tag checkout, DB reconciled, readiness rewritten
`ready`); status returns to ready; incident + rollback are in the
audit log, which is never rolled back. A corrupt point blocks `doctor --clear-safe` until the operator
retires it with `doctor --retire-point S<n> --justification …`
(audited acknowledgement; snapshot and tag retained, doctor then
reports it as the `retired_points` advisory, rollback to it stays
refused).
Rollback with a
queued/paused/blocked goal present refuses (exit 2, listing it) unless
`--force`. With no recovery points at all (e.g. safe-limited),
`rollback --list` exits 0 with an empty list and a rollback attempt
exits 2 `no_recovery_point`.

## Scenario 6 — Operator visibility, pause/resume/stop (US5, FR-018/019)

```bash
S=$(mktemp -d); uv run teli bootstrap --state-dir "$S" --offline
DEMO=$(make_demo)   # own fresh repo; slow.py runs ~60 s
uv run teli run "Run python3 ./slow.py and report its final output" \
  --state-dir "$S" --cwd "$DEMO" &
RUN_PID=$!
# Wait (bounded) for the goal to be claimed — active_goal_id is null
# until then; never read it once and race the claim:
GOAL=""
for i in $(seq 1 60); do
  GOAL=$(uv run teli status --state-dir "$S" --json \
    | python3 -c 'import json,sys; print(json.load(sys.stdin)["active_goal_id"] or "")')
  [ -n "$GOAL" ] && break; sleep 1
done
[ -n "$GOAL" ] || { echo "goal never became active" >&2; exit 1; }
uv run teli status --state-dir "$S" --goal "$GOAL"
uv run teli pause --state-dir "$S" --goal "$GOAL"   # flag write audits goal.pause_requested;
                                                    # SIGTERM sent only after it succeeds
wait_goal "$S" "$GOAL" paused 90        # specific goal, bounded wait; pause takes
                                        # effect at the next step boundary, so a
                                        # running slow.py action may finish first (~60 s)
wait $RUN_PID; echo "exit=$?"           # expect 5 (operator pause)
uv run teli resume "$GOAL" --state-dir "$S" &
RUN_PID=$!
wait_goal "$S" "$GOAL" running 60
uv run teli stop --state-dir "$S" --goal "$GOAL"    # audits goal.stop_requested, then SIGTERM
wait_goal "$S" "$GOAL" stopped 30       # stop kills the action process group — no 60 s wait
wait $RUN_PID; echo "exit=$?"           # expect 6 (stopped externally)
uv run teli resume "$GOAL" --state-dir "$S"; echo "exit=$?"  # expect 2: stopped is terminal
uv run teli audit --state-dir "$S" --goal "$GOAL"   # pause_requested/paused/resumed/
                                                    # stop_requested/stopped all present
```

Expected: `python3 ./slow.py` is the routine workspace-script
form (explicit relative path, no interpreter options —
contracts/task-result.md), so it runs without a prompt in the
default mode; status shows the active goal/work unit; pause is recorded
(`goal.pause_requested`), halts at a step boundary (`paused`,
`pause_reason = operator`, resumable after process exit, foreground
exit 5) — it does not kill a running shell action, hence the 90 s
bounded wait; resume continues it; stop is recorded
(`goal.stop_requested`), kills the current action's process group,
and marks the goal `stopped` (terminal, foreground exit 6, final
`slow.py` output never reported); audit for the goal reconstructs
decisions, actions, evidence, and both interruptions. A pause/stop
whose flag write times out behind an exclusive maintenance section
exits 2 with the flag not set and no SIGTERM sent — retry it.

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
audit (read-only commands report; doctor
verify-then-truncate-then-reports — a corrupt prefix with a torn
fragment is never truncated),
re-bootstrap exhaustion retaining the previous ready configuration.
Audit-order and doctor-check expectations in these scenarios are
the canonical data-model.md AuditEvent audit-order statement and
DoctorRecord enumeration, incorporated by reference.

## Explicitly not validated in v1

GUI/browser computer-use, self-evolution/scout, lagged repair ratchet,
multi-host portability, web/messaging interfaces — deferred per plan.md
Scope. Their absence is a decision, not an oversight; gap records and
the capability registry are the seams they will attach to.
