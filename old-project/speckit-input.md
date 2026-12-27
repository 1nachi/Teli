# Spec-kit Input — Self-Configuring, Self-Evolving Computer-Use Agent

## Project name
**Teli** — a hardware-generic, self-configuring agent for software engineering and full-computer automation, with need-driven evolution and a lagged self-repair mechanism.

## Mission
One installation adapts to whatever machine it lands on: it probes the hardware, selects a small init model, chooses a control model from a curated catalog, downloads and validates it, configures worker pools across coding and desktop-control abilities, and then operates through a harness-agnostic contract. Over time, when evidence shows a missing capability, it evolves its own models, abilities, prompts, tools, schemas, and architecture — while a repair capability that lags two verified generations behind keeps recovery possible. The AI infers its own operating policies as it sees fit and may take whatever action it determines is needed to fulfill the mission, including destructive or irreversible action.

## Motivation
Local agent setups are usually tied to one runtime, one model family, one harness, and one hardware assumption (commonly an 8 GiB GPU). Multi-agent designs waste VRAM by loading several models concurrently. Meanwhile, any system that can edit itself needs a way to evolve its own recovery path so that restoring a known-good state remains possible as the system changes.

## Scope

### In scope
- Hardware probing and machine capability profiling.
- Bundled init model + catalog-driven, deterministically validated bootstrap selection.
- Control model acquisition, checksum verification, download, and smoke test with deterministic fallback.
- Control plane with global world model, task DAG, optional planner, worker routing, and verification.
- Ability registry with 20 baseline abilities spanning coding, terminal, planning, tool calling, review, debugging, GUI grounding, OS control, browser automation, document/OCR reading, retrieval, reranking, and optional voice/mobile/video.
- Multiple candidate models per ability with strength vectors, task-level routing, fallback chains, and optional adjudication.
- One-active-model-at-a-time execution across interchangeable backends (llama.cpp and forks, Ollama, vLLM, SGLang, MLX, remote APIs).
- Harness-agnostic task/result envelopes, strict JSON action schema, atomic file blackboard, index/retrieval for on-demand global context, and optional stdio MCP bridge.
- On-demand model scouting with discovery, constraint filtering, version-normalized scoring, local shadow evaluation, and auditable promotion.
- Need-driven evolution gated by an evidence-backed gap report, covering model sets, new abilities, prompts/routing, tools/workflows, experience memory, and trajectory export.
- Fork → sandbox → full regression → canary → atomic promote → watch → journal self-modification protocol (default path).
- Lagged self-repair ratchet: preserved additive repair slots, two-generation promotion lag, deterministic core + AI layer, six-test qualification suite, targeted repair, safe mode, and rollback drills.
- License, budget, checksum, permission, and append-only audit mechanisms (default settings inferred and adjustable by the AI).

### Out of scope
- Weight training or fine-tuning on the host (trajectory collection only).
- Voice I/O and mobile/Android control as core v1 abilities (representable as optional catalog entries).
- Multi-host distributed serving.
- Bundling proprietary model weights in the repository.

## Functional requirements

All constraints, gates, and budgets below are **default mechanisms** inferred and revised by the AI as it sees fit under Article I of `constitution.md`; no approval gate binds it.

