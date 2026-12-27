---

description: "Task list for Teli v1 implementation"
---

# Tasks: Self-Evolving Computer-Use Agent System (v1)

**Input**: Design documents from `/specs/001-self-evolving-agent-system/`

**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/cli.md, contracts/task-result.md, quickstart.md, constitution v1.0.0

**Tests**: Included — plan.md (Testing strategy, R-12) and quickstart.md explicitly require unit, integration (stub backend), golden-task, fault-injection, and recovery-drill suites. Write each story's tests first and verify they fail before implementing that story.

**Organization**: Tasks are grouped by user story. v1 scope is the clarified slice (2026-12-27): US1 bootstrap, US2 coding/terminal half, US3 recovery basics, US4 gap records as data only, US5 visibility/control basics. GUI/browser computer-use (FR-006) and self-evolution (FR-016, evolution half of FR-012/FR-014) are deferred — see "Deferred requirements" below; do not build them.

**Binding design constraints** (plan.md / research.md): Python 3.11+ with `uv`, src layout, stdlib-first (runtime deps only `pydantic`, `httpx`, `typer`, `rich`); deterministic bootstrap, no init model (R-02); **no serving backend is primary** — each preset declares `eligible_backends[]` as an ordered preference list and the validator eliminates by policy → availability → memory fit → required features, first survivor wins (R-03); Ollama and llama.cpp adapters first (reference-tier presets declare `[ollama]` only until llama.cpp is provisioned), vLLM/MLX/API implement the same contract as needed; hybrid offload is an optional validator-gated preset, never default, never selected on the 22 GiB/no-swap reference host (R-04); local-first models, remote API only on explicit opt-in; daemon availability is binary present + (reachable or startable), Teli-started daemons persist and are never auto-killed, operator-started daemons are never killed; claim fencing via `claim_generation` + 10 s heartbeat refresher thread; maintenance lock (exclusive for bootstrap/rollback/recovery-point policy changes, shared for claim transactions); exit codes 0 verified / 1 failed-or-blocked / 2 usage-config-not-bootstrapped / 3 safe-limited-or-safe-mode / 4 approval pause / 5 operator pause / 6 stopped-or-claim-lost; autonomy modes switchable, default `ask-destructive` (FR-023); CLI only (FR-024); hash-chained JSONL audit + SQLite state (R-05); no embeddings index (R-06); recovery core scoped down, no ratchet yet (R-07).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US5); Setup, Foundational, and Polish tasks carry no story label
- Every task names exact file paths. Field constraints are cited as `data-model.md` `Entity.field` rather than restated; data-model.md is canonical for those constraints.

## Path Conventions

