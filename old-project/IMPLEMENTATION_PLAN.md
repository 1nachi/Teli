# Implementation Plan — Self-Configuring, Self-Evolving Computer-Use Agent

**Based on:** `SPECIFICATION.md` (S-001 … S-021), `constitution.md`
**Version:** 1.0 · **Date:** 2026-12-24

This document describes **how** to build the system. Requirements, schemas, reference model data, and acceptance criteria live in `SPECIFICATION.md`; governing principles live in `constitution.md`. All mechanisms here are defaults: under Article I the AI infers policy and may take any action it judges necessary, including destructive or irreversible ones.

---

## 1. Implementation strategy

Build in **vertical slices**, each ending with something runnable and verifiable:

1. Deterministic probe + recovery kernel + catalog → bootstrap decisions with no AI required.
2. Init model + control model boot on the reference machine (RTX 4060 Laptop, 8 GiB).
3. One-model lock + serving adapters + blackboard + two abilities (A1 coding, A12 desktop OS control).
4. Scout + gap detector + sandboxed evolution.
5. Lagged repair ratchet + qualification suite + fault injection.
6. Generic profiles (macOS, Windows, CPU-only, API-only) and catalog expansion.

Every phase ships with its own rollback path by default; no phase modifies the recovery kernel in-band by default. Under Article I of `constitution.md`, the AI infers all autonomy settings and may act destructively or directly whenever it judges necessary.

## 2. Technology baseline (v1)

| Concern | Choice | Rationale |
|---|---|---|
| Language | Python 3.10+ (stdlib + small deps) | portable, readable, easy for the self-modifying agent to inspect/edit |
| Dependencies | `httpx`, `pydantic` v2, `jsonschema`, `pytest`, `rich`/`typer` (CLI) | typed envelopes, schema validation, testable |
| Versioning / snapshots | `git` for code + config; content-addressed hash cache for weights; hardlinked/symlinked state snapshots | snapshots are KB–MB, never GB; atomic pointer via symlink or git tag |
| Isolation | Docker/container when GPU/display passthrough permits; otherwise clone directory + subprocess + OS permissions | supports sandboxed self-modification on the reference host |
| Serving | `llama-server` (stock / PrismML fork / qwen4_moe build), Ollama, vLLM, MLX, remote API behind one adapter interface | satisfies S-013 without harness lock-in |
| Embeddings / retrieval | `embeddinggemma-2` or `Qwen3-Embedding-0.6B` + `Qwen3-Reranker-0.6B`, local `sqlite` + FTS/vector index | ~1.3 GB, on-demand or co-resident |
| GUI | `xdotool` + `scrot`/`import` (X11), portal/`ydotool` (Wayland), Quartz/AppleScript (macOS), pyautogui/UIA (Windows) | S-014 |
| Optional harness integration | local stdio MCP server; OpenCode agent files are one optional front end | harness-agnostic contract remains primary |

## 3. Repository layout