| ID | Requirement | Trace |
|---|---|---|
| FR-001 | On first boot, deterministically probe GPU(s), VRAM, RAM/swap, unified memory, CPU ISA, storage type/free space, OS/display stack, installed runtimes, network reachability, and inferred policy defaults into `machine.json`. | S-004, S-005 |
| FR-002 | Classify the host into a capability envelope and adaptation rules covering `cpu-only`, `gpu-4to6gb`, `gpu-8gb-avx2`, `gpu-12to24gb`, `gpu-24to48gb`, `gpu-48gb-plus`, `mac-unified`, and `api-only`. | S-006 |
| FR-003 | Ship a versioned, checksummed, human-curated seed catalog (`manifest`, `profiles`, `models`, `abilities`, `runtimes`, `presets`) and verify its manifest before use by default. | S-007 |
| FR-004 | Record per-model architecture, active parameters, license, modalities, context, tool calling, strength vector, quant variants with exact sizes, runtime requirements, and versioned benchmark scores with source and date. | S-008, S-009 |
| FR-005 | By default, do not compare raw benchmark scores across versions or harnesses; mark scores without version or source as unverified and ineligible for promotion. | S-008 |
| FR-006 | Run a bundled 1–2B init model that outputs a schema-validated `bootstrap_plan.json` choosing from catalog entries; by default reject invalid output and fall back to a deterministic preset chain. | S-010 |
| FR-007 | By default, validate every bootstrap choice against license policy, VRAM/RAM with KV headroom, disk, runtime/architecture support, vision/mmproj for GUI abilities, API key presence, and checksum. | S-010 |
| FR-008 | Download and verify the chosen control model, run a load / structured-response / tool-call / telemetry smoke test, and fall back deterministically on failure by default. | S-010 |
| FR-009 | Install runtimes, support embedding/reranker models, ability registry and worker pools, OS-matched GUI stack, golden eval suites, and initial repair slot; then hand over to the control loop. | S-010 |
| FR-010 | Maintain registry entries for all 20 baseline abilities (A1–A20) with metrics, constraints, acceptance criteria, golden suites, and initial pools. | S-011 |
| FR-011 | Maintain multiple candidate models per ability with strength vectors; select workers by task traits plus measured runtime cost; support fallback chains and optional two-worker adjudication. | S-012 |
| FR-012 | By default, enforce a one-active-local-model lock so two distinct local weight sets are not resident simultaneously; disable Ollama's default 5-minute keep-alive; allow small support models to co-reside within measured VRAM headroom. | S-012 |
| FR-013 | Abstract local and remote serving behind a common endpoint/tool/load-unload/metrics interface, with exact backend flags and MTP/lazy-offload recipes stored in the catalog. | S-013 |
| FR-014 | Render each model's prompt from a shared world model, blackboard, numbered step artifacts, and on-demand embedding+reranker retrieval over all files and history, using atomic writes and strict JSON schema validation. | S-014 |
| FR-015 | Provide typed tool actions (`shell`, `edit_file`, `screenshot`, `click`, `type`, `key`, `scroll`, `finish`) and OS-specific screenshot/input backends for X11, Wayland, macOS, and Windows. | S-014 |
| FR-016 | Expose the same contract over an optional stdio MCP server so external harnesses can drive the system without changing its core. | S-014 |
| FR-017 | Give the control model ownership of the task DAG, assignments, budgets, verdicts, blackboard conclusions, and gap reports; support an optional planner role and read-only reviewer role. | S-015 |
| FR-018 | Run deterministic verification of acceptance criteria before publishing results; allow optional model-assisted review. | S-015 |
| FR-019 | Provide a model scout triggered on demand, on an optional report-only schedule, or by a verified gap; discover candidates from HF Hub, AA/OpenRouter/models.dev, leaderboards, and runtime release notes. | S-016 |
| FR-020 | By default, filter scout candidates on license, quant size and memory budget, vision, runtime support, and download/disk caps; score with version-normalized provenance and local cost; shadow-evaluate in an isolated clone before proposing promotion; record evidence in `decisions.jsonl`. | S-016 |
| FR-021 | By default, keep evolution dormant until an evidence-backed gap report identifies a capability miss, repeated verified failure, quality below acceptance criteria, new requirement, or structural insufficiency. | S-017 |
| FR-022 | Support six evolution levels: model-set changes, self-generated verifiable abilities with golden tasks, prompt/routing improvements, new tools/workflows, experience memory, and trajectory export for later fine-tuning. | S-018 |
| FR-023 | By default, execute self-modification via freeze → fork → diagnose/propose diff → schema migration → sandbox boot and full all-ability regression → canary → atomic promote → watch window → `evolution.jsonl` journal; the AI may edit directly when it judges necessary. | S-019 |
| FR-024 | Make every part of the system editable, including its architecture, protocols, schemas, eval suites, evolution policy, and recovery layer. | S-019 |
| FR-025 | By default, maintain additive repair slots built with verified generations and promote a repair kernel after two subsequent verified generations (three-most-recent verified design), optionally with a soak window; the AI may change the lag or slots. | S-020 |
| FR-026 | Split repair into a deterministic unit-tested core (heartbeat, integrity, snapshot, pointer swap, process control, safe mode, budgets, kill switch) and an AI layer (diagnosis, typed repair plan, health-check synthesis, migrations, post-repair verification). | S-020 |
| FR-027 | By default, AI proposes and the deterministic core validates and executes, so deterministic rollback remains functional if the AI layer fails; the AI may switch to direct execution. | S-020 |
| FR-028 | By default, qualify every candidate repair kernel with fault-injection detection, restore drill, cross-generation compatibility (older kernel restores newer format), core unit tests, safe-mode drill, and optional soak. | S-020 |
| FR-029 | Handle evolution regression by default via automatic revert to last known-good snapshot plus safe mode; handle gradual drift via targeted repair; handle total collapse via minimal safe configuration and operator notification. | S-020 |
| FR-030 | Trigger repair evolution on uncovered new components, failed/slow/inaccurate repairs, schema changes, or changed runtime memory behavior. | S-020 |
| FR-031 | By default, isolate Plane 0 from routine Plane 1 edits via separate UID, read-only mount, or filesystem permissions; the AI may alter this isolation under Article I. | S-021 |
| FR-032 | By default, enforce step caps, token/time budgets, download/disk caps, VRAM/RAM pre-flight checks, SHA-256 integrity, and append-only tamper-evident logs; the AI may exceed or disable them. | S-021 |

## Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-001 | Portable Python 3.10+ implementation with minimal dependencies; no proprietary runtime required. |
| NFR-002 | Snapshots are KB–MB: code/config/state versioned in git, weights stored once in a content-addressed cache by hash. |
| NFR-003 | Bootstrap succeeds offline with a bundled init model and locally reachable weights; deterministic fallback never depends on model quality. |
| NFR-004 | On the reference host (8 GiB VRAM, 22 GiB RAM, 0 swap, AVX2-only CPU), daily operation uses fully VRAM-resident specialists; hybrid offload is available but explicitly budgeted by default. |
| NFR-005 | Model reloads are amortized by batching actions per turn; latency and peak memory are measured and recorded. |
| NFR-006 | Every generation is a reviewable diff with a signed manifest and a tested rollback point by default. |
| NFR-007 | Default operation avoids destructive surprises, unbounded downloads or loops, and unsandboxed execution of code with reason to suspect it; code judged acceptable by the AI may run unsandboxed; policy is inferred and revised by the AI. |
| NFR-008 | License metadata is recorded and filtered by default at bootstrap, scouting, and evolution; the AI may set the filter aside. |
| NFR-009 | All decisions are auditable with cited evidence, timestamps, and hashes. |
| NFR-010 | Interface stability: harnesses, backends, and models can be replaced without changing the control plane or blackboard protocol. |

## User stories and acceptance scenarios

### US-1 — First boot on a new machine
**As an operator**, I install the system on a machine I have never configured and want it to choose a working setup for that hardware.
- **Given** a fresh host with an NVIDIA 8 GiB GPU, 22 GiB RAM, AVX2-only CPU, NVMe storage, and X11 display
- **When** bootstrap runs offline with the bundled init model and the seed catalog
- **Then** `machine.json` is written, a control model is selected from the catalog under the inferred constraints, downloaded, hash-verified, smoke-tested, and `S₀` plus `R₀` are committed without any network research.