Single project: `src/teli/`, `catalog/`, `tests/{unit,integration,golden,fault}/` at repository root, per plan.md module layout. Runtime state lives outside the repo (`$XDG_STATE_HOME/teli` or `--state-dir`); never commit `state/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and tooling

- [ ] T001 Create `pyproject.toml` (Python >=3.11, `uv`, src layout, runtime deps `pydantic`/`httpx`/`typer`/`rich`, dev dep `pytest`, console script `teli = teli.cli:app`), package skeleton `src/teli/__init__.py`, `src/teli/tools/__init__.py`, and `src/teli/cli.py` stub app (`app = typer.Typer()`, `--help` works) so T005 verifies against a real entry point
- [ ] T002 Create test tree `tests/unit/__init__.py`, `tests/integration/__init__.py`, `tests/golden/__init__.py`, `tests/fault/__init__.py` and pytest config (markers: `golden`/`real_model` excluded by default) in `pyproject.toml` (not `[P]`: edits the `pyproject.toml` T001 creates — sequence after T001)
- [ ] T003 [P] Add `.gitignore` entries for runtime state and caches (`state/`, `__pycache__/`, `.pytest_cache/`, model weights) in `.gitignore`
- [ ] T004 [P] Create catalog directory with empty-but-valid `catalog/models.json`, `catalog/presets.json`, `catalog/profiles.json`, `catalog/abilities.json`, `catalog/backends.json` (data-model.md `BackendRecord`: provides-features + supported version range), `catalog/probes.json` (data-model.md `ProbeSet`: versioned shadow-evaluation probe set), and `catalog/manifest.json` covering **every catalog file except itself** incl. `abilities.json`, `backends.json`, `probes.json` with per-file SHA-256 (structure per data-model.md `Manifest`, `ModelRecord`, `Preset`, `Profile/Tier`, `Capability`, `BackendRecord.id`, `BackendRecord.daemon`, `ProbeSet.probes[]`)
- [ ] T005 Verify `uv sync` succeeds and `uv run teli --help` exits 0 against the stub app T001 created in `src/teli/cli.py` (real commands land in later phases; T019 replaces the stub with the global-options skeleton)

**Checkpoint**: Repo builds, test runner works, catalog files exist.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schemas, state, audit, policy, budgets, approval classifier, serving contract — everything every story depends on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Tests for Foundational

> Write first, verify they fail, then implement.

- [ ] T006 [P] Unit tests for envelope validation (task/action/result, model-supplied classification ignored) in `tests/unit/test_schemas.py`
- [ ] T007 [P] Unit tests for audit hash chain (append, verify, tamper/truncation detection, seq monotonicity; torn-tail recovery: partial last line truncated **only by a write-capable command** under flock (read-only `audit`/`doctor` report, never truncate), `audit.tail_truncated` records `lost_seq_range`, seq reused at last-valid + 1; closed event-name enumeration enforced (unknown event name rejected); corrupt non-tail line = hard error) in `tests/unit/test_audit.py`
- [ ] T008 [P] Unit tests for approval classifier rules-v1, allowed-option lists, mode×classification table, and autonomy modes in `tests/unit/test_approval.py`, including **all** adversarial cases normative in contracts/task-result.md: `curl … | sh`; `pytest -p evil`, `make -f /outside/Makefile`, `npm test --prefix /outside`, `cargo test --manifest-path` outside, bare `uv run pytest` (outward) vs `uv run --offline --no-sync pytest` (routine); `find -exec/-fprintf/-delete`; `git log --output=`, `git diff --ext-diff/--textconv`, `git branch -D`; compound `make test && rm -rf …`; redirects `>`, `2>`, `&>`, `<>`, `>|` to `../escape`; symlink escape; `PATH=`/`GIT_SSH_COMMAND=`/`LD_PRELOAD=`/`NODE_OPTIONS=` env tricks; `python -c '…'`; `git push --force`; `echo hi; sudo true`; `$(curl …)`; `${…}`/arithmetic/brace expansion, loops, function definitions, `time ls` (all ask); quoted operators stay one routine segment; unknown/unparseable asks; env additions `MAKEFLAGS`/`CC`/`CXX`/`LD`/`AR`/`DOCKER_HOST`/`SSH_AUTH_SOCK`/`OPENSSL_CONF`/`PERL5LIB`/`RUBYLIB`/`GEM_HOME`/`npm_config_*`; executable resolution (workspace `PATH` shim asks, `/usr/bin/git status` routine, absolute path elsewhere asks); `git checkout -- <path>`/`git stash` push/pop/apply destructive vs `git stash list`/`show` routine; `rg --pre`/`--pre-glob`, symlink-follow escape (`rg -L`, `grep -R` outside), `diff -O`/`--open-files-in-pager`, enumerated `wc`/`stat`/`file`/`diff`/`grep`/`rg` options; friction cases staying routine (`ls -la`, `head -n5`, `cd`/`mkdir`/`touch`/`cp`/`mv` inside workspace, `echo`/`printf`, `2>&1`/`1>&2`); and with workspace = Teli's own repo, edits to `src/teli/approval.py`, `.specify/memory/constitution.md`, `.git/hooks/pre-commit`, `catalog/presets.json`, `specs/…/spec.md`, `.agents/…`, `tests/…`, `uv.lock`, `README.md`, `.gitignore`, `old-project/…` are destructive (SC-007 guardrail form, trusted-workspace model); **cycle-2 closure cases**: git option enumeration (`git commit --amend`/`-a`/`--no-verify`, `git add -f`, `git -c …` ask; `git log --oneline -n 5`/`git status --porcelain`/`git rev-parse --show-toplevel` routine; `git checkout <branch>`/`git add`/`git commit` routine in ordinary workspace, destructive in Teli's repo), runner option closure (`cargo --config`/`--target-dir`, `go -exec`/`-toolexec`, `npm --script-shell`, `uv --with`, `make --eval`/variable overrides, `pytest -o` all ask; any unlisted runner option asks), file-op option closure (`cp`/`mv -t` target resolved inside vs outside, `mkdir -m`, `touch -r`, `cd -`), expansions (`$VAR`/`${…}`/`~` ask; globs expanded against workspace, all-matches-inside routine, no-match asks), pinned-PATH resolution (`.venv/bin/pytest` routine, `.venv/bin/git` asks, workspace shim asks; classifier resolution mirrors executor PATH exactly), lockfile writes in any workspace (`package-lock.json`, `go.sum`, `*.lock` destructive)
- [ ] T009 [P] Unit tests for budget enforcement (step = one model turn producing actions, deny/retry count, probes/acceptance don't; wall-clock; download **aggregate** per bootstrap/goal across retries; `max_state_bytes` counts state dir excl. model cache, checked at goal start + artifact write; `max_api_calls_per_goal`/`max_tokens_per_goal`; shell payload timeout capped by policy `min`; override requires justification) in `tests/unit/test_budgets.py`

### Implementation for Foundational

- [ ] T010 Implement pydantic envelopes in `src/teli/schemas.py`: task, action, and result envelopes per contracts/task-result.md, plus records citing data-model.md `HostProfile.schema_version`, `HostProfile.host_id`, `HostProfile.unknowns[]`, `OperatingConfiguration.allow_api`, `OperatingConfiguration.allow_offload`, `Policy.autonomy_mode`, `Policy.allow_offload`, `Goal.status`, `WorkUnit.status`, `WorkUnit.capability`, `Action.kind`, `Action.classification`, `Action.approval`, `Capability.status`, `Artifact.kind`, `AuditEvent.actor`, `AuditEvent.event` (closed enumeration + per-event detail schema), `RecoveryPoint.verified`, `GapRecord.status`, `BackendRecord.id`, `BackendRecord.daemon`, `ProbeSet.probes[]` (incl. `check.kind` enum), `Goal.claim_generation` — constrained values exactly as defined there
- [ ] T011 Implement state-dir resolution and policy load/validate in `src/teli/config.py` (data-model.md `Policy.autonomy_mode`, `Policy.allow_api`, `Policy.allow_offload`, `Policy.license_policy`, `Policy.budgets` incl. per-work-unit caps and `gap_failure_threshold`/`routing_fallback_threshold`; settable keys exactly the closed enumeration with types/bounds in data-model.md Policy (nine `budgets.*` incl. `max_state_bytes`/`shell_timeout_seconds`/`max_api_calls_per_goal`/`max_tokens_per_goal`, `api_endpoint`, `api_credential_env` (name only, key never stored), both `license_policy.*` bools, thresholds; cross-field validation unit ≤ goal, shell ≤ unit wall); fresh policy gets fixed defaults exactly as data-model.md Policy (`ask-destructive`, `allow_api=false`, `allow_offload=false`, license/budget/threshold defaults) independent of preset; preset budgets are caps — effective = min(policy, preset cap), sources `flag`/`policy`/`preset`/`default`; mid-goal timing table + `mode_override` beats policy mode; atomic policy/config writes (tmp + fsync + rename + fsync dir); OperatingConfiguration holds only the resolved snapshot; one-run flag overrides (`--allow-api`/`--allow-offload`/`--mode`) never persist)
- [ ] T012 Implement append-only hash-chained audit writer/reader in `src/teli/audit.py` (data-model.md `AuditEvent.seq`, `AuditEvent.prev_hash`, `AuditEvent.hash`, `AuditEvent.evidence[]`; **flock protocol**: exclusive `flock` on `<state-dir>/audit.lock` around read-tail + append + fsync-if-material, so concurrent CLI invocations cannot race `seq`/`prev_hash`; fsync on the material-event list incl. `bootstrap.shadow_evaluation`, `goal.paused`, `goal.interrupted`, `goal.claim_lost`, `audit.tail_truncated`; closed event-name enumeration + detail schema enforced; torn-tail truncation **only by write-capable commands** under the flock, `lost_seq_range` recorded, seq reused at last-valid + 1, read-only paths report without truncating, per data-model.md AuditEvent; FR-010) with concurrent-append test (parallel writers, chain verifies, seq strictly increasing) in `tests/unit/test_audit.py`
- [ ] T013 Implement SQLite store (WAL) in `src/teli/store.py` with tables for data-model.md `Goal`, `WorkUnit`, `Action`, `Artifact`, `RecoveryPoint`, `GapRecord`; terminal `Goal.status` values immutable, retry creates a new goal linked by data-model.md `Goal.retry_of`; `Goal.mode_override`, `Goal.pause_requested`, `Goal.pause_reason`, `Goal.blocked_reason`, `Goal.queued_action_id`, `Goal.queued_at`/`Goal.seq`, `Goal.effective_allow_api`/`Goal.effective_allow_offload`, and claim ownership `Goal.claim_owner_pid`/`Goal.claim_owner_start_time`/`Goal.claim_heartbeat_at`/`Goal.claim_generation` persisted; **single owner of claim/queue mechanics** (T068 only wires CLI/control to this, never reimplements): single-active-goal claim transaction (`BEGIN IMMEDIATE` check-and-transition under a **shared** maintenance-lock flock, `claim_generation` incremented on every claim/reclaim, FIFO by (`queued_at`,`seq`) enforced in-transaction, explicit-resume priority + 3-jump starvation counter, stale-claim reclaim: dead owner or heartbeat > 120 s → `blocked`/`interrupted` audited with generation incremented, claim proceeds; conditional owner-triple writes for fencing) used by run/resume/orphan pickup (only `queued` goals picked up)
- [ ] T014 [P] Implement content-addressed artifact store in `src/teli/artifacts.py` (data-model.md `Artifact.hash`, `Artifact.path`; immutable, SHA-256 addressed) — `[P]` vs T015 only (different files); both wait on T010 schemas
- [ ] T015 [P] Implement budget enforcement in `src/teli/budgets.py` (data-model.md `Policy.budgets` fields incl. aggregate download, state-bytes excl. model cache checked at goal start + artifact write, API-call/token caps, step definition, shell-timeout `min` cap; effective = min(policy, preset cap); enforced before execution, overrides audit-logged with justification; FR-021) — `[P]` vs T014 only; waits on T010/T011 policy shape
- [ ] T016 Implement deterministic approval classifier + mode logic in `src/teli/approval.py` (normative rules-v1 per contracts/task-result.md: enumerated shell grammar only — anything outside asks; compound segments worst-wins; **allowed-option lists** per routine tool, unlisted option asks; all redirect forms by resolved target; closed execution-altering env list by name/prefix (incl. `MAKEFLAGS`/`CC`/`CXX`/`LD`/`AR`/`DOCKER_HOST`/`SSH_AUTH_SOCK`/`OPENSSL_CONF`/`PERL5LIB`/`RUBYLIB`/`GEM_HOME`/`npm_config_*`); executable resolution mirroring the executor's pinned PATH exactly (`<workspace>/.venv/bin` runners-only, `~/.local/bin`, `~/.cargo/bin`, `/usr/local/bin`, `/usr/bin`, `/bin`; workspace shim asks); bundled/attached short-flag parsing; enumerated `grep`/`rg`/`wc`/`stat`/`file`/`diff` options; **closed git option enumeration** per subcommand (`status`/`log`/`show`/`diff`/`rev-parse`/`ls-files`/`branch`/`add`/`commit`/`checkout`/`stash`, unlisted asks, `commit --amend`/`-a`/`--no-verify` destructive, branch-switch/add/commit destructive in Teli's repo); **closed runner option enumeration** (`cargo --config`/`--target-dir`, `go -exec`/`-toolexec`, `npm --script-shell`, `uv --with`, `make --eval`/variable overrides, `pytest -o` ask; any unlisted runner option asks); **closed file-op options** (`mkdir`/`touch`/`cp`/`mv` incl. `-t` target resolved inside, `cd`, `echo`/`printf`); expansions (`$VAR`/`${…}`/`~` ask, globs resolved against workspace); fd-dup redirects; resolve paths/symlinks against workspace; **writes to Teli's own checkout (repo-root files, `src/`, `specs/`, `.specify/`, `.agents/`, `.git/`, `catalog/`, `tests/`, `state/`, `old-project/`, closed lockfile list + `*.lock` in any workspace) or state dir destructive regardless of workspace** (guardrail under the trusted-workspace model, not containment; **single owner of the classifier guardrail** — T059 only verifies); `policy_revise` destructive + autonomy-mode-less-asking hard rule (never-ask → queued approval, goal pauses exit 4; recovery-point failure → refused + audited); unknown/unparseable asks; mode×classification table incl. re-classification of queued actions at resume; data-model.md `Action.classification`, `Action.approval`; modes `ask-always`/`ask-destructive`/`never-ask`, default `ask-destructive`; FR-023, R-08)
- [ ] T017 Implement serving adapter contract in `src/teli/serving.py` (`start/chat/stop/metrics` per contracts/task-result.md; backend-neutral registry, **no primary backend**, R-03) plus a deterministic stub backend in `src/teli/serving_stub.py` for tests (R-12; catalog `BackendRecord.id = stub`, `daemon = null`, test-only, validator rejects without `--allow-stub`); adapter `start()` ensures daemon, `stop()` unloads model only (daemon ownership per data-model.md DaemonRecord)
- [ ] T018 Implement one-resident-model lock in `src/teli/model_lock.py` (file lock + registry; second distinct local model refused; FR-009, R-09)
- [ ] T019 Implement CLI skeleton with global options **after the subcommand** (`--state-dir` > `$XDG_STATE_HOME/teli` > `~/.local/state/teli`, `--json`, `--quiet` suppresses progress only, never prompts/json/errors) and exit-code contract (0/1/2/3/4/5/6 per contracts/cli.md) plus pre-bootstrap behaviour table, in `src/teli/cli.py` (replacing T001's stub); commands stubbed to exit 2 until their story lands

**Checkpoint**: Foundation ready — schemas validate, audit chain verifies, classifier and budgets pass unit tests, stub backend answers. User stories can now begin.

---

## Phase 3: User Story 1 - Bootstrap and Operate on a New Host (Priority: P1) 🎯 MVP part 1

**Goal**: `teli bootstrap` probes the host, deterministically selects a compatible operating configuration from the checksummed catalog, acquires/verifies the model, shadow-evaluates it (probe set), and reaches `ready` — or falls back preset by preset into safe-limited mode with audited reasons (FR-001, FR-002, FR-003, FR-020).

**Independent Test**: quickstart.md Scenario 1 (zero-download bootstrap `--offline` on the reference host reaches `ready` ≤2 min, recovery point `S0` written) and Scenario 2 (unsatisfiable preset falls back / safe-limited, `run` refuses with exit 3, no partial config). Spec US1 acceptance scenarios 1–3.

### Tests for User Story 1

- [ ] T020 [P] [US1] Unit tests for probe parsers against fixture outputs (nvidia-smi CSV, /proc/meminfo, lscpu) including missing-tool unknowns in `tests/unit/test_probe.py` with fixtures in `tests/unit/fixtures/`
- [ ] T021 [P] [US1] Unit tests for catalog checksum verification (incl. `catalog/abilities.json`, `catalog/backends.json`, `catalog/probes.json` in manifest; `BackendRecord.id`/`BackendRecord.daemon`/`provides_features[]`/`supported_version_range` (semver-range syntax, `null` = n/a for api/stub) drive availability/feature elimination, manifest excludes itself, `ProbeSet.probes[]` check kinds validated; `Profile.preset_chain[]` is the sole chain) and preset/backend validator (license, exact fit formulas data-model.md — weights+KV(`ModelRecord.kv_bytes_per_token`) ≤ usable VRAM (total − desktop reserve − 1 GiB, counted once), RAM MemAvailable formula, disk formula — runtime, digest, offload RAM-headroom gate; `Preset.eligible_backends[]` authoritative ordered list intersected with `ModelRecord.runtime_requirements.eligible_backends[]`, elimination policy → availability per daemon kind (Ollama binary + reachable-or-startable + version range; API endpoint configured + credential env present; stub rejected without `--allow-stub`) → memory fit → required features (closed vocabulary, unknown feature fails validation), first survivor wins, deterministic repeat-selection, rejection reasons recorded) in `tests/unit/test_catalog.py`, **including the ≥20 simulated host-profile fixtures** (missing GPU, low VRAM/RAM, offline, missing/down runtimes, unsatisfiable presets) in `tests/unit/fixtures/profiles/` that the SC-001 proxy is measured against — each profile reaches `ready` or `safe-limited` with audited reasons
- [ ] T022 [P] [US1] Integration test: bootstrap against stub backend reaches ready and writes config + S0, **including daemon-down bootstrap** (Ollama binary present, daemon down → adapter starts it before shadow, audited, ownership recorded, daemon left running after bootstrap; operator-started daemon never killed; `doctor` reports down-but-startable without starting it), incl. shadow-evaluation bounds (temp workspace, classifier-equivalent write confinement, per-probe timeout, deterministic decoding, one retry, `catalog/probes.json` probe-set version audited; no OS sandbox, network not OS-blocked — trusted-workspace model) in `tests/integration/test_bootstrap_stub.py`
- [ ] T023 [P] [US1] Integration test: bootstrap fallback chain and safe-limited entry (all presets rejected, reasons audited, exit 3); explicit invalid `--preset` — including model uncached under `--offline` — is hard error exit 2 with reasons, no fallback, no config written; **shadow-evaluation model failure advances to next preset, infrastructure failure retries the preset's next backend first**; in `tests/integration/test_bootstrap_fallback.py`

### Implementation for User Story 1

- [ ] T024 [US1] Implement host probing in `src/teli/probe.py` writing `state/current/host-profile.json` (data-model.md `HostProfile.gpu[]`, `HostProfile.memory`, `HostProfile.cpu`, `HostProfile.storage`, `HostProfile.os`, `HostProfile.runtimes` incl. `llama-server` presence/version, `HostProfile.network`, `HostProfile.unknowns[]`; unknown facts recorded, never assumed OK; FR-001)
- [ ] T025 [US1] Implement catalog load + manifest hash verification in `src/teli/catalog.py` (data-model.md `Manifest.files` covering models/presets/profiles/**abilities/backends/probes**.json and excluding the manifest itself, `BackendRecord.id`, `BackendRecord.daemon`, `BackendRecord.provides_features[]`, `BackendRecord.supported_version_range`, `ProbeSet.probe_set_version`, `ProbeSet.probes[]` incl. `check.kind`, `ModelRecord.digest`, `ModelRecord.kv_bytes_per_token`, `ModelRecord.license`, `ModelRecord.provenance[]`, `ModelRecord.runtime_requirements`, `ModelRecord.runtime_requirements.eligible_backends[]`, `ModelRecord.runtime_requirements.cpu_ram_mib`; unverified catalog refused; FR-020, R-10)
- [ ] T026 [US1] Author real catalog content: reference tier + preset fallback chain (VRAM-resident 8–9B default preset using a cached model declaring `Preset.eligible_backends[]` = `[ollama]` only until llama.cpp provisioning exists, smaller fallback preset likewise, optional hybrid-offload preset with `Preset.offload` = hybrid declaring `[llama.cpp]` gated per R-04, **and an API preset declaring `[api]` with its API `ModelRecord`** (provider model name in `source`, `kv_bytes_per_token` 0/not-applicable stated, eligible only under effective `allow_api` + endpoint/credential configured); data-model.md `Preset.eligible_backends[]`, `Preset.offload`, `ModelRecord.runtime_requirements.eligible_backends[]`, `ModelRecord.runtime_requirements.cpu_ram_mib`, `BackendRecord.id`, `BackendRecord.daemon`) in `catalog/profiles.json` (`Profile.preset_chain[]` sole chain definition), `catalog/presets.json`, `catalog/models.json`, `catalog/abilities.json`, `catalog/backends.json` (provides-features + supported version range + daemon kind per backend, incl. `api` (`daemon: https_api`, version range `null`) and test-only `stub` (`daemon: null`, version range `null`, declared by no production preset)), `catalog/probes.json` (versioned shadow-evaluation probe set, `ProbeSet.probes[]` with `check.kind`), then regenerate hashes for all catalog files except the manifest itself in `catalog/manifest.json`
- [ ] T027 [US1] Implement deterministic preset/backend selection + validator in `src/teli/catalog.py` (tier match, fallback chain walk, license → VRAM+KV fit → disk → runtime → digest checks; backend by ordered-preference elimination over data-model.md `Preset.eligible_backends[]` (authoritative) intersected with `ModelRecord.runtime_requirements.eligible_backends[]` — policy (effective `allow_api`/`allow_offload` incl. one-run flag overrides, source recorded) → availability per `BackendRecord.daemon` kind (Ollama reachable-or-startable, API endpoint+credential-env, stub only with `--allow-stub`; `BackendRecord.supported_version_range`) → memory fit by exact data-model.md formulas → required features (closed vocabulary, required ⊆ `BackendRecord.provides_features[]`), first survivor wins, no primary, R-03; chain walked is `Profile.preset_chain[]` only; acquire/shadow infra failure retries next backend before next preset; `Preset.offload` hybrid admitted only with `--allow-offload`/`Policy.allow_offload` opt-in **and** ≥8 GiB RAM headroom after CPU-resident weights+KV, R-04; every rejected preset **and backend candidate** recorded with reason in `OperatingConfiguration.selection_trail[]` + audit; FR-002)
- [ ] T028 [P] [US1] Implement Ollama adapter in `src/teli/serving_ollama.py` (adapter contract from T017; model presence/digest check in local store, unload semantics, metrics; daemon rule: `start()` ensures daemon — binary present + daemon down-but-startable → adapter starts `ollama serve` before acquire/shadow, audited `backend.daemon_started`, ownership recorded in `state/daemon.json`, Teli-started daemon persists across invocations and is left running (`stop()` unloads model `keep_alive=0` only), operator-started daemon never killed, explicit stop only via `doctor --stop-daemon`)
- [ ] T029 [P] [US1] Implement llama.cpp adapter in `src/teli/serving_llamacpp.py` (same contract; `llama-server` lifecycle, layer-split/KV options for offload presets, metrics; built and tested against stub/fixtures — reference-tier presets do not declare it until provisioning exists, hybrid-offload presets require it present, R-03)
- [ ] T030 [US1] Implement model acquire/verify in `src/teli/bootstrap.py` (zero-download path when digest already in selected backend's store; otherwise budgeted download + SHA-256 verification before first load — for llama.cpp presets the GGUF file by digest, cache hit or budgeted download, same rule; unverified artifacts never loaded; FR-020, FR-021)
- [ ] T031 [US1] Implement bootstrap state machine in `src/teli/bootstrap.py` (probe → select → acquire → **shadow evaluation** → ready; shadow-evaluation probe set per plan.md Bootstrap step 4 — versioned probe set in `catalog/probes.json` (manifest-checksummed), structured-output/tool-call/seeded-bug probes executed bounded (fresh temp workspace, per-probe timeout, classifier-equivalent write confinement; no OS sandbox in v1, network not OS-blocked, stated honestly), deterministic decoding (temperature 0/fixed seed where supported) with one retry per probe, all must pass, `bootstrap.shadow_evaluation` audit event with probe-set version/results/metrics/output hashes, Principle III admission gate; model failure advances preset chain, infra failure retries next backend; exhaustion enters safe-limited mode; holds maintenance lock exclusively, checks active/queued/paused/blocked goals inside it (refuse unless `--force`); writes config+policy to a new generation, swaps `current` atomically, then snapshots recovery point (S0 first only, else next S<n>); any failure leaves previous config/readiness intact; snapshot per data-model.md `OperatingConfiguration.preset_id`, `OperatingConfiguration.backend`, `OperatingConfiguration.allow_offload`, `OperatingConfiguration.selection_trail[]`; FR-003)
- [ ] T032 [US1] Implement minimal recovery-point creation used by bootstrap (S0 first-bootstrap-only after config write + shadow pass, re-bootstrap next S<n>; git tag `teli-rp-<id>` + hash-manifested snapshot of config/policy/catalog-manifest/DB-checkpoint/host-profile in `snapshots/S<n>/`, generation layout + `current` pointer, audit never snapshotted, artifacts retained, re-hash verification) in `src/teli/recovery.py` (data-model.md `RecoveryPoint.manifest_hash`, `RecoveryPoint.verified`; full rollback surface is US3)
- [ ] T033 [US1] Wire `teli bootstrap [--offline] [--preset ID] [--allow-offload] [--allow-api] [--force] [--allow-stub]` in `src/teli/cli.py` per contracts/cli.md (explicit invalid `--preset` incl. uncached model under `--offline` = hard error exit 2 with reasons, no fallback/config; allow-flags one-run overrides, never persisted; `--allow-api` validates/selects only until the API adapter lands in T049 — shadow against an API preset before then fails as audited backend infra failure, never silent substitution; maintenance lock held, refuses exit 2 while a goal is active or queued/paused/blocked exist unless `--force` lists them; any failure incl. recovery-point creation leaves previous config/readiness intact, exit 1, audited; `--json` fields per contract; exit 0 ready / 3 safe-limited / 2 invalid-or-interlock / 1 hard failure; FR-024)
- [ ] T034 [US1] Wire `teli status [--goal ID]` (readiness incl. `unbootstrapped` exit 0 pre-bootstrap, active configuration, model residency, daemon reachability+ownership without starting it, autonomy mode, last recovery point, last doctor check, heartbeat not-applicable with no active goal; `--json` fields per contracts/cli.md; works without a loaded model) in `src/teli/cli.py`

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

- [ ] T040 [P] [US2] Implement bounded shell execution tool in `src/teli/tools/shell.py` (timeout = min(payload, policy cap), captured stdout/stderr as artifact, exit code in result; **pinned PATH** `<workspace>/.venv/bin:$HOME/.local/bin:$HOME/.cargo/bin:/usr/local/bin:/usr/bin:/bin`, cwd = workspace, classifier resolution mirrors it exactly; runs as the operator's OS user with no sandbox — trusted-workspace model, plan.md; sandboxing deferred hardening)
- [ ] T041 [P] [US2] Implement file read/edit tool in `src/teli/tools/files.py` (unified-diff apply, atomic, pre-image hash verified, diff stored as artifact; edits outside goal workspace surface to classifier as destructive)
- [ ] T042 [US2] Implement deterministic verifier in `src/teli/verifier.py` (acceptance kinds: command exit, file assertion, schema validation; operator `--accept` bypasses classification, audited, policy timeout, cwd = workspace, no step consumed; model-proposed command checks classified + must be test-runner form referencing a workspace test/file — trivial `true`/`echo ok` rejected; model self-assessment recorded, never proof)
- [ ] T043 [US2] Implement capability registry as data (coding, terminal, verification active; gui/browser `status: deferred`) in `catalog/abilities.json` and routing/fallback lookup in `src/teli/control.py` (data-model.md `Capability.status` — gui/browser `deferred`, `Capability.providers[]`, `Capability.acceptance`; `abilities.json` manifest-checksummed per T004/T025; routing fallback design per plan.md (after `Policy.routing_fallback_threshold` consecutive verification failures on a capability: next chain preset providing it + validating under the goal's effective flags → recovery point → shadow probe → model unload/load under lock → config generation swap → `routing.fallback` audit → goal continues, budget preserved; none qualifies → GapRecord + goal `blocked` exit 1); FR-008)
- [ ] T044 [US2] Implement goal intake + decomposition in `src/teli/control.py` (Goal + bounded WorkUnits with acceptance criteria and budgets persisted via `src/teli/store.py`; data-model.md `Goal.acceptance`, `WorkUnit.acceptance_criteria`, `WorkUnit.budget` = min(remaining goal budget, per-work-unit cap) per data-model.md Policy precedence, `WorkUnit.depends_on[]` linear in v1; FR-004, FR-007)
- [ ] T045 [US2] Implement serial plan→act→verify execution loop in `src/teli/control.py` (one action per model turn = one step, approval gate T016 before every tool call, budgets T015 enforced, model lock T018 held, **claim fencing**: heartbeat refresher thread every 10 s incl. model/shell/approval waits, owner+generation checked at every step boundary, before executing a classified action, and before every state write; on claim loss stop executing, no further actions/writes, `goal.claim_lost` audited, exit 6; routing-fallback switch executed here per T043 design; daemon ensured via adapter `start()` before first model call; every step audit-logged with evidence refs; FR-005, FR-009, FR-010)
- [ ] T046 [US2] Implement result accounting in `src/teli/control.py` (exactly one terminal outcome per goal: verified with evidence, or failure report naming blocking step; data-model.md `Goal.outcome_summary`, `Goal.evidence_refs[]`; SC-002)
- [ ] T047 [US2] Implement context assembly without embeddings (bounded file reads, ripgrep-style search with stdlib fallback, explicit artifact refs) in `src/teli/context.py` (R-06)
- [ ] T048 [US2] Wire `teli run "<goal>" [--cwd DIR] [--accept CMD] [--mode MODE] [--allow-api] [--allow-offload]` in `src/teli/cli.py` per contracts/cli.md (inline approval prompts in ask modes; second concurrent `run` persists goal `queued` and blocks foreground until its turn under the single-active claim; **orphan pickup**: oldest queued orphan executed first in the same invocation, then own goal, exit code = own outcome, orphan approval/operator pause exits 4/5 with own goal still queued; only `queued` goals picked up; maintenance-lock wait up to 30 min then exit 2; waiting invocation whose goal completes via another exits with that outcome code; non-interactive approval need pauses goal exit 4, operator pause exit 5, stopped/claim-lost exit 6, blocked exit 1; safe-limited/safe-mode refusal exit 3; `--mode`/`--allow-api`/`--allow-offload` one-run overrides, allow-flags only if bootstrapped preset declares them eligible else exit 2, no silent preset switch; `--json` fields per contract; FR-023, FR-024)
- [ ] T049 [US2] Implement remote-API adapter behind explicit opt-in in `src/teli/serving_api.py` (same adapter contract; reachable only when effective `allow_api` (persisted `Policy.allow_api` via `teli policy set`, or one-run `--allow-api` on bootstrap/run) is set **and** the selected/bootstrapped preset declares an API backend eligible (else exit 2 on `run`, no silent preset switch), audited with source; endpoint from `Policy.api_endpoint`, credential read from the env var named by `Policy.api_credential_env` at call time, key never stored/audited; API-call/token budgets enforced; **sequencing**: this task completes the `--allow-api` path T033 only validates/selects — after T049, bootstrap shadow evaluation against an API preset runs through this adapter; local-first default preserved)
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
- [ ] T054 [US3] Fault test: kill control process mid-goal → next `run`/`resume` reclaims the stale claim (goal `blocked`/`interrupted`, generation incremented, audited, queue proceeds; resume retry/replan/abandon force-release); **claim fencing**: a revived stale owner (generation mismatch) executes no further actions and writes no goal state, exits 6; heartbeat refresher keeps claim fresh through a long shell action and an approval wait; stale claim alone does **not** enter safe mode (reclaim first, safe mode only on integrity failure); maintenance-lock race (bootstrap vs claim — one wins, no double-run), in `tests/fault/test_heartbeat.py`

### Implementation for User Story 3

- [ ] T055 [US3] Complete recovery core in `src/teli/recovery.py`: recovery-point create/list/verify (snapshot set config/policy/catalog-manifest/DB-checkpoint/host-profile, tag `teli-rp-<id>`, S0 first-only then S<n>), promote/rollback as new-generation + atomic `current` swap under the exclusive maintenance lock, rollback reconciliation (restored active goals → `blocked`/`interrupted`, post-point goals listed from audit not recreated, audit never rolled back, artifacts retained), detached-HEAD tag checkout + schema-version downgrade refusal, queued/paused/blocked refusal unless `--force`, safe-mode flag with defined entry/exit (data-model.md `RecoveryPoint.git_tag`, `RecoveryPoint.state_snapshot_path`, `RecoveryPoint.verified`; imports nothing from control, R-07; FR-011, FR-017)
- [ ] T056 [US3] Enforce recovery-point-before-change: config/policy/catalog-affecting changes in `src/teli/bootstrap.py` and `src/teli/config.py` create + verify a recovery point under the maintenance lock and record the acceptance-check result **per change kind** (policy: schema+cross-field validate then doctor; config: shadow probe; catalog: manifest verify; code: schema-version check — data-model.md) before promotion (SC-003); recovery-point creation failure aborts the operation before any change, exit 1, audited (AI revision: refused + `policy.revision_refused`)
- [ ] T057 [US3] Implement health checks in `src/teli/recovery.py` (audit-chain integrity incl. torn-tail reporting without truncating, snapshot verification, catalog hashes, disk/budget headroom, backend reachability reporting down-but-startable without starting a daemon, claim heartbeat not-applicable with no active goal; recovery heartbeat = claim heartbeat + `doctor-last.json`, no heartbeat file; safe mode entered only on integrity failure / rollback failure / bootstrap failure / `doctor --safe`, exited via `doctor --clear-safe` after checks pass or successful rollback/bootstrap, reclaim precedes safe-mode evaluation; FR-013)
- [ ] T058 [US3] Wire `teli rollback [--to POINT] [--list] [--force]` and `teli doctor [--safe|--clear-safe|--stop-daemon]` in `src/teli/cli.py` per contracts/cli.md (both work in safe-limited and safe mode, never require the control model, never start a daemon; rollback acts on Teli's own checkout + state only, maintenance lock held, refuses exit 2 on dirty Teli tree listing paths, exit 2 while a goal is active (message names it; `--list` exempt), exit 2 with queued/paused/blocked goals unless `--force` lists them, exit 2 on schema downgrade/unverified point, never touches goal workspaces; doctor exit 1 names each problem with remedy, `--stop-daemon` stops only a Teli-started daemon; `--json` fields per contract)
- [ ] T059 [US3] Verify filesystem guardrail basics (**verification only — the classifier guardrail's single owner is T016**; this task adds no classifier code, it proves T016's behaviour end-to-end and files any gap back against T016): trusted-workspace model — guardrail, not containment; sandboxing/separate-OS-user deferred hardening; writes to Teli's own checkout (repo-root files, `src/`, `specs/`, `.specify/`, `.agents/`, `.git/`, `catalog/`, `tests/`, `state/`, `old-project/`, closed lockfile list + `*.lock`) and the resolved state directory destructive **regardless of goal workspace** (incl. workspace = Teli repo; SC-007 guardrail form), tests in `tests/unit/test_approval.py` + `tests/fault/` (R-07)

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

- [ ] T065 [P] [US5] CLI contract tests for `status`/`audit`/`pause`/`stop`/`mode`/`policy`/`resume`/`doctor`/`rollback` (exit codes 0–6 incl. run/resume 0 verified / 1 failed-or-blocked / 4 approval pause / 5 operator pause / 6 stopped-or-claim-lost, pause by state (queued→recorded 0, paused→no-op 0, blocked/terminal→2), stop/status/mode 0/2, policy 0/1/2, bootstrap/rollback interlocks incl. queued/paused/blocked refusal and `--force`, maintenance-lock wait timeout exit 2, `--json` field shapes per command, global options after subcommand only, `--quiet` suppresses progress not prompts/json, pre-bootstrap table per command, safe-limited/safe-mode availability, resume with no ID lists queued/paused/blocked, explicit resume priority + 3-jump starvation bound, orphan pickup exit-code rules, waiting-invocation outcome codes, `policy set` closed-key + cross-field validation + audit + recovery point + pre-bootstrap creation, flag overrides never persist) in `tests/integration/test_cli_contract.py`
- [ ] T066 [US5] Integration test: stop during stub goal halts safely, marks goal stopped, audits interruption, in `tests/integration/test_stop.py`
- [ ] T067 [P] [US5] Audit-trace test: every material decision/change in a scripted run traces to an audit record with timestamp, actor, evidence, outcome (SC-005) in `tests/integration/test_audit_trace.py`

### Implementation for User Story 5

- [ ] T068 [US5] Wire goal queue + single-active claim into CLI/control in `src/teli/control.py` (**extends T013, which owns the claim transaction/queue mechanics — do not reimplement**; serial execution; heartbeat refresher thread 10 s + fencing checks per T045, stale-claim reclaim via T013, concurrent run/resume serialise, second invocation blocks foreground polling, maintenance-lock shared/exclusive behaviour with 30 min wait then exit 2, orphan pickup: only `queued`, oldest first in same invocation then own goal, exit = own outcome, orphan pause exits 4/5; explicit `resume <id>` priority with 3-jump starvation bound; waiting invocation exits with the outcome code another invocation produced; effective allow-flags/mode persisted on Goal at submission; pidfile `<state-dir>/run.pid` = `{pid, process_start_time, goal_id}` with stale/pid-reuse check; status reflects queued/active/paused/blocked goals; FR-007, FR-009)
- [ ] T069 [US5] Implement safe pause/stop in `src/teli/control.py` (cross-process: `teli pause`/`teli stop` set data-model.md `Goal.pause_requested`/`Goal.stop_requested` in SQLite + SIGTERM to the pidfile-verified control process as latency optimisation only; loop polls flags between actions/before model turns, SIGTERM handled by finishing/killing current action per budget rules, never dying mid-write; stop wins over pause if both set; pause → `paused` at step boundary with `Goal.pause_reason = operator`, `pause_requested` cleared as it takes effect and on resume claim, foreground exits **5**; pause on `queued` sets `pause_requested` honoured at claim (starts paused), on `paused` no-op exit 0, on `blocked` exit 2; stop → `stopped` terminal, foreground exits **6**; both audit-logged with contracted exit codes; FR-019)
- [ ] T070 [US5] Wire `teli status [--goal ID]`, `teli audit [--goal ID] [--since TS] [--limit N]`, `teli pause [--goal ID]`, `teli stop [--goal ID]`, `teli mode [MODE]`, `teli policy [show|set KEY VALUE]` in `src/teli/cli.py` per contracts/cli.md (human + `--json`; mode/policy set validated against the closed policy enumeration + cross-field rules, audit-logged `policy.revised` actor=operator (no `mode.changed` event), recovery point first under maintenance lock (failure → abort, exit 1), applied per mid-goal timing table (`mode_override` beats policy mode), pre-bootstrap `policy set`/`mode set` create state+defaults with recovery point deferred to S0, `audit` read-only torn-tail warning; `--json` fields + exit codes 0–6 per contract; FR-018, FR-019, FR-023, FR-024)
- [ ] T071 [US5] Implement `teli resume [GOAL_ID]` in `src/teli/cli.py` + resume logic in `src/teli/control.py` per contracts/cli.md (no ID lists queued/paused/blocked goals; accepts queued/paused/blocked, explicit ID takes priority over FIFO queue (operator intent), `blocked`/`interrupted` re-presents retry/replan/abandon as force-release, blocks under single-active claim if another goal active; reconstruct state from SQLite + audit after original `run` process exit; **re-classify queued approval** against current workspace/policy/mode, show changes, grant afresh if classification rose, grant executes that exact action then loop continues, deny replans consuming goal step budget; blocked goal re-presents blocking step with retry/replan/abandon (non-interactive blocked choice exits 1); operator-paused goal continues; queued less-asking `policy_revise` granted/denied here; starvation-bound orphan executed first when due; non-interactive with approval pending exits 4; exit 0/1/2/3/4/5/6 contract; `goal.resumed` audit event; depends on T048 pause path, T068, T070; FR-019, FR-023)
- [ ] T072 [US5] Implement audited policy/mode revision path in `src/teli/config.py` (`teli policy set KEY VALUE` / `teli mode` operator surface per contracts/cli.md, or AI revision as typed `policy_revise` action with justification text (destructive-classified: asks in ask modes, executes in `never-ask` with audit + recovery point **except** less-asking `autonomy_mode`, which queues an approval, pauses the goal, exits 4 for operator grant via resume; recovery-point failure → revision refused + audited, step consumed, loop replans); validated against the closed key enumeration with types/bounds + cross-field rules (data-model.md Policy), unknown/invalid exit 2 nothing written; recovery point created first per T056 under maintenance lock (operator set failure aborts before change, exit 1, audited); during active goal applies per mid-goal timing table, `mode_override` beats policy mode; pre-bootstrap `policy set`/`mode set` create state dir + defaults, recovery point deferred to S0; one-run flags never write policy; Principle I, FR-021)

**Checkpoint**: US5 independently testable — quickstart Scenarios 4 and 6 pass incl. operator pause → process exit → `teli resume`, queued-approval re-classification, and FIFO queue pickup; SC-005 trace query green.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Reconciliation, docs, release validation

- [ ] T073 [P] Verify contracts/data-model still match the amended design (backend-neutral ordered-preference selection R-03, offload gate R-04, classifier rules-v1 incl. option closure, resume contract, shadow-evaluation admission, daemon ownership, claim fencing, maintenance lock, exit codes 0–6 — reconciled through remediation cycle 2): grep for stale wording (`Ollama (v1)`, `best fit`, `smoke test` as admission, `heartbeat file`, `mode.changed`, `other lockfiles`, `daemon reachable` without startable, exit-4 operator pause) across `specs/001-self-evolving-agent-system/` and fix only drift found — documentation-only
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
- Phase 2 tests T006–T009 in parallel (different test files, no shared fixtures); T014 ∥ T015 (different files) once schemas (T010) exist — T015 also waits on T011 policy shape; neither is parallel with T010–T013 as a block. [P] audit (cycle 2): every [P] task touches different files from its phase neighbours and depends only on earlier-phase tasks — T003/T004 after T001, T020–T023, T028/T029, T035–T037, T040/T041, T051, T060, T065/T067 (different test files), T073–T075 (docs/README/catalog test); T002, T005, and all same-file CLI/control tasks are deliberately not [P]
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