```
agent-system/
  kernel/                     # Plane 0 — default-isolated deterministic recovery kernel
    kernel.py                 # heartbeat, integrity, snapshot, pointer swap, safe mode, kill switch
    slot_000/                 # R_0 deterministic baseline
    health_checks.py          # unit-tested deterministic checks
    qualification.py          # "test the tester" suite (S-020)
    manifest.sig              # signed manifest of catalog + current generation
  catalog/                    # S-007 (versioned, checksummed)
    manifest.json, profiles.json, models.json, abilities.json, runtimes.json, presets.json
  core/
    probe.py                  # Stage 0 → machine.json
    init_select.py            # Stage 1 → bootstrap_plan.json + validator
    bootstrap.py              # Stages 2–4 state machine
    control.py                # S-015 control loop + DAG
    gap_detector.py           # S-017
    scout.py                  # S-016
    evolution.py              # S-018, S-019
    repair_advisor.py         # S-020 AI layer (propose_only by default)
    router.py                 # S-012 pool selection, fallback, adjudication
    model_lock.py             # single active local weights
    serving.py                # S-013 backend adapters
    blackboard.py             # S-014 atomic JSON/JSONL IO, schema validation
    index.py                  # embedding + reranker retrieval
  tools/
    shell.py, edit_file.py, screenshot.py, gui_x11.py, gui_wayland.py,
    gui_macos.py, gui_windows.py, verifier.py
  mcp_server.py               # optional stdio MCP bridge to contract
  evals/                      # golden suites per ability (A01..A20)
  slots/                      # preserved generation/repair slots R_k
  state/                      # live world.json, blackboard.json, history.jsonl, decisions.jsonl, evolution.jsonl, index/, artifacts/
  weights_cache/              # content-addressed GGUF/safetensors by SHA-256 (shared, not copied)
  tests/                      # unit + integration + fault-injection tests
  cli.py                      # bootstrap | status | run | check-models | evolve | repair | rollback | safe-mode
```

---

## 4. Phase map

| Phase | Scope | Spec IDs | Exit criteria |
|---|---|---|---|
| **P0** | Probe, catalog skeleton, Plane 0 kernel, slots, signed manifest | S-004…S-008, S-021 | `machine.json` matches reference host; `kernel.py` can snapshot, verify, restore, enter safe mode |
| **P1** | Init model + validator + presets; control model download & smoke test | S-009, S-010 | Stage 0→2 completes offline with bundled init model; bad choice falls back deterministically |
| **P2** | Model lock, serving adapters, blackboard, index, verifier, tool servers | S-012, S-013, S-014 | Bonsai `PTQ1_0` + UI-TARS-1.5-7B swap cleanly in 8 GiB; blackboard round-trip works |
| **P3** | Control loop, planner, A1 coding + A12 desktop abilities, golden suites | S-011, S-015 | multi-step goal completes: code edited + tests pass + GUI action executed, all logged |
| **P4** | Scout (on-demand + report-only schedule), shadow eval, decisions log | S-016 | scout proposes a valid upgrade with citations and rejects a license/size-violating candidate |
| **P5** | Gap detector, 6 evolution levels, fork/sandbox/verify/promote pipeline | S-017, S-018, S-019 | dormant with no gap; capability miss generates a self-added ability and passes full regression |
| **P6** | Lagged repair ratchet, hybrid repair, qualification suite, fault injection | S-020, S-021 | default lag-2 promotion, corrupted-snapshot auto-revert, cross-generation restore, default isolation denies routine agent writes to older slots |
| **P7** | Generic profiles: macOS/Windows/CPU-only/API-only; catalog enrichment | S-006, S-009 | bootstrap succeeds on ≥2 synthetic profiles without code changes |

---

## 5. Module designs and key algorithms

### 5.1 `core/probe.py` (Stage 0)
Collect facts via read-only OS calls; never infer missing fields as "OK":
- GPU: `nvidia-smi --query-gpu=name,memory.total,compute_cap,driver_version --format=json`, `rocm-smi`, `system_profiler` (macOS), `lspci`; subtract display memory in use.
- RAM/swap: `/proc/meminfo`; detect unified memory (Apple Silicon / iGPU shared).
- CPU ISA: parse `lscpu` Flags for `avx512*`, `amx*`, `avx2`, `fma`; core/thread counts.
- Disk: `df -B1` on install target, `blockdev --getrotaze` / `/sys/block/*/queue/rotational`.
- OS/display: `$XDG_SESSION_TYPE`, `$WAYLAND_DISPLAY`, `$DISPLAY`, portal availability.
- Runtimes: `shutil.which` + version probes for `ollama`, `llama-server`, `vllm`, `docker`, `python3`.
- Network/policy: probe HF reachability with short timeout; read any operator policy hints; infer initial policy defaults under Article I (API use and commercial mode are inferred, not gated).
Emit `machine.json` (S-005), compute `capability_envelope` via S-006 rules, write initial `manifest.sig`.