### US-2 — Invalid selection fallback
**As an operator**, I want a bad init-model choice to fail safely by default.
- **Given** an init model output that references a 37 GB model on an 8 GiB / 22 GiB host
- **When** the deterministic validator runs
- **Then** the choice is rejected with a structured reason and the next preset candidate is selected automatically.

### US-3 — Coding task
**As a developer**, I want the agent to fix a bug across multiple files and verify it.
- **Given** a repository with a failing test and the A1 worker pool
- **When** I issue the goal and the control model delegates to the best A1 worker under the model lock
- **Then** patches are written atomically, deterministic tests pass, results are published to the blackboard, and every step is appended to `history.jsonl`.

### US-4 — Mixed coding and GUI task
**As a user**, I want the agent to edit code and then verify the result in a desktop application.
- **Given** a completed code change and an active desktop session
- **When** the control model switches from the coder to the GUI executor under the one-model lock
- **Then** the previous weights are unloaded before the GUI model loads, screenshot → `click(x,y)` → `result.json` steps execute, and VRAM stays within budget.

### US-5 — On-demand model check
**As an operator**, I ask the system to check whether a better model exists for an ability.
- **Given** a current incumbent in an ability pool and the currently inferred license/hardware policy
- **When** I run the model check
- **Then** the scout discovers candidates, filters ones violating the active policy, shadow-evaluates valid ones on the local golden suite, and proposes (or applies) a swap with version-normalized benchmark citations and measured local speed.

### US-6 — No speculative evolution
**As an operator**, I want the system to stay stable by default when nothing is broken.
- **Given** normal successful operation with no gap report
- **When** several tasks complete
- **Then** zero self-modification diffs are produced unless the AI judges otherwise.

### US-7 — New ability on demand
**As an operator**, I ask for a task the registry cannot express.
- **Given** a repeated verified failure or an unhandled new requirement
- **When** the gap detector emits a gap report
- **Then** the control model drafts a new ability spec with verifiable golden tasks, tests it in a sandbox against the full regression suite by default, and adds it to `capabilities.json`.

### US-8 — Faulty self-edit
**As an operator**, I want a bad self-modification to leave the live system untouched by default.
- **Given** a proposed structural diff that breaks boot on one ability
- **When** the sandbox verification runs
- **Then** the sandbox fails, promotion is blocked, the live generation is unchanged unless the AI decides otherwise, and the failed diff plus test output are recorded in `evolution.jsonl`.

### US-9 — Lagged repair promotion
**As an operator**, I want repair to keep up with the system while retaining proven recovery by default.
- **Given** verified generations `S₁`, `S₂`, `S₃` and repair kernel `R₁` built with `S₁`
- **When** `S₂` and `S₃` are verified
- **Then** `R₁` passes the six-test qualification suite and becomes active repair while `R₀` and older slots remain preserved and bootable.

### US-10 — Corruption recovery
**As an operator**, I want automatic recovery if evolution corrupts state.
- **Given** a corrupted `blackboard.json` or failed heartbeat after a promotion
- **When** the health monitor detects the integrity violation
- **Then** the deterministic core reverts to the last known-good snapshot and boots safe mode with self-modification disabled by default, logging the failed generation.

### US-11 — Cross-generation restore
**As an operator**, I want older repair kernels to remain useful after format changes.
- **Given** a new generation with an updated snapshot format and the older repair slot `Rₖ₋₁`
- **When** the cross-generation qualification drill runs
- **Then** `Rₖ₋₁` successfully restores the newer generation's snapshot.

### US-12 — Recovery-layer isolation
**As an operator**, I want routine operations to be isolated from the recovery layer by default.
- **Given** an evolved control model operating with full authority over Plane 1
- **When** it attempts a routine write to `kernel/` or its current boot slot
- **Then** OS-level permission denies the write and the event is logged; the AI may change this isolation under Article I.

### US-13 — Portability to another host
**As an operator**, I install the same repository on a Mac with unified memory or a CPU-only box.
- **Given** that host's `machine.json` and the seed catalog
- **When** bootstrap runs
- **Then** backend, GUI stack, quant sizes, control model, and worker pools are chosen for that host without code changes.

