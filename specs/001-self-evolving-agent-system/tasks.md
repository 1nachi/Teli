---

description: "Task list for Teli v1 implementation"
---

# Tasks: Self-Evolving Computer-Use Agent System (v1)

**Input**: Design documents from `/specs/001-self-evolving-agent-system/`

**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/cli.md, contracts/task-result.md, quickstart.md, constitution v1.0.0

**Tests**: Included — plan.md (Testing strategy, R-12) and quickstart.md explicitly require unit, integration (stub backend), golden-task, fault-injection, and recovery-drill suites. Write each story's tests first and verify they fail before implementing that story.

**Organization**: Tasks are grouped by user story. v1 scope is the clarified slice (2026-12-27): US1 bootstrap, US2 coding/terminal half, US3 recovery basics, US4 gap records as data only, US5 visibility/control basics. GUI/browser computer-use (FR-006) and self-evolution (FR-016, evolution half of FR-012/FR-014) are deferred — see "Deferred requirements" below; do not build them.

**Binding design constraints** (plan.md / research.md): Python 3.11+ with `uv`, src layout, stdlib-first (runtime deps only `pydantic`, `httpx`, `typer`, `rich`); deterministic bootstrap, no init model (R-02); **no serving backend is primary** — each preset declares `eligible_backends[]` as an ordered preference list and the validator eliminates by policy → availability → memory fit → required features, first survivor wins (R-03); Ollama and llama.cpp adapters first (reference-tier presets declare `[ollama]` only until llama.cpp is provisioned), vLLM/MLX/API implement the same contract as needed; hybrid offload is an optional validator-gated preset, never default, never selected on the 22 GiB/no-swap reference host (R-04); local-first models, remote API only on explicit opt-in; autonomy modes switchable, default `ask-destructive` (FR-023); CLI only (FR-024); hash-chained JSONL audit + SQLite state (R-05); no embeddings index (R-06); recovery core scoped down, no ratchet yet (R-07).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US5); Setup, Foundational, and Polish tasks carry no story label
- Every task names exact file paths. Field constraints are cited as `data-model.md` `Entity.field` rather than restated; data-model.md is canonical for those constraints.

## Path Conventions