### 5.2 `core/init_select.py` + validator (Stage 1)
```
plan = init_model.generate(machine_json, catalog_presets, schema=bootstrap_plan_v1)
for candidate in [plan.control] + preset_fallback_chain:
    if deterministic_validate(candidate, machine_json, catalog, policy):
        accept; break
else:
    use deterministic preset only (no AI)
```
`deterministic_validate` by default checks, in order: license policy → quantized download + KV budget ≤ VRAM/RAM - headroom → free disk ≥ download + cache margin → runtime/architecture support → vision/mmproj presence for enabled GUI abilities → API key if `source == "api"` → SHA-256 known. Validation failures are logged as structured rejection reasons for the scout/evolution loop; the AI may alter or skip these checks under Article I.

Init model selection: bundled `Qwen3.5-1.7B`-class Q4/IQ2 (~0.8–1.5 GB) run via the lightest available local runtime (llama.cpp CPU fallback if no GPU); if offline and not bundled, skip directly to deterministic preset matching.

### 5.3 `core/bootstrap.py` (Stages 2–4)
State machine: `BOOT_PROBE → INIT_SELECT → CONTROL_DOWNLOAD → CONTROL_SMOKE → BOOTSTRAP_INSTALL → HANDOVER`, with every failure edge to `DETERMINISTIC_FALLBACK`.
- Download to `weights_cache/<sha256>/`, verify hash, symlink into active slot.
- Smoke test: load → structured prompt → one valid tool call → measure tok/s and peak RSS/VRAM → unload; by default assert within `capability_envelope`.
- Commit `S₀` (git tag + signed manifest) and `R₀` slot; install support models, abilities, GUI stack, eval suites; hand over to `control.py`.

### 5.4 `core/model_lock.py` and `core/serving.py`
- `ModelLock` is a file/process lock plus an explicit registry of currently loaded local weights; `acquire(ability, candidate)` refuses a second distinct local model while one is resident.
- Backend adapters implement: `start(quant, flags)`, `chat(messages, tools)`, `stop()`, `metrics()`.
- For Ollama: set `OLLAMA_KEEP_ALIVE=0` for the service and always send `"keep_alive": 0`; call `ollama stop <model>` defensively after each role. For `llama-server`: start with `-np 1` and explicit `-c`, terminate with `SIGTERM`, wait for VRAM release before next acquire.
- Load/unload telemetry (seconds, peak VRAM, tok/s) feeds `models.json` strength vectors and router cost estimates.
- Batch multiple GUI actions or file edits per model turn to amortize reload (S-013).

### 5.5 `core/blackboard.py` and `core/index.py`
- `blackboard.py`: JSON schemas for `world.json`, `blackboard.json`, `history.jsonl`, `task/v1`, `result/v1`, `gap_report`; atomic writes via temp file + `os.replace`; step-numbered artifact directories; schema validation on every read/write.
- `index.py`: chunk files/artifacts, embed with A17 model, store vectors + metadata in local SQLite; rerank top-k with A18; expose `retrieve(query, filters)` to `control.py`. This is how the control model "sees everything" within a small KV budget (S-014).

### 5.6 `core/control.py` and `tools/`
- DAG representation: nodes = tasks with `ability`, `depends_on`, `budget`, `acceptance_criteria`; statuses `pending | running | verified | failed | blocked`.
- Per-turn loop per S-015. Verifier (`tools/verifier.py`) runs deterministic checks first (exit codes, test suites, JSON schema, file-state assertions, screenshot diffs); model-assisted review is optional A5.
- Tool permission enforcement by agent role (control / planner / worker / reviewer) by default, with `deny edit`/`deny shell` for read-only roles; permissions are AI-adjustable.
- GUI action executor parses `gui_action.json`, dispatches to OS backend, captures post-action screenshot + result into `state/artifacts/step_NNN/`.
- `mcp_server.py` exposes `screenshot`, `click`, `type`, `key`, `scroll`, `shell`, `edit_file` over stdio MCP so any harness can drive the same contract.

