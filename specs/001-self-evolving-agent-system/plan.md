# Implementation Plan: Self-Evolving Computer-Use Agent System (v1)

**Branch**: `001-self-evolving-agent-system` | **Date**: 2026-12-27 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-self-evolving-agent-system/spec.md`
(clarified 2026-12-27), constitution v1.0.0, and `old-project/` as prior art.

## Summary

Build Teli v1 as a local-first Python CLI agent that (1) probes the host and
deterministically selects a compatible operating configuration from a curated,
checksummed catalog, (2) executes coding/terminal goals through a bounded
plan → act → verify loop against a local model, and (3) records every material
decision in an append-only audit log with verified recovery points and rollback
basics. GUI computer-use and self-evolution are explicitly deferred; the
architecture keeps their seams (capability registry, gap records, recovery
slots) without building them.

The design reuses the strongest ideas from `old-project/` (catalog-driven
bootstrap, Plane 0 deterministic recovery core, one-model lock, blackboard/task
contract, golden-task verification) and departs where v1 is better served by
simpler mechanisms. Every departure is recorded in [research.md](./research.md).

## Technical Context

**Language/Version**: Python 3.11+ (reference host: 3.14.4), managed with `uv`,
`pyproject.toml`, src layout. No build step beyond `uv sync`.

**Primary Dependencies**: `pydantic` v2 (typed envelopes/schemas), `httpx`
(model/API HTTP), `typer` + `rich` (CLI). Dev: `pytest`. Everything else is
stdlib (`sqlite3`, `subprocess`, `hashlib`, `fcntl`, `json`). Deliberately no
agent framework in v1.

**Storage**: Files first, database second.
- Append-only JSONL audit log (`state/audit.jsonl`) — source of truth for
  decisions (FR-010, SC-005).
- SQLite (WAL mode) for queryable state: goals, work units, artifacts index,
  recovery points (`state/teli.db`). Rebuildable from audit + artifacts.
- JSON files for host profile, operating configuration, catalog
  (`catalog/*.json`, checksummed, in-repo).
- Content-addressed artifact store (`state/artifacts/<sha256>/...`) and model
  weights referenced by digest, never copied per generation.
- Git for code/config generations; recovery points are git tags + state
  snapshot directories (see Recovery design).

**Testing**: `pytest` unit + integration; golden-task suite for the coding
capability (curated real tasks, deterministic acceptance checks); fault
injection basics (corrupt snapshot, kill control process, bad config,
unavailable model); recovery drills on a cloned state directory.

**Target Platform**: Linux x86_64 + NVIDIA GPU (clarified v1). Reference host
probed 2026-12-27: Lenovo LOQ (`nach-LOQ-15ARP9`), AMD Ryzen 7 7435HS
(16 threads, AVX2/FMA, no AVX-512/AMX), 22 GiB RAM, **0 swap**, NVIDIA
GeForce RTX 4060 Laptop GPU, 8188 MiB VRAM, compute cap 8.9, driver
595.112.07 / CUDA 13.2, ~648 MiB VRAM already used by desktop at probe time,
937 GB NVMe with 351 GB free, Ubuntu kernel 7.0.0-56-generic, Python 3.14.4,
Ollama 0.40.26 installed, no standalone `llama-server`. Models already on
disk include `qwen3.5:9b` (6.6 GB), `qwen3:8b`, `deepseek-r1:8b`,
`qwen3-vl:8b`, `qwen3-coder:30b` (18 GB — too large to be VRAM-resident).

**Project Type**: Single-project CLI application (`teli` command) with a
library core. No server, no web UI in v1 (FR-024).

**Performance Goals**: Bootstrap to ready/safe-limited ≤ 15 min on the
reference host (SC-001), with the zero-download path (model already cached)
≤ 2 min. One local model resident at a time; control-model turns budgeted,
not latency-optimised. Audit append must never block goal execution
measurably (single-writer JSONL append + fsync on material events only).

**Constraints**:
- 8 GiB VRAM hard ceiling, ~7.4 GiB practically available after desktop;
  model + KV cache must fit with ≥ 1 GiB headroom. 22 GiB RAM, no swap:
  hybrid offload of large models is an optional, validator-gated catalog
  preset for hosts with sufficient RAM headroom, never the default
  (research.md R-04).
- Local-first: no network required after catalog models are cached; remote
  APIs only on explicit operator opt-in.
- Deterministic safety: integrity, budgets, approval classification,
  promotion/rollback are plain code, unit-tested (Principle V).
- Single operator, single host, single concurrent goal in v1 (queue, don't
  parallelise — FR-009 is satisfied by serialisation).

**Scale/Scope**: One operator, one machine, goals measured in minutes, audit
log measured in MB/year. v1 is a vertical slice, not the full five-story
system; see Scope & deferrals.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | v1 design response | Status |
|---|---|---|---|
| I. Mission-Governed AI Operational Authority | Operator mission governs; defaults are defaults, not cages | Autonomy mode, budgets and policy live in a versioned policy file the AI may revise with audited justification; nothing in v1 hard-codes a policy the operator/AI cannot change | PASS |
| II. Reversibility and Verified Recovery (Default) | Changes reversible, proven before promotion | Recovery points (git tag + state snapshot, hash-verified) before any live config/code change; restore drill is part of the test suite, not an aspiration | PASS |
| III. Evidence-Driven, Need-Based Evolution (Default) | No speculative self-modification; no model admitted on published scores alone — host constraints + local shadow evaluation required | v1 ships **no** self-evolution; it ships the evidence substrate (audit, gap records as data) evolution will later consume. SC-007 holds trivially. Model admission at bootstrap requires the local **shadow-evaluation probe set** (Bootstrap step 4: structured-output, tool-call format, short coding task with deterministic check; results audited; failure → next preset), not published scores or a bare smoke test | PASS |
| IV. Lagged Repair Ratchet (Default) | Repair trails live system by ≥2 verified generations, slots preserved, qualification suite | v1 implements slots + preserved recovery points + deterministic recovery core, but **not** the full lag-2 ratchet/qualification suite — nothing self-modifies yet, so there is no ratchet to lag | **DEVIATION (documented, approved)** — see below |
| V. Deterministic Safety, AI Judgment (Default) | Safety in code, judgment in model | Probe, catalog validation, approval classifier, budgets, model lock, snapshot/rollback are deterministic and unit-tested; model does planning, coding, diagnosis | PASS |
| VI. Portable, Offline-First, No Lock-In (Default) | Probe-then-select from curated catalog; interchangeable backends; every ability maintains a pool of candidates with fallbacks | Catalog + deterministic validator; serving behind an adapter interface, no backend primary, ordered-preference selection (R-03); fully usable offline once models are cached. Per-ability candidate **pools** are not built in v1: one control model with preset-level fallback | **DEVIATION (documented, approved)** for pools — see below; rest PASS |
| VII. Stewardship, Legibility, Simplicity (Default) | Bounded resources, auditable, simplest mechanism | Download/disk/time/step budgets enforced in code; every generation a reviewable git diff; stdlib-first dependencies; license metadata in catalog records | PASS |

**Documented deviations** (constitution governance: deviations from
defaults documented with evidence, scope, and rollback/recovery impact;
operator-approved 2026-12-27 via the clarified v1 scope — bootstrap +
coding/terminal goals + audit/rollback basics, GUI and self-evolution
deferred):
- **Principle IV (lagged ratchet)**: scope = v1 only, until self-
  modification exists. Evidence: v1 has no generations of self-change to
  lag; slots, verified recovery points, drills, and the deterministic
  recovery core are built now. Rollback impact: none negative — rollback
  to verified points is fully implemented; what is missing is only the
  lag/qualification machinery for a threat (bad self-modification) v1
  cannot produce. Revisit when evolution lands (later feature).
- **Principle VI (per-ability pools)**: scope = v1 only. Evidence: 8 GiB
  VRAM admits one resident model; pools would be catalog fiction.
  Fallback exists at preset level (smaller model) and routing threshold
  is defined (data-model.md). Rollback impact: none. Revisit with
  multi-model/API pools.
No other violations. Complexity Tracking records these two deviations;
they are deferrals with rationale, not silent non-compliance.

**Post-design re-check (after Phase 1 artifacts)**: PASS with the two
documented deviations above, unchanged by design. The data model keeps
policy/autonomy as data (I), recovery points as first-class verified
entities (II, IV-seam), gap records without an evolution engine (III),
deterministic classifiers in contracts (V), catalog records with
license/digest/provenance (VI, VII). No new complexity was introduced by
the contracts; the CLI is the only external surface. Analyze remediation
(2026-12-27) added the shadow-evaluation admission gate (III), the
deterministic backend-selection algorithm (VI/R-03), normative classifier
rules (V/R-08), and the resume path (FR-019) without changing scope.
Terminology note: constitution "repair kernel" = this plan's "recovery
core"; constitution text is unchanged (amendment is the operator's call).

## Architecture (v1 vertical slice)

```
                        ┌────────────────────────────────────────────┐
  operator ── CLI ────► │ teli (typer)                               │
                        │  bootstrap | run | resume | status | audit │
                        │  stop | mode | rollback | doctor           │
                        └───────┬──────────────────────┬─────────────┘
                                │                      │
                     ┌──────────▼─────────┐   ┌────────▼───────────────┐
                     │ control loop       │   │ recovery core (Plane 0)│
                     │ plan→act→verify    │   │ snapshot/promote/      │
                     │ approval gate      │   │ rollback/safe-mode     │
                     │ budgets            │   │ integrity, kill switch │
                     └──┬───────┬──────┬──┘   └────────┬───────────────┘
                        │       │      │               │
                 ┌──────▼──┐ ┌──▼───┐ ┌▼────────┐  ┌───▼──────────────┐
                 │ serving │ │tools │ │verifier │  │ state/           │
                 │ adapter │ │shell │ │tests,   │  │ audit.jsonl      │
                 │ + model │ │edit  │ │checks   │  │ teli.db (SQLite) │
                 │ lock    │ │files │ │         │  │ artifacts/<hash> │
                 └──────┬──┘ └──────┘ └─────────┘  │ slots/ snapshots │
                        │                          └──────────────────┘
                 ┌──────▼───────────────┐   ┌────────────────────────┐
                 │ backend adapter (per preset)  │   │ catalog/ (in repo)     │
                 │ local model, 8 GiB   │   │ models, presets,       │
                 └──────────────────────┘   │ profiles, checksums    │
                                            └────────────────────────┘
  bootstrap: probe → host profile → deterministic catalog selection →
             validator → acquire/verify model → shadow evaluation → ready
             (any failure → next preset → safe-limited mode)
```

### Module layout

```text
pyproject.toml
catalog/
  manifest.json          # catalog version + per-file SHA-256 (all files below)
  models.json            # model records: digest, size, license, provenance
  presets.json           # named operating configurations per tier
  profiles.json          # hardware tiers / capability envelopes
  abilities.json         # capability registry data (incl. deferred gui/browser)
src/teli/
  cli.py                 # typer commands (FR-024 surface)
  config.py              # paths, policy file load/validate
  probe.py               # host probing → HostProfile (FR-001)
  catalog.py             # catalog load, checksum verify, selection
  bootstrap.py           # bootstrap state machine + fallback (FR-002/003)
  serving.py             # backend adapter interface + registry (no primary, R-03)
  serving_ollama.py      # Ollama adapter
  serving_llamacpp.py    # llama.cpp adapter (stub/fixture-tested until provisioned)
  serving_api.py         # remote-API adapter (opt-in only)
  serving_stub.py        # deterministic stub backend for tests (R-12)
  model_lock.py          # one-resident-model lock (FR-009)
  control.py             # goal → work units → plan/act/verify loop, queue, resume
  context.py             # context assembly, no embeddings (R-06)
  gaps.py                # gap detection + GapRecord persistence (data only)
  artifacts.py           # content-addressed artifact store
  approval.py            # deterministic action classifier + modes (FR-023)
  budgets.py             # download/disk/time/step limits (FR-021)
  tools/
    shell.py             # bounded subprocess execution
    files.py             # read/edit with diff capture
  verifier.py            # deterministic acceptance checks
  audit.py               # append-only JSONL writer/reader (FR-010)
  store.py               # SQLite state (goals, work units, artifacts)
  recovery.py            # Plane 0: snapshot/promote/rollback/safe-mode
  schemas.py             # pydantic envelopes (task/result/audit/...)
tests/
  unit/  integration/  golden/  fault/
state/                   # runtime only, gitignored (created by bootstrap)
```

State lives outside the code tree by default (`$XDG_STATE_HOME/teli` or
`--state-dir`), so generations of code and generations of state snapshot
independently. The repo checkout is the code generation; `state/` is never
committed.

### Bootstrap (User Story 1, FR-001…003, FR-020)

1. **Probe** (deterministic, read-only): GPU via `nvidia-smi` CSV query
   (name, VRAM total/used, compute cap, driver), RAM/swap from
   `/proc/meminfo`, CPU ISA from `lscpu` flags, disk free + rotational flag,
   OS/session, runtimes present (`ollama`, `llama-server`, `docker`,
   `python3`), network
   reachability with short timeout. Missing facts are recorded as unknown,
   never assumed OK. Output: `state/host-profile.json` (data-model.md).
2. **Select** (deterministic in v1 — departure from old-project, see
   research.md R-02): match host profile to a tier in `profiles.json`, walk
   that tier's preset fallback chain in `presets.json`, validate each
   candidate (license policy → model+KV ≤ usable VRAM − headroom → disk →
   runtime present → digest known). Backend selection per preset is the
   R-03 algorithm: walk the preset's ordered `eligible_backends[]`,
   eliminate by policy (`allow_api`/`allow_offload`) → availability →
   memory fit → required features, first survivor wins. First valid
   preset+backend wins; every rejected preset and backend candidate is
   recorded with its reason in `selection_trail[]` and audit. An explicit
   operator `--preset` that fails validation is a hard error (exit 2, no
   fallback — contracts/cli.md); the chain is for automatic selection.
   Reference-tier presets declare `[ollama]` only until llama.cpp is
   provisioned on the host (R-03); hybrid-offload presets declare
   `[llama.cpp]` and require it present.
3. **Acquire**: if the model is already in the selected backend's local store with the
   catalog digest, use it (zero-download path). Otherwise download with a
   budget cap, verify SHA-256/digest before first use (FR-020); unverified
   artifacts are never loaded. For llama.cpp presets this means the GGUF
   file: cache hit by digest, else budgeted download + SHA-256 verify,
   same rule as every backend.
4. **Shadow evaluation** (Principle III admission gate — a model is not
   admitted on published scores or a bare smoke test): load the model and
   run the fixed v1 probe set — (a) structured-output probe: respond to a
   schema-constrained prompt with valid JSON matching the schema;
   (b) tool-call probe: emit a well-formed typed action envelope for a
   canned task; (c) coding probe: fix a small seeded bug in a temp
   workspace, checked deterministically (seeded test passes). Measure
   load time / peak VRAM / tok/s; unload. All three probes must pass;
   results (pass/fail per probe, metrics, output artifact hashes) are
   audit-logged. Failure → next preset in the chain. All presets
   exhausted → **safe-limited mode**: CLI works, status/audit/doctor
   work, goal execution refuses with a clear report (FR-003). The golden
   suite (US2) is the deeper evaluation; this probe set is the admission
   minimum before the model ever serves a goal.
5. **Ready**: write operating configuration + recovery point `S0`, audit the
   whole selection trail.

### Goal execution (User Story 2 coding half, FR-004/005/007/008)

- `teli run "<goal>" [--cwd DIR] [--accept "<check>"]` creates a Goal,
  asks the control model to decompose it into bounded Work Units (each with
  acceptance criteria and a step/time budget), then executes serially:
  model proposes an action (shell command or file edit, typed envelope) →
  approval gate classifies it → tool executes bounded → verifier checks →
  result + evidence artifact recorded → next unit.
- Routing (FR-008) in v1 is deliberately thin: one control model from the
  operating configuration, with preset-level fallback (smaller model) if the
  control model fails readiness or fails verification `routing_fallback_threshold`
  (default 2) times consecutively (data-model.md Policy). The capability
  registry exists as data so later releases add pools without redesign.
- Verification is deterministic first: exit codes, operator-supplied
  acceptance command, test suites discovered in the target repo, file-state
  assertions. Model self-assessment is recorded but never counts as proof.
- Every goal ends in exactly one of: verified completion with evidence, or a
  failure report naming the blocking step (SC-002).

### Approval gate & autonomy modes (FR-023, FR-021)

Deterministic classifier (`approval.py`) labels every proposed action
`routine` / `destructive` / `irreversible` / `outward` per the normative
rules-v1 in contracts/task-result.md: shell payloads are tokenised and
split into compound segments (each classified, worst wins), paths are
resolved (symlinks/`..`) against the goal workspace, unknown executables
default to ask, and test/build runners are routine only inside the
workspace with no network flags (they execute workspace code — routine
because the goal implies running the operator's project, not because
they are inert). Classification is rule-based on the typed action
envelope, not model opinion — the model cannot talk its way past the
gate. Modes: `ask-always`, `ask-destructive` (default), `never-ask`. In
ask modes the CLI prompts with the exact action and its classification;
non-interactive runs queue the action and pause the goal (exit 4) rather
than guessing, and `teli resume` later re-presents the queued approval
for grant/deny (contracts/cli.md). Mode changes are operator commands or
audited AI policy revisions (Principle I). Budgets (steps, wall-clock,
download bytes, disk; defaults in data-model.md Policy) are enforced by
the same layer; overrides require justification text written to audit.
Policy (`state/policy.json`) is canonical for mode/allow-flags/budgets;
the operating configuration holds only the resolved snapshot.

### Model serving on 8 GiB (FR-009)

- One resident local model at a time, enforced by a file lock + registry
  (`model_lock.py`); acquire refuses a second distinct model.
- No backend is primary. Each catalog preset declares
  `eligible_backends[]` as an ordered preference list (Ollama, llama.cpp,
  vLLM, MLX, remote API); the validator eliminates candidates by policy →
  availability → memory fit → required features and picks the first
  survivor — deterministic, same inputs, same backend — recording every
  rejection in `selection_trail[]`/audit (research.md R-03). First
  adapters implemented: Ollama and llama.cpp (the latter stub/fixture-
  tested until `llama-server` is provisioned; reference-tier presets
  declare `[ollama]` only, hybrid-offload presets declare `[llama.cpp]`
  and require it present); vLLM/MLX/API implement the same adapter
  contract (`start/chat/stop/metrics`) as presets need them, with no
  control-loop changes (Principle VI, research.md R-03).
- Unload-after-goal semantics (e.g. Ollama `keep_alive=0`, llama.cpp server
  stop): unload after goal completion or idle
  timeout; wait for VRAM release before next acquire. Context size is set
  from the preset so weights + KV ≤ usable VRAM − 1 GiB headroom; on the
  reference host that means a ~6–7 GB Q4-class 8–9B model (e.g. the cached
  `qwen3.5:9b`) with modest context. 30B-class hybrid offload presets exist
  in the catalog as an opt-in for hosts whose probed RAM headroom passes
  the validator (at least 8 GiB spare after CPU-resident weights + KV);
  they are never selected on the 22 GiB/no-swap reference host
  (research.md R-04).
- Remote API backend exists only behind explicit `--allow-api` / policy
  opt-in, with the same envelope contract.

### Audit (FR-010, SC-005)

Append-only `audit.jsonl`, one JSON object per line: `ts`, `seq`, `actor`
(operator/control/recovery/system), `event`, `goal_id`/`work_unit_id`,
`evidence` (artifact hashes), `outcome`, `prev_hash` (hash chain so tampering
or truncation is detectable). Material events fsync (enumerated in
data-model.md AuditEvent). `teli audit` renders
human-readable history; SQLite indexes it for queries but is rebuildable.

### Recovery core — Plane 0 (User Story 3 basics, FR-011/013/017)

Deterministic, no model calls, importable and runnable even if the control
plane is broken (`teli doctor`, `teli rollback` work in safe-limited mode):
- **Recovery point** = git tag on code/config + snapshot directory of state
  (config, policy, catalog version, DB checkpoint) with a hash manifest;
  verified by re-hashing before it counts (FR-011, SC-003).
- **Promote** = atomic pointer swap (`state/current` symlink) + controlled
  restart; **rollback** = same operation in reverse to the last verified
  point; **safe mode** = CLI + audit + doctor only, goal execution disabled.
- Heartbeat file from control loop; stale heartbeat + failed health check →
  recovery core offers/enters safe mode and audit-logs the incident (FR-013).
- v1 isolation is filesystem-level (recovery state not writable by tool
  actions; approval gate treats `state/` and `catalog/` as destructive
  targets). Separate-OS-user isolation and the lagged ratchet are deferred
  (research.md R-07) — there is no self-modification in v1 to ratchet
  against.
- **Rollback scope**: Teli's own repo checkout + state directory only,
  never a goal workspace. A dirty Teli working tree makes rollback refuse
  (exit 2, dirty paths listed) instead of discarding operator work.

### Cross-process mechanics (stop / status / queue / resume)

`run` executes in the foreground; `status`, `stop`, `audit`, `mode` are
separate CLI invocations sharing `state/teli.db` (SQLite WAL) + audit.
The goal queue is persisted in SQLite (`Goal.status = queued`), so queued
work survives process exit. `teli stop` sets `Goal.stop_requested` in the
DB and, if `state/run.pid` names a live process, signals it as a latency
optimisation only; the control loop polls the flag between actions and
before each model turn and stops cleanly (current action finishes or is
killed per budget rules). `status` reads DB + heartbeat file, never the
model. A goal paused on a queued approval persists its queued `Action`
(`approval = queued`); `teli resume [GOAL_ID]` reconstructs state from
SQLite + audit after the original process has exited, re-presents the
queued approval for grant/deny, and continues the loop in the foreground
(contracts/cli.md).

### Testing strategy

| Layer | What | Gate |
|---|---|---|
| Unit | probe parsers (fixture outputs), catalog validator, approval classifier, budgets, audit hash chain, model lock, snapshot verify | every commit |
| Integration | bootstrap on reference host (zero-download + simulated missing model), goal loop against a stub model backend, CLI contract tests | every commit (stub), nightly/manual (real model) |
| Golden tasks | curated coding tasks in throwaway repos with deterministic acceptance (tests pass, file diffs match criteria); pass rate tracked per model/preset | preset/model changes |
| Fault injection | corrupt snapshot hash, kill control mid-goal, unavailable model, full disk budget, malformed catalog | recovery changes |
| Drills | restore-from-recovery-point on cloned state; safe-mode entry/exit | release |

Success criteria mapping (v1 measurement proxies defined in spec.md):
SC-001 reference-host bootstrap + ≥20 simulated host profiles;
SC-002 golden suite ≥20 tasks, ≥90% verified-or-named-failure outcome
accounting; SC-003 promotion audit check; SC-004 ≥20 injected failures
(≥10 pre-/≥10 post-promotion) in drills; SC-005 audit trace query;
SC-006 not-applicable in v1, SC-007 by construction (no promoted
improvements / no self-modification in v1 — recorded as such, not
silently dropped). Full statistical forms remain the feature targets.

## Scope & deferrals (explicit)

In v1: bootstrap + selection + fallback, coding/terminal goals, CLI, audit,
approval modes, budgets, recovery points/rollback/safe mode, golden suite.

Deferred, with seams kept: GUI/browser computer-use (FR-006 — capability
registry entry only), self-evolution + scout + gap-driven promotion
(FR-014…016 — gap records stored, no engine), lagged repair ratchet +
qualification suite (Principle IV full form), embeddings/retrieval index
(file search + bounded context instead), MCP server, multi-model pools,
macOS/Windows/CPU-only profiles, web/messaging
interfaces. Each deferral is a later Spec Kit feature, not a TODO comment.

## Project Structure

### Documentation (this feature)

```text
specs/001-self-evolving-agent-system/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── cli.md           # CLI command contract
│   └── task-result.md   # task/result/action envelope contract
└── tasks.md             # Phase 2 output (/speckit-tasks - NOT created here)
```

### Source Code (repository root)

```text
pyproject.toml
catalog/                 # models/presets/profiles/abilities.json + manifest.json
src/teli/                # package per module layout above
tests/{unit,integration,golden,fault}/
old-project/             # prior art, read-only reference
specs/                   # Spec Kit artifacts
```

**Structure Decision**: Single Python package, src layout, catalog as data in
repo, runtime state outside the repo. Matches old-project's layout in spirit
(kernel/core/tools) but flattened into one package — v1 does not need
plane-separated directory trees to enforce a boundary that is currently
conventional; the recovery core is a module with no imports from control.

## Complexity Tracking

Two documented, operator-approved deviations from constitution defaults
(see Constitution Check for evidence/scope/rollback impact): Principle IV
lagged ratchet and Principle VI per-ability pools, both deferred until
self-modification / multi-model capacity exists. No other violations.