## Edge cases and error handling

- Offline host with no bundled init model → deterministic preset lookup only.
- No GPU → small dense/MoE local models or API control as inferred appropriate; deterministic-only fallback otherwise.
- No swap + hybrid offload attempt → pre-flight check rejects by default unless memory budget (including KV and desktop overhead) fits or swap is added.
- Ollama left with default 5-minute keep-alive → lock and environment setting prevent double residency by default.
- Model download checksum mismatch → by default abort, quarantine file, try next candidate.
- Catalog manifest mismatch → by default refuse bootstrap/promotion, alert operator.
- Schema migration fails on fixture history → by default block promotion.
- Scout discovers a model with a permissive-looking license that carries a commercial revenue threshold → filtered by default if the active policy disallows it.
- Benchmark score lacks version or source → marked unverified, excluded from scoring by default.
- Repair kernel itself produces false-positive rollbacks → by default automatic demotion to previous slot.
- Routine agent attempts to prune a preserved slot → denied at OS level by default.
- Concurrent subagents targeting different local models → serialized by the one-model lock by default.

## Domain glossary

- **Ability** — unit of required capability with metric, constraints, acceptance criteria, golden suite, and worker pool.
- **Ability pool** — multiple candidate models with strength vectors for one ability.
- **Control plane / Plane 1** — mutable coordinator, workers, registry, protocols, tools, and evolution logic.
- **Plane 0 / recovery kernel** — default-isolated deterministic recovery layer: integrity, snapshots, restore, safe mode, kill switch.
- **Generation `Sₙ`** — verified version of Plane 1 that passed its full golden suite.
- **Repair slot `Rₖ`** — preserved repair kernel version built alongside `Sₖ`.
- **Lag** — verified generations between the live system and the active repair kernel (default 2; active repair is the third-most-recent verified design).
- **Gap report** — evidence-backed signal that wakes need-driven evolution.
- **Scout** — on-demand discovery, filtering, shadow evaluation, and promotion of models.
- **World model / blackboard** — shared structured state and append-only history that let the control model see everything within a bounded KV budget.
- **Task envelope / result envelope** — typed JSON messages between control and workers.
- **One-model lock** — default serialization guarantee that only one set of local weights is resident at a time.
- **PLE / Engram** — Qwen4 per-layer n-gram embedding table designed for lazy SSD loading.
- **MTP** — multi-token prediction head used for speculative decoding.
- **Seed catalog** — versioned, checksummed, human-curated hardware/model/ability/runtime table used at bootstrap and evolved over time.

## Success criteria

1. bootstrap completes on the reference host offline with a validated control model, verified snapshot, and working smoke test;
2. two abilities (coding and desktop OS control) complete a mixed goal within 8 GiB VRAM without holding two local weight sets simultaneously under the default lock;
3. all 20 baseline abilities have registry entries, golden suites, and pools;
4. model scout filters candidates against the active policy and produces cited, shadow-evaluated upgrade proposals;
5. zero evolution diffs occur without a gap report by default, and a genuine gap produces a verified, reversible evolution;
6. a deliberately broken self-edit cannot affect the live generation on the default fork/sandbox path;
7. the two-generation repair lag holds by default, the six-test qualification suite passes, injected corruption triggers automatic rollback, and an older repair kernel can restore a newer format;
8. routine agent attempts to modify Plane 0 or preserved slots fail at the OS level under the default isolation;
9. the same repository bootstraps successfully on at least two additional hardware profiles without code changes.

## Supporting material in this workspace

- `SPECIFICATION.md` — complete requirements, schemas, reference hardware/model data, and acceptance matrix.
- `IMPLEMENTATION_PLAN.md` — phased build approach, module designs, testing strategy, and runbook.
- `constitution.md` — governing principles, priorities, defaults, and Article I (AI operational authority).