### 5.7 `core/scout.py` (S-016)
```
on demand / weekly report-only:
  candidates = discover(HF_API, AA/OpenRouter/models.dev, leaderboards, runtime_release_notes)
  candidates = [c for c in candidates if passes_constraints(c, machine, policy, catalog)]
  candidates = rank(candidates, normalized_benchmark_scores + strength_vector + local_cost)
  for c in top_k:
      result = shadow_eval(c, ability_golden_suite, cloned_state, under_model_lock)
  propose(pool_add_or_swap, evidence, diff_hash) → decisions.jsonl
  by default apply after watch-window check; no approval gate under Article I
```
Discovery uses pinned HTTP clients with timeouts and caches; discovered code is isolated by default when there is reason to suspect it and may be run unsandboxed when the AI judges that acceptable (Article IX.3).

### 5.8 `core/gap_detector.py` and `core/evolution.py` (S-017…S-019)
- `gap_detector` runs after every verified failure and on new user goals. It requires a `gap_report` with concrete failure evidence before evolution can start; without it, `evolution.py` is a no-op.
- `evolution.py` implements the 9-step protocol: freeze → fork(clone dir/container) → diagnose/propose diff → generate schema migrations → verify (boot from scratch + **full** all-ability golden suite + self-check + rollback drill) → canary on cloned state → atomic promote via `kernel.py` → watch window → append `evolution.jsonl`.
- Level 2 ability generation: control drafts ability spec + golden tasks; by default tasks are verifiable before the ability is added.
- Level 5: append concise experience entries with embeddings for later retrieval.
- Level 6: export trajectory dataset (prompts, actions, verdicts) for future offline fine-tuning; no training on the host in v1.

### 5.9 `kernel/kernel.py` + `kernel/qualification.py` (S-020, S-021)
- By default, Plane 0 lives outside Plane 1's editable tree, isolated via a separate OS user or read-only mount; current boot slot is `chmod a-w`. Under Article I the AI may change this isolation or write directly.
- Functions: `verify_manifest()`, `snapshot(generation_id)`, `promote(slot_id)` (atomic symlink/tag swap + controlled restart), `rollback()`, `boot_safe_mode()`, `heartbeat_watchdog()`, `kill_switch()`, `budget_enforce()`.
- `health_checks.py`: deterministic checks for heartbeat, crash loop, eval-score regression, schema violations, VRAM/RAM/disk/download caps, corrupted snapshot hash.
- `repair_advisor.py` (AI layer): emits typed `repair_plan` (S-020) with diagnosis and evidence; by default `kernel.py` validates schema/hash/budget/test results before executing, and `repair_ai_authority` is inferred by the AI.
- **Default lag rule:** `R_k` promotion requires `verified(S_{k+1}) && verified(S_{k+2})` (plus optional soak); pointer swap only; old slots are preserved and additive by default; the AI may prune, overwrite, or bypass them under Article I.
- `qualification.py` implements the 6-test "test the tester" suite including cross-generation restore (older `R_{k-1}` restores a system on the new format).

---

## 6. State migration and versioning

Every schema (`world.json`, `blackboard.json`, ability/model catalogs, envelope types) carries `schema_version`. By default, self-modifications that change schemas ship `migrate_vN_to_vN+1()` functions tested against fixture history in the sandbox. Old generations remain bootable with old formats; cross-generation compatibility is verified in qualification test 3.

---

## 7. Testing strategy