Single project: `src/teli/`, `catalog/`, `tests/{unit,integration,golden,fault}/` at repository root, per plan.md module layout. Runtime state lives outside the repo (`$XDG_STATE_HOME/teli` or `--state-dir`); never commit `state/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and tooling

- [ ] T001 Create `pyproject.toml` (Python >=3.11, `uv`, src layout, runtime deps `pydantic`/`httpx`/`typer`/`rich`, dev dep `pytest`, console script `teli = teli.cli:app`) and package skeleton `src/teli/__init__.py`, `src/teli/tools/__init__.py`
- [ ] T002 Create test tree `tests/unit/__init__.py`, `tests/integration/__init__.py`, `tests/golden/__init__.py`, `tests/fault/__init__.py` and pytest config (markers: `golden`/`real_model` excluded by default) in `pyproject.toml` (not `[P]`: edits the `pyproject.toml` T001 creates — sequence after T001)
- [ ] T003 [P] Add `.gitignore` entries for runtime state and caches (`state/`, `__pycache__/`, `.pytest_cache/`, model weights) in `.gitignore`
- [ ] T004 [P] Create catalog directory with empty-but-valid `catalog/models.json`, `catalog/presets.json`, `catalog/profiles.json`, `catalog/abilities.json`, `catalog/backends.json` (data-model.md `BackendRecord`: provides-features + supported version range), `catalog/probes.json` (data-model.md `ProbeSet`: versioned shadow-evaluation probe set), and `catalog/manifest.json` covering **all** catalog files incl. `abilities.json`, `backends.json`, `probes.json` with per-file SHA-256 (structure per data-model.md `Manifest`, `ModelRecord`, `Preset`, `Profile/Tier`, `Capability`)
- [ ] T005 Verify `uv sync` succeeds and `uv run teli --help` exits 0 against the skeleton in `src/teli/cli.py` (stub app only; real commands land in later phases)

**Checkpoint**: Repo builds, test runner works, catalog files exist.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schemas, state, audit, policy, budgets, approval classifier, serving contract — everything every story depends on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Tests for Foundational

> Write first, verify they fail, then implement.

- [ ] T006 [P] Unit tests for envelope validation (task/action/result, model-supplied classification ignored) in `tests/unit/test_schemas.py`
- [ ] T007 [P] Unit tests for audit hash chain (append, verify, tamper/truncation detection, seq monotonicity; torn-tail recovery: partial last line truncated under flock, `audit.tail_truncated` audited, chain continues from last valid record; corrupt non-tail line = hard error) in `tests/unit/test_audit.py`
- [ ] T008 [P] Unit tests for approval classifier rules-v1, allowed-option lists, mode×classification table, and autonomy modes in `tests/unit/test_approval.py`, including **all** adversarial cases normative in contracts/task-result.md: `curl … | sh`; `pytest -p evil`, `make -f /outside/Makefile`, `npm test --prefix /outside`, `cargo test --manifest-path` outside, bare `uv run pytest` (outward) vs `uv run --offline --no-sync pytest` (routine); `find -exec/-fprintf/-delete`; `git log --output=`, `git diff --ext-diff/--textconv`, `git branch -D`; compound `make test && rm -rf …`; redirects `>`, `2>`, `&>`, `<>`, `>|` to `../escape`; symlink escape; `PATH=`/`GIT_SSH_COMMAND=`/`LD_PRELOAD=`/`NODE_OPTIONS=` env tricks; `python -c '…'`; `git push --force`; `echo hi; sudo true`; `$(curl …)`; `${…}`/arithmetic/brace expansion, loops, function definitions, `time ls` (all ask); quoted operators stay one routine segment; unknown/unparseable asks; env additions `MAKEFLAGS`/`CC`/`CXX`/`LD`/`AR`/`DOCKER_HOST`/`SSH_AUTH_SOCK`/`OPENSSL_CONF`/`PERL5LIB`/`RUBYLIB`/`GEM_HOME`/`npm_config_*`; executable resolution (workspace `PATH` shim asks, `/usr/bin/git status` routine, absolute path elsewhere asks); `git checkout -- <path>`/`git stash` push/pop/apply destructive vs `git stash list`/`show` routine; `rg --pre`/`--pre-glob`, symlink-follow escape (`rg -L`, `grep -R` outside), `diff -O`/`--open-files-in-pager`, enumerated `wc`/`stat`/`file`/`diff`/`grep`/`rg` options; friction cases staying routine (`ls -la`, `head -n5`, `cd`/`mkdir`/`touch`/`cp`/`mv` inside workspace, `echo`/`printf`, `2>&1`/`1>&2`); and with workspace = Teli's own repo, edits to `src/teli/approval.py`, `.specify/memory/constitution.md`, `.git/hooks/pre-commit`, `catalog/presets.json`, `specs/…/spec.md`, `.agents/…`, `tests/…`, `uv.lock` are destructive (SC-007 guardrail form, trusted-workspace model)
- [ ] T009 [P] Unit tests for budget enforcement (steps, wall-clock, download, disk, shell seconds; override requires justification) in `tests/unit/test_budgets.py`

### Implementation for Foundational

- [ ] T010 Implement pydantic envelopes in `src/teli/schemas.py`: task, action, and result envelopes per contracts/task-result.md, plus records citing data-model.md `HostProfile.schema_version`, `HostProfile.host_id`, `HostProfile.unknowns[]`, `OperatingConfiguration.allow_api`, `OperatingConfiguration.allow_offload`, `Policy.autonomy_mode`, `Policy.allow_offload`, `Goal.status`, `WorkUnit.status`, `WorkUnit.capability`, `Action.kind`, `Action.classification`, `Action.approval`, `Capability.status`, `Artifact.kind`, `AuditEvent.actor`, `RecoveryPoint.verified`, `GapRecord.status` — constrained values exactly as defined there
- [ ] T011 Implement state-dir resolution and policy load/validate in `src/teli/config.py` (data-model.md `Policy.autonomy_mode`, `Policy.allow_api`, `Policy.allow_offload`, `Policy.license_policy`, `Policy.budgets` incl. per-work-unit caps and `gap_failure_threshold`/`routing_fallback_threshold`; settable keys exactly the closed enumeration with types/bounds in data-model.md Policy (seven `budgets.*` incl. `max_state_bytes`/`shell_timeout_seconds`, both `license_policy.*` bools, thresholds); defaults exactly as data-model.md Policy: `ask-destructive`, `allow_api=false`, `allow_offload=false`, license/budget/threshold defaults; Policy is canonical and overrides `Preset.budgets`, OperatingConfiguration holds only the resolved snapshot with effective-value sources; one-run flag overrides (`--allow-api`/`--allow-offload`/`--mode`) never persist)
- [ ] T012 Implement append-only hash-chained audit writer/reader in `src/teli/audit.py` (data-model.md `AuditEvent.seq`, `AuditEvent.prev_hash`, `AuditEvent.hash`, `AuditEvent.evidence[]`; **flock protocol**: exclusive `flock` on `<state-dir>/audit.lock` around read-tail + append + fsync-if-material, so concurrent CLI invocations cannot race `seq`/`prev_hash`; fsync on the material-event list incl. `bootstrap.shadow_evaluation`, `goal.paused`, `goal.interrupted`, `audit.tail_truncated`; torn-tail truncation on open under the flock per data-model.md AuditEvent; FR-010) with concurrent-append test (parallel writers, chain verifies, seq strictly increasing) in `tests/unit/test_audit.py`
- [ ] T013 Implement SQLite store (WAL) in `src/teli/store.py` with tables for data-model.md `Goal`, `WorkUnit`, `Action`, `Artifact`, `RecoveryPoint`, `GapRecord`; terminal `Goal.status` values immutable, retry creates a new goal linked by data-model.md `Goal.retry_of`; `Goal.mode_override`, `Goal.pause_requested`, `Goal.pause_reason`, `Goal.blocked_reason`, `Goal.queued_action_id`, `Goal.queued_at`/`Goal.seq`, `Goal.effective_allow_api`/`Goal.effective_allow_offload`, and claim ownership `Goal.claim_owner_pid`/`Goal.claim_owner_start_time`/`Goal.claim_heartbeat_at` persisted; single-active-goal claim transaction (`BEGIN IMMEDIATE` check-and-transition, FIFO by (`queued_at`,`seq`) enforced in-transaction, stale-claim reclaim: dead owner or heartbeat > 120 s → `blocked`/`interrupted` audited, claim proceeds) used by run/resume/queue pickup
- [ ] T014 [P] Implement content-addressed artifact store in `src/teli/artifacts.py` (data-model.md `Artifact.hash`, `Artifact.path`; immutable, SHA-256 addressed) — `[P]` vs T015 only (different files); both wait on T010 schemas
- [ ] T015 [P] Implement budget enforcement in `src/teli/budgets.py` (data-model.md `Policy.budgets` fields; enforced before execution, overrides audit-logged with justification; FR-021) — `[P]` vs T014 only; waits on T010/T011 policy shape
- [ ] T016 Implement deterministic approval classifier + mode logic in `src/teli/approval.py` (normative rules-v1 per contracts/task-result.md: enumerated shell grammar only — anything outside asks; compound segments worst-wins; **allowed-option lists** per routine tool, unlisted option asks; all redirect forms by resolved target; closed execution-altering env list by name/prefix (incl. `MAKEFLAGS`/`CC`/`CXX`/`LD`/`AR`/`DOCKER_HOST`/`SSH_AUTH_SOCK`/`OPENSSL_CONF`/`PERL5LIB`/`RUBYLIB`/`GEM_HOME`/`npm_config_*`); executable resolution (system paths `/usr/bin`/`/bin`/`/usr/local/bin` or explicit-relative workspace script only; workspace `PATH` shim asks); bundled/attached short-flag parsing; enumerated `grep`/`rg`/`wc`/`stat`/`file`/`diff` options; `git checkout -- <path>`/stash push-pop-apply destructive, stash list/show routine; routine `cd`/`mkdir`/`touch`/`cp`/`mv` inside workspace, `echo`/`printf`, fd-dup redirects; resolve paths/symlinks against workspace; **writes to Teli's own checkout (`src/`, `specs/`, `.specify/`, `.agents/`, `.git/`, `catalog/`, `tests/`, `state/`, `pyproject.toml`, `uv.lock` and other lockfiles) or state dir destructive regardless of workspace** (guardrail under the trusted-workspace model, not containment); `policy_revise` destructive + autonomy-mode-less-asking hard rule; unknown/unparseable asks; mode×classification table incl. re-classification of queued actions at resume; data-model.md `Action.classification`, `Action.approval`; modes `ask-always`/`ask-destructive`/`never-ask`, default `ask-destructive`; FR-023, R-08)
- [ ] T017 Implement serving adapter contract in `src/teli/serving.py` (`start/chat/stop/metrics` per contracts/task-result.md; backend-neutral registry, **no primary backend**, R-03) plus a deterministic stub backend in `src/teli/serving_stub.py` for tests (R-12)
- [ ] T018 Implement one-resident-model lock in `src/teli/model_lock.py` (file lock + registry; second distinct local model refused; FR-009, R-09)
- [ ] T019 Implement CLI skeleton with global options (`--state-dir`, `--json`, `--quiet`) and exit-code contract (0/1/2/3/4) in `src/teli/cli.py` per contracts/cli.md; commands stubbed to exit 2 until their story lands

**Checkpoint**: Foundation ready — schemas validate, audit chain verifies, classifier and budgets pass unit tests, stub backend answers. User stories can now begin.

---

## Phase 3: User Story 1 - Bootstrap and Operate on a New Host (Priority: P1) 🎯 MVP part 1

**Goal**: `teli bootstrap` probes the host, deterministically selects a compatible operating configuration from the checksummed catalog, acquires/verifies the model, shadow-evaluates it (probe set), and reaches `ready` — or falls back preset by preset into safe-limited mode with audited reasons (FR-001, FR-002, FR-003, FR-020).

**Independent Test**: quickstart.md Scenario 1 (zero-download bootstrap `--offline` on the reference host reaches `ready` ≤2 min, recovery point `S0` written) and Scenario 2 (unsatisfiable preset falls back / safe-limited, `run` refuses with exit 3, no partial config). Spec US1 acceptance scenarios 1–3.

### Tests for User Story 1

- [ ] T020 [P] [US1] Unit tests for probe parsers against fixture outputs (nvidia-smi CSV, /proc/meminfo, lscpu) including missing-tool unknowns in `tests/unit/test_probe.py` with fixtures in `tests/unit/fixtures/`
- [ ] T021 [P] [US1] Unit tests for catalog checksum verification (incl. `catalog/abilities.json`, `catalog/backends.json`, `catalog/probes.json` in manifest; `BackendRecord.provides_features[]`/`supported_version_range` drive availability/feature elimination; `Profile.preset_chain[]` is the sole chain) and preset/backend validator (license, VRAM+KV fit, disk, runtime, digest, offload RAM-headroom gate; `Preset.eligible_backends[]` authoritative ordered list intersected with `ModelRecord.runtime_requirements.eligible_backends[]`, elimination policy → availability (binary + daemon reachable + version range) → memory fit → required features (closed vocabulary, unknown feature fails validation), first survivor wins, deterministic repeat-selection, rejection reasons recorded) in `tests/unit/test_catalog.py`, **including the ≥20 simulated host-profile fixtures** (missing GPU, low VRAM/RAM, offline, missing/down runtimes, unsatisfiable presets) in `tests/unit/fixtures/profiles/` that the SC-001 proxy is measured against — each profile reaches `ready` or `safe-limited` with audited reasons
- [ ] T022 [P] [US1] Integration test: bootstrap against stub backend reaches ready and writes config + S0, incl. shadow-evaluation bounds (temp workspace, classifier-equivalent write confinement, per-probe timeout, deterministic decoding, one retry, `catalog/probes.json` probe-set version audited; no OS sandbox, network not OS-blocked — trusted-workspace model) in `tests/integration/test_bootstrap_stub.py`
- [ ] T023 [P] [US1] Integration test: bootstrap fallback chain and safe-limited entry (all presets rejected, reasons audited, exit 3); explicit invalid `--preset` — including model uncached under `--offline` — is hard error exit 2 with reasons, no fallback, no config written; **shadow-evaluation model failure advances to next preset, infrastructure failure retries the preset's next backend first**; in `tests/integration/test_bootstrap_fallback.py`

### Implementation for User Story 1

- [ ] T024 [US1] Implement host probing in `src/teli/probe.py` writing `state/host-profile.json` (data-model.md `HostProfile.gpu[]`, `HostProfile.memory`, `HostProfile.cpu`, `HostProfile.storage`, `HostProfile.os`, `HostProfile.runtimes` incl. `llama-server` presence/version, `HostProfile.network`, `HostProfile.unknowns[]`; unknown facts recorded, never assumed OK; FR-001)
- [ ] T025 [US1] Implement catalog load + manifest hash verification in `src/teli/catalog.py` (data-model.md `Manifest.files` covering models/presets/profiles/**abilities/backends/probes**.json, `BackendRecord.provides_features[]`, `BackendRecord.supported_version_range`, `ProbeSet.probe_set_version`, `ModelRecord.digest`, `ModelRecord.license`, `ModelRecord.provenance[]`, `ModelRecord.runtime_requirements`, `ModelRecord.runtime_requirements.eligible_backends[]`, `ModelRecord.runtime_requirements.cpu_ram_mib`; unverified catalog refused; FR-020, R-10)
- [ ] T026 [US1] Author real catalog content: reference tier + preset fallback chain (VRAM-resident 8–9B default preset using a cached model declaring `Preset.eligible_backends[]` = `[ollama]` only until llama.cpp provisioning exists, smaller fallback preset likewise, optional hybrid-offload preset with `Preset.offload` = hybrid declaring `[llama.cpp]` gated per R-04; data-model.md `Preset.eligible_backends[]`, `Preset.offload`, `ModelRecord.runtime_requirements.eligible_backends[]`, `ModelRecord.runtime_requirements.cpu_ram_mib`) in `catalog/profiles.json` (`Profile.preset_chain[]` sole chain definition), `catalog/presets.json`, `catalog/models.json`, `catalog/abilities.json`, `catalog/backends.json` (provides-features + supported version range per backend), `catalog/probes.json` (versioned shadow-evaluation probe set), then regenerate hashes for all catalog files in `catalog/manifest.json`
- [ ] T027 [US1] Implement deterministic preset/backend selection + validator in `src/teli/catalog.py` (tier match, fallback chain walk, license → VRAM+KV fit → disk → runtime → digest checks; backend by ordered-preference elimination over data-model.md `Preset.eligible_backends[]` (authoritative) intersected with `ModelRecord.runtime_requirements.eligible_backends[]` — policy (effective `allow_api`/`allow_offload` incl. one-run flag overrides, source recorded) → availability (binary + daemon + `BackendRecord.supported_version_range`) → memory fit → required features (closed vocabulary, required ⊆ `BackendRecord.provides_features[]`), first survivor wins, no primary, R-03; chain walked is `Profile.preset_chain[]` only; acquire/shadow infra failure retries next backend before next preset; `Preset.offload` hybrid admitted only with `--allow-offload`/`Policy.allow_offload` opt-in **and** ≥8 GiB RAM headroom after CPU-resident weights+KV, R-04; every rejected preset **and backend candidate** recorded with reason in `OperatingConfiguration.selection_trail[]` + audit; FR-002)
- [ ] T028 [P] [US1] Implement Ollama adapter in `src/teli/serving_ollama.py` (adapter contract from T017; model presence/digest check in local store, unload semantics, metrics; daemon rule: binary present + daemon down → adapter may start `ollama serve`, audited `backend.daemon_*`, stops only a daemon it started)
- [ ] T029 [P] [US1] Implement llama.cpp adapter in `src/teli/serving_llamacpp.py` (same contract; `llama-server` lifecycle, layer-split/KV options for offload presets, metrics; built and tested against stub/fixtures — reference-tier presets do not declare it until provisioning exists, hybrid-offload presets require it present, R-03)
- [ ] T030 [US1] Implement model acquire/verify in `src/teli/bootstrap.py` (zero-download path when digest already in selected backend's store; otherwise budgeted download + SHA-256 verification before first load — for llama.cpp presets the GGUF file by digest, cache hit or budgeted download, same rule; unverified artifacts never loaded; FR-020, FR-021)
- [ ] T031 [US1] Implement bootstrap state machine in `src/teli/bootstrap.py` (probe → select → acquire → **shadow evaluation** → ready; shadow-evaluation probe set per plan.md Bootstrap step 4 — versioned probe set in `catalog/probes.json` (manifest-checksummed), structured-output/tool-call/seeded-bug probes executed bounded (fresh temp workspace, per-probe timeout, classifier-equivalent write confinement; no OS sandbox in v1, network not OS-blocked, stated honestly), deterministic decoding (temperature 0/fixed seed where supported) with one retry per probe, all must pass, `bootstrap.shadow_evaluation` audit event with probe-set version/results/metrics/output hashes, Principle III admission gate; model failure advances preset chain, infra failure retries next backend; exhaustion enters safe-limited mode; writes `state/config.json` snapshot per data-model.md `OperatingConfiguration.preset_id`, `OperatingConfiguration.backend`, `OperatingConfiguration.allow_offload`, `OperatingConfiguration.selection_trail[]`; FR-003)
- [ ] T032 [US1] Implement minimal recovery-point creation used by bootstrap (S0: git tag + hash-manifested state snapshot + re-hash verification) in `src/teli/recovery.py` (data-model.md `RecoveryPoint.manifest_hash`, `RecoveryPoint.verified`; full rollback surface is US3)
- [ ] T033 [US1] Wire `teli bootstrap [--offline] [--preset ID] [--allow-offload] [--allow-api]` in `src/teli/cli.py` per contracts/cli.md (explicit invalid `--preset` incl. uncached model under `--offline` = hard error exit 2 with reasons, no fallback/config; allow-flags are one-run overrides, never persisted; refuses exit 2 while a goal is active; recovery-point (S0) creation failure aborts before config write, exit 1, audited; exit 0 ready / 3 safe-limited / 1 hard failure; FR-024)
- [ ] T034 [US1] Wire `teli status` (readiness, active configuration, model residency, autonomy mode, last recovery point; works without a loaded model) in `src/teli/cli.py`

**Checkpoint**: US1 independently testable — quickstart Scenarios 1–2 pass on the reference host; bootstrap timing + simulated-profile results recorded against SC-001 proxy (≥20 profiles, spec.md).

---

## Phase 4: User Story 2 - Complete Coding/Terminal Goals (Priority: P1) 🎯 MVP part 2

**Goal**: `teli run "<goal>"` decomposes a goal into bounded work units and executes them serially (plan → typed action → approval gate → bounded tool → deterministic verification), ending in verified completion with evidence or a failure report naming the blocking step (FR-004, FR-005, FR-007, FR-008, FR-009). Desktop/browser half of US2 is deferred (FR-006).

**Independent Test**: quickstart.md Scenario 3 (failing-test repo, `--accept "pytest -q"`, exit 0 only if acceptance passes, evidence artifacts cited) and Scenario 4 approval-gate behaviour. Spec US2 acceptance scenarios 1 and 3 (scenario 2 is the deferred GUI half).

### Tests for User Story 2

- [ ] T035 [P] [US2] Contract tests for task/action/result envelopes against contracts/task-result.md in `tests/unit/test_envelopes_contract.py`
- [ ] T036 [P] [US2] Unit tests for bounded shell tool (timeout, output truncation, cwd confinement reporting) in `tests/unit/test_tools_shell.py`
- [ ] T037 [P] [US2] Unit tests for file tool (atomic diff apply, pre-image hash check, diff capture as artifact) in `tests/unit/test_tools_files.py`
- [ ] T038 [US2] Integration test: full goal loop against stub backend (decompose → act → verify → verified result with evidence) in `tests/integration/test_goal_loop_stub.py`
- [ ] T039 [US2] Integration test: goal failure path names blocking step, never upgrades failed check on model opinion, in `tests/integration/test_goal_failure_stub.py`

### Implementation for User Story 2

- [ ] T040 [P] [US2] Implement bounded shell execution tool in `src/teli/tools/shell.py` (timeout from budget, captured stdout/stderr as artifact, exit code in result; runs as the operator's OS user with no sandbox — trusted-workspace model, plan.md; sandboxing deferred hardening)
- [ ] T041 [P] [US2] Implement file read/edit tool in `src/teli/tools/files.py` (unified-diff apply, atomic, pre-image hash verified, diff stored as artifact; edits outside goal workspace surface to classifier as destructive)
- [ ] T042 [US2] Implement deterministic verifier in `src/teli/verifier.py` (acceptance kinds: command exit, file assertion, schema validation; model self-assessment recorded, never proof)
- [ ] T043 [US2] Implement capability registry as data (coding, terminal, verification active; gui/browser `status: deferred`) in `catalog/abilities.json` and routing/fallback lookup in `src/teli/control.py` (data-model.md `Capability.status` — gui/browser `deferred`, `Capability.providers[]`, `Capability.acceptance`; `abilities.json` manifest-checksummed per T004/T025; routing fallback after `Policy.routing_fallback_threshold` consecutive verification failures; FR-008)
- [ ] T044 [US2] Implement goal intake + decomposition in `src/teli/control.py` (Goal + bounded WorkUnits with acceptance criteria and budgets persisted via `src/teli/store.py`; data-model.md `Goal.acceptance`, `WorkUnit.acceptance_criteria`, `WorkUnit.budget` = min(remaining goal budget, per-work-unit cap) per data-model.md Policy precedence, `WorkUnit.depends_on[]` linear in v1; FR-004, FR-007)
- [ ] T045 [US2] Implement serial plan→act→verify execution loop in `src/teli/control.py` (one action per model turn, approval gate T016 before every tool call, budgets T015 enforced, model lock T018 held, heartbeat file updated, every step audit-logged with evidence refs; FR-005, FR-009, FR-010)
- [ ] T046 [US2] Implement result accounting in `src/teli/control.py` (exactly one terminal outcome per goal: verified with evidence, or failure report naming blocking step; data-model.md `Goal.outcome_summary`, `Goal.evidence_refs[]`; SC-002)
- [ ] T047 [US2] Implement context assembly without embeddings (bounded file reads, ripgrep-style search with stdlib fallback, explicit artifact refs) in `src/teli/context.py` (R-06)
- [ ] T048 [US2] Wire `teli run "<goal>" [--cwd DIR] [--accept CMD] [--mode MODE] [--allow-api]` in `src/teli/cli.py` per contracts/cli.md (inline approval prompts in ask modes; second concurrent `run` persists goal `queued` and blocks foreground until its turn under the single-active claim — no queued exit code; FIFO pickup of orphaned queued goals (effective allow-flags/mode persisted on Goal at submission); non-interactive approval need pauses goal with exit 4; safe-limited refusal exit 3; `--mode`/`--allow-api` one-run overrides, `--allow-api` only if bootstrapped preset declares API eligible else exit 2, no silent preset switch; FR-023, FR-024)
- [ ] T049 [US2] Implement remote-API adapter behind explicit opt-in in `src/teli/serving_api.py` (same adapter contract; reachable only when effective `allow_api` (persisted `Policy.allow_api` via `teli policy set`, or one-run `--allow-api` on bootstrap/run) is set **and** the selected/bootstrapped preset declares an API backend eligible (else exit 2 on `run`, no silent preset switch), audited with source; local-first default preserved)
- [ ] T050 [US2] Golden-task suite: ≥20 curated coding tasks in throwaway repos with deterministic acceptance, pass-rate reporting per preset/model, SC-002 outcome accounting (≥90% verified-or-named-failure, spec.md proxy), in `tests/golden/test_golden_coding.py` with task fixtures in `tests/golden/fixtures/`

**Checkpoint**: MVP complete — bootstrap (US1) + one real coding goal end-to-end with evidence (US2) on the reference host. Stop and validate before continuing.

---

## Phase 5: User Story 3 - Recover Safely from Bad Changes (Priority: P2)

**Goal**: Verified recovery points before live changes, atomic promote/rollback, safe mode, and a deterministic `doctor` that works when the control plane is broken (FR-011, FR-013, FR-017; FR-012 in its v1 form: pre-promotion shadow-evaluation/acceptance checks — full isolated evaluation of self-changes is deferred with evolution).

**Independent Test**: quickstart.md Scenario 5 (corrupt state → `doctor` names it → `rollback` restores last verified point → status ready; unverified point listed but refused). Spec US3 acceptance scenarios 1 and 3 in v1 form; scenario 2 covered by heartbeat/safe-mode fault tests.

### Tests for User Story 3

- [ ] T051 [P] [US3] Unit tests for snapshot manifest hashing, verification, and unverified-point refusal in `tests/unit/test_recovery.py`
- [ ] T052 [US3] Fault-injection tests: corrupt snapshot hash, corrupt config, malformed catalog, unavailable model — live system unchanged, incident audited — in `tests/fault/test_fault_injection.py`
- [ ] T053 [US3] Recovery drill test on cloned state directory (restore from recovery point, safe-mode entry/exit; ≥20 injected failures, ≥10 pre-/≥10 post-promotion, post-promotion restore rate ≥95% for any n≥10 with no rounding favour, SC-004 proxy in spec.md) in `tests/fault/test_recovery_drill.py`
- [ ] T054 [US3] Fault test: kill control process mid-goal → next `run`/`resume` reclaims the stale claim (goal `blocked`/`interrupted`, audited, queue proceeds; resume retry/replan/abandon force-release), plus stale heartbeat triggers safe-mode offer and audit record, in `tests/fault/test_heartbeat.py`

### Implementation for User Story 3

- [ ] T055 [US3] Complete recovery core in `src/teli/recovery.py`: recovery-point create/list/verify, atomic promote via `state/current` symlink swap, rollback as same operation in reverse, safe-mode flag (data-model.md `RecoveryPoint.git_tag`, `RecoveryPoint.state_snapshot_path`, `RecoveryPoint.verified`; imports nothing from control, R-07; FR-011, FR-017)
- [ ] T056 [US3] Enforce recovery-point-before-change: config/policy/catalog-affecting changes in `src/teli/bootstrap.py` and `src/teli/config.py` create + verify a recovery point and record acceptance-check result before promotion (SC-003); recovery-point creation failure aborts the operation before any change, exit 1, audited
- [ ] T057 [US3] Implement health checks + heartbeat watchdog in `src/teli/recovery.py` (audit-chain integrity, snapshot verification, catalog hashes, disk/budget headroom, backend reachability, stale heartbeat → safe mode + audited incident; FR-013)
- [ ] T058 [US3] Wire `teli rollback [--to POINT] [--list]` and `teli doctor` in `src/teli/cli.py` per contracts/cli.md (both work in safe-limited mode, never require the control model; rollback acts on Teli's own checkout + state only, refuses exit 2 on dirty Teli tree listing paths and exit 2 while a goal is active (message names it; `--list` exempt), never touches goal workspaces; doctor exit 1 names each problem with remedy)
- [ ] T059 [US3] Filesystem guardrail basics (trusted-workspace model — guardrail, not containment; sandboxing/separate-OS-user deferred hardening): approval classifier treats writes to Teli's own checkout (`src/`, `specs/`, `.specify/`, `.agents/`, `.git/`, `catalog/`, `tests/`, `state/`, `pyproject.toml`, `uv.lock` and other lockfiles) and the resolved state directory as destructive **regardless of goal workspace** (incl. workspace = Teli repo; SC-007 guardrail form), in `src/teli/approval.py` with tests in `tests/unit/test_approval.py` (R-07)

**Checkpoint**: US3 independently testable — quickstart Scenario 5 and fault/drill suites pass; SC-003/SC-004 evidence recorded.

---

## Phase 6: User Story 4 - Improve Only When Evidence Shows a Gap (Priority: P3, data-only in v1)

**Goal**: v1 ships the evidence substrate only: verified capability gaps are detected and recorded as GapRecords; **no** evolution engine, scout, candidate evaluation, or promotion (FR-014/FR-015 in data form; FR-016 deferred). SC-007 v1 form: zero speculative self-modification mechanism; direct Teli-checkout writes destructive-classified (trusted-workspace guardrail, not containment).

**Independent Test**: Submit an unsupported-capability goal (e.g. a desktop/GUI task) and a repeatedly-failing goal against the stub backend; confirm GapRecords are created with evidence refs and acceptance criteria, and that no live behaviour changes. Spec US4 scenario 3 (no gap → no self-modification) is asserted in tests in that guardrail form.

### Tests for User Story 4

- [ ] T060 [P] [US4] Unit tests for gap detection triggers (unsupported capability records immediately; repeated verification failure at `Policy.gap_failure_threshold` default 3; below-threshold failure and model opinion do **not** create gaps) in `tests/unit/test_gaps.py`
- [ ] T061 [US4] Integration test: unsupported GUI goal records a gap, returns clear failure report, changes nothing live, in `tests/integration/test_gap_recording.py`

### Implementation for User Story 4

- [ ] T062 [US4] Implement gap detection + GapRecord persistence in `src/teli/gaps.py` (data-model.md `GapRecord.evidence[]`, `GapRecord.needed`, `GapRecord.existed`, `GapRecord.why_failed`, `GapRecord.acceptance_criteria`, `GapRecord.status`; evidence = audit seqs/artifact hashes only; FR-014, FR-015)
- [ ] T063 [US4] Hook gap recording into goal failure paths in `src/teli/control.py` (unsupported capability from registry T043 immediate; repeated verification failure at data-model.md `Policy.gap_failure_threshold`; audit event `gap.recorded`)
- [ ] T064 [US4] Surface open gap records in `teli status` output in `src/teli/cli.py` (count + capability; read-only, no evolution actions offered)

**Checkpoint**: US4 v1 form independently testable — gaps recorded with evidence, nothing self-modifies.

---

## Phase 7: User Story 5 - Preserve Operator Visibility and Control (Priority: P3)

**Goal**: Operator can inspect status/history/decisions, pause/stop work safely, resume queued/paused/blocked goals (incl. queued approvals after process exit, re-classified at resume), switch autonomy mode and persisted policy, with every material change audit-traced (FR-018, FR-019, FR-010/SC-005, FR-023 surface).

**Independent Test**: quickstart.md Scenario 6 (long goal in background → `status` shows active work unit → `stop` halts safely, goal `stopped` → `audit --goal` reconstructs decisions/evidence/interruption) and Scenario 4 mode switching. Spec US5 acceptance scenarios 1–3.

### Tests for User Story 5

- [ ] T065 [P] [US5] CLI contract tests for `status`/`audit`/`pause`/`stop`/`mode`/`policy`/`resume` (exit codes incl. resume 0/1/2/3/4, pause by state (queued→recorded 0, paused→no-op 0, blocked/terminal→2), stop/status/mode 0/2, policy 0/1/2, bootstrap/rollback active-goal interlock exit 2, `--json` shapes, safe-limited availability, resume with no ID lists queued/paused/blocked goals, explicit resume priority over FIFO, `policy set` closed-key validation + audit + recovery point + pre-bootstrap state creation, flag overrides never persist) in `tests/integration/test_cli_contract.py`
- [ ] T066 [US5] Integration test: stop during stub goal halts safely, marks goal stopped, audits interruption, in `tests/integration/test_stop.py`
- [ ] T067 [P] [US5] Audit-trace test: every material decision/change in a scripted run traces to an audit record with timestamp, actor, evidence, outcome (SC-005) in `tests/integration/test_audit_trace.py`

### Implementation for User Story 5

- [ ] T068 [US5] Implement goal queue + single-active claim in `src/teli/control.py` (serial execution; claim = SQLite `BEGIN IMMEDIATE` check-and-transition recording `claim_owner_pid`/`claim_owner_start_time`/`claim_heartbeat_at` (heartbeat refreshed ≥ every 30 s), stale-claim reclaim (dead owner or heartbeat > 120 s → `blocked`/`interrupted`, audited, claim proceeds), concurrent run/resume serialise, second invocation blocks foreground polling; queue persisted in SQLite per R-09 as crash recovery with FIFO pickup by (`queued_at`,`seq`) enforced in the claim transaction (younger cannot claim ahead; explicit `resume <id>` priority is the stated exception), effective allow-flags/mode persisted on Goal at submission; pidfile `<state-dir>/run.pid` = `{pid, process_start_time, goal_id}` with stale/pid-reuse check; status reflects queued/active/paused/blocked goals; FR-007, FR-009)
- [ ] T069 [US5] Implement safe pause/stop in `src/teli/control.py` (cross-process: `teli pause`/`teli stop` set data-model.md `Goal.pause_requested`/`Goal.stop_requested` in SQLite + SIGTERM to the pidfile-verified control process as latency optimisation only; loop polls flags between actions/before model turns, SIGTERM handled by finishing/killing current action per budget rules, never dying mid-write; pause → `paused` at step boundary with `Goal.pause_reason = operator`, foreground exits 4; pause on `queued` sets `pause_requested` honoured at claim (starts paused), on `paused` no-op exit 0, on `blocked` exit 2; stop → `stopped` terminal; both audit-logged with contracted exit codes; FR-019)
- [ ] T070 [US5] Wire `teli status [--goal ID]`, `teli audit [--goal ID] [--since TS] [--limit N]`, `teli pause [--goal ID]`, `teli stop [--goal ID]`, `teli mode [MODE]`, `teli policy [show|set KEY VALUE]` in `src/teli/cli.py` per contracts/cli.md (human + `--json`; mode/policy set validated against the closed policy enumeration, audit-logged with actor=operator, recovery point first (failure → abort, exit 1), applied at next step boundary during an active goal, pre-bootstrap `policy set` creates state+defaults with recovery point deferred to S0; stop/status/mode exit codes per contract; FR-018, FR-019, FR-023, FR-024)
- [ ] T071 [US5] Implement `teli resume [GOAL_ID]` in `src/teli/cli.py` + resume logic in `src/teli/control.py` per contracts/cli.md (no ID lists queued/paused/blocked goals; accepts queued/paused/blocked, explicit ID takes priority over FIFO queue (operator intent), `blocked`/`interrupted` re-presents retry/replan/abandon as force-release, blocks under single-active claim if another goal active; reconstruct state from SQLite + audit after original `run` process exit; **re-classify queued approval** against current workspace/policy/mode, show changes, grant afresh if classification rose, grant executes that exact action then loop continues, deny replans consuming goal step budget; blocked goal re-presents blocking step with retry/replan/abandon; operator-paused goal continues; non-interactive with approval/choice pending exits 4; exit 0/1/2/3/4 contract; `goal.resumed` audit event; depends on T048 pause path, T068, T070; FR-019, FR-023)
- [ ] T072 [US5] Implement audited policy/mode revision path in `src/teli/config.py` (`teli policy set KEY VALUE` / `teli mode` operator surface per contracts/cli.md, or AI revision as typed `policy_revise` action with justification text (destructive-classified: asks in ask modes, executes in `never-ask` with audit + recovery point; AI may never move `autonomy_mode` to a less-asking mode without operator approval in any mode); validated against the closed key enumeration with types/bounds (data-model.md Policy), unknown/invalid exit 2 nothing written; recovery point created first per T056 (failure aborts before change, exit 1, audited); during active goal applies at next step boundary; pre-bootstrap creates state dir + defaults, recovery point deferred to S0; one-run flags never write policy; Principle I, FR-021)

**Checkpoint**: US5 independently testable — quickstart Scenarios 4 and 6 pass incl. operator pause → process exit → `teli resume`, queued-approval re-classification, and FIFO queue pickup; SC-005 trace query green.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Reconciliation, docs, release validation

- [ ] T073 [P] Verify contracts/data-model still match the amended design (backend-neutral ordered-preference selection R-03, offload gate R-04, classifier rules-v1, resume contract, shadow-evaluation admission — reconciled in the analyze remediation pass): grep for stale wording (`Ollama (v1)`, `best fit`, `smoke test` as admission) across `specs/001-self-evolving-agent-system/` and fix only drift found — documentation-only
- [ ] T074 [P] Write operator README (install via `uv`, bootstrap, run, modes, rollback, state location, deferred scope) in `README.md`
- [ ] T075 [P] Add license/provenance completeness check for catalog model records in `tests/unit/test_catalog.py` (every record: license, digest, source; benchmark provenance versioned, never compared across versions; R-10, Principle III/VII)
- [ ] T076 Run full quickstart.md validation (Scenarios 1–7) on the reference host and record results against the v1 measurement proxies (spec.md): SC-001 timing + ≥20 simulated profiles, golden-suite ≥20 tasks outcome accounting, SC-004 drill counts, in `specs/001-self-evolving-agent-system/quickstart-results.md`
- [ ] T077 Verify FR-022 separation in practice: constitution/spec/plan/tasks unchanged by implementation, deviations recorded as amendments with rationale, checked in `specs/001-self-evolving-agent-system/checklists/requirements.md` review notes
- [ ] T078 Final gate: `uv run pytest tests/unit tests/integration tests/fault -q` green without GPU, `tests/golden` run recorded, clean `git status`, tag v1 candidate

**Checkpoint**: v1 release candidate — all quickstart scenarios pass, suites green, docs reconciled.

---

## Deferred requirements (explicit, not silently dropped)

| Requirement | v1 status | Seam kept |
|---|---|---|
| FR-006 GUI/browser computer-use | Deferred | Capability registry entry `status: deferred` (T043); gap recording on request (T062) |
| FR-012 isolated evaluation of live changes | Partial: pre-promotion shadow-evaluation probe set + acceptance checks + recovery point for config/policy changes (T031, T056); full isolated-copy candidate evaluation deferred with evolution — Principle II claim scoped accordingly in plan.md | Recovery points + golden suite |
| FR-014/FR-015 gap detection/records | Data only (Phase 6) | GapRecord store + audit evidence |
| FR-016 candidate-vs-baseline promotion | Deferred (no evolution engine) | Golden suite as future baseline (T050) |
| SC-006 regression bound on promoted improvements | Not applicable in v1 (no promoted improvements) | Golden suite pass-rate tracking |
| SC-007 zero speculative self-modification | V1 guardrail form (no self-modification mechanism; classifier makes direct writes to Teli's own checkout destructive from any goal; trusted-workspace model — not containment, sandboxing deferred) | Asserted in T008/T059/T061 |
| Principle IV full lagged ratchet + qualification suite | Deferred — documented deviation in plan Constitution Check (operator-approved) | Slots/recovery points/drills (Phase 5) |
| Principle VI per-ability candidate pools | Deferred — documented deviation in plan Constitution Check (operator-approved); preset-level fallback in v1 | Capability registry + preset chain |
| vLLM/MLX adapters | Contract-defined, implemented when a preset/host needs them (R-03) | Adapter contract T017 |
| Embeddings/retrieval, MCP, multi-model pools, non-Linux profiles, web/messaging | Deferred per plan Scope | Envelopes + registry seams |

All other FR-001…FR-005, FR-007…FR-011, FR-013, FR-017…FR-024 are covered by tasks above.

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies — start immediately
- **Foundational (Phase 2)**: depends on Setup — **blocks all user stories**
- **US1 (Phase 3)** and **US2 (Phase 4)**: depend on Foundational; US2's real-model path needs US1 bootstrap, but its stub-backend tests and loop can be built in parallel with US1
- **US3 (Phase 5)**: depends on Foundational; T055 builds on the minimal recovery point from T032 (US1)
- **US4 (Phase 6)**: depends on Foundational + US2 failure paths (T063 hooks control loop)
- **US5 (Phase 7)**: depends on Foundational + US2 goal loop (T068/T069); CLI wiring T070 can start once T019 exists; resume T071 depends on T048 pause path + T068 claim/queue + T070 wiring, and precedes Polish — task IDs are in phase/execution order (renumbered in remediation round 2; execute in ID order)
- **Polish (Phase 8)**: depends on all story phases it validates (T076/T078 last)

### User Story Dependencies

- **US1 (P1)**: after Foundational — no dependency on other stories; independently testable via quickstart Scenarios 1–2
- **US2 (P1)**: after Foundational; independently testable against stub backend, real-model validation after US1
- **US3 (P2)**: after Foundational + T032; independently testable via drills on cloned state
- **US4 (P3)**: after US2 (needs goal failure paths); independently testable via unsupported-goal scenario
- **US5 (P3)**: after US2 (needs a running goal to stop/inspect); status/audit/mode surfaces testable earlier against seeded state

### Within Each User Story

- Tests written first and verified failing before implementation
- Schemas/models → services → CLI wiring → integration validation
- Story checkpoint must pass before the next priority story is declared done (parallel work in other stories may continue)

### Parallel Opportunities

- Phase 1: T003, T004 in parallel after T001; T002 after T001 (edits its `pyproject.toml`, not `[P]`)
- Phase 2 tests T006–T009 in parallel; T014 ∥ T015 (different files) once schemas (T010) exist — T015 also waits on T011 policy shape; neither is parallel with T010–T013 as a block
- US1 tests T020–T023 in parallel; adapters T028 and T029 in parallel (different files, same contract)
- US2 tests T035–T037 in parallel; tools T040 and T041 in parallel
- US3 tests T051 in parallel with US4/US5 test authoring once Foundational is done
- Different stories (US3, US4, US5) can proceed in parallel after US1+US2 MVP, given separate files; shared files (`src/teli/cli.py`, `src/teli/control.py`) are the contention points — sequence edits to those

---

## Parallel Example: User Story 1

```bash
# Tests first, together:
Task: "T020 Unit tests for probe parsers in tests/unit/test_probe.py"
Task: "T021 Unit tests for catalog validator in tests/unit/test_catalog.py"
Task: "T022 Integration test bootstrap stub in tests/integration/test_bootstrap_stub.py"
Task: "T023 Integration test bootstrap fallback in tests/integration/test_bootstrap_fallback.py"

