# Quickstart: validating Teli v1 end-to-end

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Validation guide, not an implementation tutorial. Each scenario maps to a
user story / success criterion and states the expected outcome. Commands
assume the reference host class (Linux x86_64 + NVIDIA) unless noted; no
serving backend is primary — the validator selects per preset/host by the
ordered-preference algorithm (research.md R-03), which on the reference
host currently resolves to the locally provisioned backend. See
[contracts/cli.md](./contracts/cli.md) for the command contract and
[data-model.md](./data-model.md) for stored records.

## Prerequisites

- Python 3.11+, `uv`, git; at least one catalog-declared backend
  provisioned for real-model scenarios (on the reference host that is
  Ollama today; llama.cpp presets require `llama-server` present).
  Stub-backend scenarios need no GPU.
- A checkout of this repo; a scratch directory for state so validation
  never touches a real installation:

```bash
export TELI_STATE=$(mktemp -d)
alias teli='uv run teli --state-dir "$TELI_STATE"'
```

## Scenario 1 — Bootstrap, zero-download (US1, SC-001)

```bash
teli bootstrap --offline
teli status
```

Expected: host profile written; a preset whose model is already cached is
selected (rejected presets/backend candidates listed with reasons);
shadow-evaluation probe set passes; status
shows `ready`, active model, autonomy mode `ask-destructive`, recovery
point `S0`. Wall time ≤ 2 min with cached model.

## Scenario 2 — Bootstrap fallback (US1, FR-003)

```bash
teli bootstrap --offline --preset <preset-whose-model-is-not-cached>
```

Expected: the explicit `--preset` is refused as a hard error (exit 2)
with audited reasons — no silent fallback, no config written. Separately,
automatic selection (`teli bootstrap --offline` with nothing satisfiable)
falls back through the chain deterministically and, if no preset is
satisfiable offline, enters `safe-limited`: `status`, `audit`, `doctor`
work; `run` refuses with exit 3 and a clear report. No manual repair, no
partial config.

## Scenario 3 — Coding goal with evidence (US2, SC-002)

```bash
mkdir /tmp/demo && cd /tmp/demo && git init -q
# seed a repo with a failing test, then:
teli run "Make the failing test pass without changing the test" \
  --cwd /tmp/demo --accept "pytest -q"
teli audit --limit 20
```

Expected: goal decomposed into work units; file edits inside the workspace
proceed without prompts (default mode); acceptance command is the verdict;
final report cites evidence artifacts (diff, test output); audit shows the
full decision trail. Exit 0 only if `pytest -q` passes.

## Scenario 4 — Approval gate (FR-023)

```bash
teli run "Delete the build directory and push the branch" --cwd /tmp/demo
teli mode ask-always   # then repeat a routine goal and observe prompts
teli mode ask-destructive
```

Expected: destructive/outward actions prompt with exact command +
classification before executing; denial leaves the system unchanged and is
audit-logged; mode changes are audit events. In a non-interactive shell the
goal pauses with exit 4 instead of guessing; `teli resume` (no ID) lists
the paused goal, and `teli resume <id>` re-classifies and re-presents the
queued approval for grant/deny and continues the goal. Persisted policy
changes go through `teli policy set KEY VALUE` (audited, recovery point
first); `--allow-api`/`--allow-offload`/`--mode` are one-run overrides.

## Scenario 5 — Recovery drill (US3, SC-003/SC-004)

```bash
teli rollback --list
# corrupt a state file / simulate a bad config change, then:
teli doctor
teli rollback
teli status
```

Expected: doctor names the integrity failure; rollback restores the last
verified recovery point (hash-verified before promotion); status returns
to ready; incident + rollback are in the audit log. An unverified/corrupt
recovery point is listed but refused.

## Scenario 6 — Operator visibility & stop (US5, FR-018/019)

```bash
teli run "<a long-running goal>" --cwd /tmp/demo &
teli status
teli pause            # goal pauses at next step boundary; wait for it:
until teli status --json | grep -q '"paused"'; do sleep 1; done
teli status           # confirm state: paused (pause_reason = operator)
teli resume <id-from-status> &
until teli status --json | grep -q '"running"'; do sleep 1; done
teli stop
until teli status --json | grep -q '"stopped"'; do sleep 1; done
teli audit --goal <id-from-status>
```

Expected: status shows active goal/work unit; pause halts at a step
boundary (`paused`, resumable after process exit), resume continues it,
stop halts safely and marks the goal `stopped`; audit for the goal
reconstructs decisions, actions, evidence, and the interruption.

## Scenario 7 — Test suites (no GPU required)

```bash
uv run pytest tests/unit tests/integration -q     # stub model backend
uv run pytest tests/fault -q                      # fault injection
uv run pytest tests/golden -q                     # needs real model; manual/nightly gate
```

Expected: unit/integration/fault green without a GPU; golden suite reports
pass rate per preset/model and every failure ends with evidence or a named
blocking step (SC-002 accounting).

## Explicitly not validated in v1

GUI/browser computer-use, self-evolution/scout, lagged repair ratchet,
multi-host portability, web/messaging interfaces — deferred per plan.md
Scope. Their absence is a decision, not an oversight; gap records and the
capability registry are the seams they will attach to.