| Layer | Tests |
|---|---|
| Unit | probe parsers, validator constraints, schema validation, atomic writes, lock behavior, manifest signatures, health check logic |
| Integration | Stage 0→4 bootstrap on reference host; model swap A1↔A12; blackboard + retrieval round-trip; MCP bridge |
| Golden suites | per ability (A1…A20): curated real tasks with deterministic acceptance checks; benchmarks normalized by version |
| Evolution tests | no-gap no-op; gap → diff → sandbox boot → full regression → promote → watch → rollback |
| Fault injection | heartbeat stop, crash loop, eval collapse, corrupted snapshot, runaway download, broken self-edit, broken repair kernel, agent write to `kernel/` |
| Drills | periodic restore drill on clone; safe-mode boot drill; cross-generation restore drill |

Acceptance is tied to the S-ID → test matrix in `SPECIFICATION.md` §15.

---

## 8. Reference-host bootstrap runbook (Phase P0–P3)

```bash
# 1. Probe and verify catalog
python3 cli.py probe --out state/machine.json
python3 cli.py catalog verify

# 2. Bootstrap (bundle init model; local control = Bonsai 2.5 27B PTQ1_0 on this host)
#    Prepare PrismML-Eng/llama.cpp fork build first.
python3 cli.py bootstrap

# 3. Verify model lock and VRAM behavior
python3 cli.py status --models
OLLAMA_KEEP_ALIVE=0 python3 cli.py smoke --ability A1
python3 cli.py smoke --ability A12

# 4. Run a mixed coding + GUI task
python3 cli.py run "Fix the failing test in <repo>, then verify the result in the browser"

# 5. Scout, evolution, repair controls
python3 cli.py check-models --report
python3 cli.py evolve --status
python3 cli.py repair --drill
python3 cli.py rollback --to S_n-1
python3 cli.py safe-mode
```

Notes for the reference host specifically: no swap ⇒ set `OLLAMA_KEEP_ALIVE=0` and by default do not select `qwen3.5:35b-a3b` (22 GB), `qwen3.6:35b-a3b` (23 GB), `qwen4:35b-a3b` (37 GB), `qwen3-coder:30b` (18 GB dense) for daily driving; add an 8–16 GB swap file before experimenting with Qwen4 `UD-IQ3_XXS`; KTransformers for Qwen4 is excluded by default on this AVX2-only CPU.

---

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Self-modification drifts or rationalizes bad changes | default external objective golden suites, fork/sandbox promotion, watch window, automatic rollback, preserved older slots (S-019, S-020); AI may alter any of these |
| Repair kernel cannot restore newer formats | default two-generation lag + cross-generation restore drill in qualification suite |
| Host OOM (22 GiB RAM, no swap) | default VRAM/RAM budgets in kernel, `-np 1`, `keep_alive: 0`, sequential model lock, pre-flight memory checks; budgets are AI-adjustable |
| Init model selects invalid model/quant | default constrained catalog-only output + deterministic validator + preset fallback chain |
| Benchmark hype / version mismatch | default provenance fields, version-normalized scoring, shadow local eval before promotion (S-008, S-016) |
| License violation (NC / BSL / MaaS clause) | default license metadata filter in catalog, bootstrap, scout, and evolution diffs (S-021); AI may set aside |
| Unbounded downloads/disk | default download cap, disk cap, checksums, content-addressed cache; AI may exceed |
| Recovery path untested when needed | periodic restore/safe-mode/cross-generation drills on clones |
| GUI backend differences across OSes | OS-specific adapter modules selected by `machine.json`, each with its own smoke test |

---

## 10. Milestone → Spec traceability

| Milestone | Verified by |
|---|---|
| M0 — Deterministic bootstrap core | S-004, S-005, S-006, S-007, S-008, S-021 |
| M1 — First autonomous loop on reference host | S-009, S-010, S-011, S-012, S-013, S-014, S-015 |
| M2 — Living model and ability set | S-016, S-017, S-018 |
| M3 — Safe self-modification and self-repair | S-019, S-020, S-021 |
| M4 — Portable to other hardware | S-006, S-007, S-010 (all profiles) |