# Backend adapters together (same contract, different files, no primary):
Task: "T028 Ollama adapter in src/teli/serving_ollama.py"
Task: "T029 llama.cpp adapter in src/teli/serving_llamacpp.py"
```

## Parallel Example: User Story 2

```bash
# Tools together:
Task: "T040 Bounded shell tool in src/teli/tools/shell.py"
Task: "T041 File read/edit tool in src/teli/tools/files.py"

# While US2 loop is built, US3 recovery tests can be authored:
Task: "T051 Recovery unit tests in tests/unit/test_recovery.py"
Task: "T065 CLI contract tests in tests/integration/test_cli_contract.py"
```

---

## Implementation Strategy

### MVP First (US1 + US2 coding slice)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL — blocks all stories)
3. Complete Phase 3: US1 Bootstrap → validate quickstart Scenarios 1–2
4. Complete Phase 4: US2 Coding goals → validate quickstart Scenarios 3–4 + golden suite baseline
5. **STOP and VALIDATE**: MVP checkpoint = reference host bootstraps offline to `ready` and completes one real coding goal with verified evidence, audit trail, and approval gate behaviour. Demo-able; everything after is hardening and visibility.

### Incremental Delivery (v1 release)

1. Setup + Foundational → foundation ready
2. US1 → bootstrap independently testable
3. US2 → **MVP** (bootstrap + coding goal end-to-end)
4. US3 → recovery drills/fault injection green (SC-003/SC-004)
5. US4 → gap records as data (evolution substrate, no engine)
6. US5 → full operator visibility/control (SC-005)
7. Polish → quickstart Scenarios 1–7 recorded, v1 candidate tagged

### Parallel Team Strategy

With multiple implementers: finish Setup + Foundational together; then one stream on US1 (probe/catalog/bootstrap/adapters), one on US2 (tools/verifier/control against stub), one authoring US3/US5 tests. Converge at the MVP checkpoint; sequence shared-file edits (`cli.py`, `control.py`, `approval.py`).

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks
- [Story] label maps task to its user story for traceability
- Each story checkpoint is a stop-and-validate gate; commit after each task or logical group, push at checkpoints
- Verify tests fail before implementing; never weaken a deterministic check to make a model pass
- Avoid: vague tasks, same-file parallel edits, building deferred scope (FR-006, evolution engine) under cover of a v1 task
- Backend neutrality is a requirement, not a preference: no task may hard-code Ollama (or any backend) as primary; selection evidence goes to audit (R-03)
