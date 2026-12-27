# Self-Configuring, Self-Evolving Computer-Use Agent — Complete Specification

**Document ID:** `SPEC-001`
**Version:** 1.0
**Date:** 2026-12-24
**Status:** Complete baseline specification

---

## 0. Document boundaries

| Document | Scope |
|---|---|
| `SPECIFICATION.md` (this file) | **What** the system is: requirements, invariants, interfaces, data schemas, state machines, ability taxonomy, reference model/hardware data, acceptance criteria. |
| `IMPLEMENTATION_PLAN.md` | **How** to build it: phases, module layout, algorithms, commands, sequencing, test strategy, milestones mapped to spec IDs. |
| `constitution.md` | **Why** and by what governing principles decisions are made: values, priorities, defaults, and AI operational authority (Article I). |
| `speckit-input.md` | **Brief** for a spec-kit workflow: mission, scope, functional/non-functional requirements, user stories, acceptance scenarios, glossary, success criteria. |

Specification requirement IDs are `S-001` … `S-021`. Implementation phases reference them. Article I of `constitution.md` takes precedence over the default mechanisms specified here: the AI infers policy as it sees fit and may take any action it judges necessary, including destructive action.

---

## 1. System purpose and scope

### S-001 — Mission
Build a **hardware-generic, self-configuring, need-driven self-evolving agent system** that combines Claude-Code-like software engineering with full-computer (GUI/desktop) automation, is not bound to any single model vendor, runtime, or harness, and can repair itself after faulty evolution.

### S-002 — Core architectural properties
1. **Hardware-generic bootstrap:** on installation the system probes the host, selects an init model, selects the control model from a versioned seed catalog, downloads it, and configures all remaining components for that machine.
2. **Capability-first:** the system is organized around *abilities* (what it must do), not around specific models or harnesses.
3. **Many agents, few active weights:** agents are prompts + tools + permissions + context slices; only one set of model weights is active at a time (sequential hot-swap), while storage is the only practical cap on the number of models/agents.
4. **Control plane / execution plane split:** a control model owns the global world model, decomposes goals, routes work to ability pools, and adjudicates results; workers execute bounded tasks.
5. **Pool-based worker selection:** each ability holds multiple candidate models with strength vectors; routing is task-level, with fallback chains and optional adjudication.
6. **Harness-agnostic:** all interaction goes through a typed task/result contract and a file blackboard; any harness (custom Python core, OpenCode, Mistral Vibe, OpenHands, Aider, Cline, UI-TARS-desktop, Agent-S, cua, NOCA, or future ones) may implement the contract.
7. **On-demand, need-driven evolution:** evolution is dormant until a verified gap report shows the system is missing something required.
8. **Full self-modifiability under a lagged ratchet (default):** every part of the system — architecture, protocols, prompts, schemas, pools, tools, eval suites, evolution policy, and the repair mechanism itself — can be changed; by default repair evolves behind a two-generation lag with preserved older slots.
9. **Default root of trust:** a deterministic recovery kernel owns integrity, snapshots, atomic restore, safe mode, and the kill switch, isolated from routine Plane 1 edits by default; subject to Article I, the AI may alter, bypass, or replace it when it judges necessary.

### S-003 — Scope boundaries
- **In scope:** hardware probing; catalog-driven bootstrap; control/planner/worker orchestration; terminal/file/code editing; desktop GUI control; browser automation; screenshot/document understanding; codebase retrieval; model scouting; need-driven evolution; self-modification; self-repair; package/artifact distribution; license and budget enforcement; audit logging.
- **Out of scope (v1):** training/fine-tuning weights on the host (trajectory collection only), voice I/O as a core ability, mobile/Android control as a core ability, multi-host distributed serving. All three are representable as optional ability entries in the catalog.

---

## 2. Reference environment and host profile

### S-004 — Reference machine (measured 2026-12-24)
This is one hardware profile, not a hard requirement of the system.

| Component | Measured value | Consequence |
|---|---|---|
| GPU | NVIDIA GeForce RTX 4060 Laptop GPU, **8188 MiB VRAM**, Ada SM_89 (compute cap 8.9), 55 W power limit, driver 595.112.07 / CUDA 13.2; GNOME desktop uses ~134 MiB | ~8.0 GiB usable; FP8/NVFP4-capable architecture; no multi-GPU |
| RAM | **22 GiB** total, ~19 GiB free, **0 B swap** | hard ceiling for hybrid offload; no safety net |
| CPU | AMD Ryzen 7 7435HS, 8 cores / 16 threads, **AVX2 + FMA only** (no AVX-512, no AMX), 16 MB L3, max 3100 MHz | CPU-offloaded MoE bandwidth-bound; KTransformers' fast AMX path unavailable |
| Disk | NVMe (`rotational=0`), **352 GB free** | adequate for lazy-loaded engram tables and a model cache; not unlimited |
| Display | X11/Xwayland (`card1`, `card1-DP-1`, `card1-HDMI-A-1`, `card1-eDP-1`, `renderD128`) | `xdotool` + `scrot`/`import` viable; Wayland-native apps need portal/`ydotool` |
| Installed runtimes | Ollama 0.40.25, Python 3, Docker, Ghidra 12.1.4 + JDK 21 | no standalone `llama-server` initially |
| Ollama models on disk | `qwen3.5:9b` (6.6 GB), `qwen3-coder:30b` (18 GB), `qwen3-vl:8b-instruct` (6.1 GB), `qwen3-vl:8b` (6.1 GB), `deepseek-r1:8b`, `qwen3:8b` | zero-download fallback pool |
| Existing config | `~/.config/opencode/opencode.jsonc` with `rea` MCP server (Ghidra/JAVA_HOME env) | optional harness integration |

### S-005 — `machine.json` schema (Stage 0 output)
```json
{
  "schema_version": 1,
  "host_id": "opaque-local-id",
  "probed_at": "2026-12-24T17:26:13Z",
  "gpu": [
    {
      "name": "NVIDIA GeForce RTX 4060 Laptop GPU",
      "vram_mib": 8188,
      "compute_capability": "8.9",
      "vendor": "nvidia",
      "fp8": true,
      "nvfp4": false,
      "power_limit_w": null,
      "display_in_use_mib": 134
    }
  ],
  "memory": {
    "total_gib": 22,
    "free_gib": 19,
    "swap_gib": 0,
    "unified": false
  },
  "cpu": {
    "model": "AMD Ryzen 7 7435HS",
    "cores": 8, "threads": 16,
    "isa": ["avx2", "fma"],
    "avx512": false, "amx": false,
    "l3_mib": 16
  },
  "storage": {
    "free_gb": 352,
    "type": "nvme",
    "rotational": false
  },
  "os": {
    "family": "linux", "distribution": "ubuntu",
    "display_server": "x11", "session": "xwayland",
    "wayland_portal": false
  },
  "runtimes": {
    "python3": true, "docker": true,
    "ollama": "0.40.25",
    "llama_server": false, "vllm": false, "mlx": false
  },
  "network": {
    "huggingface_reachable": true,
    "api_keys_present": [],
    "offline_only": false
  },
  "policy_inferred_defaults": {
    "local_only": false,
    "allow_api_control": true,
    "commercial_use": false,
    "self_modification_approval": "ai_inferred",
    "repair_ai_authority": "ai_inferred",
    "max_download_gb": 40
  },
  "capability_envelope": {
    "tier": "gpu-8gb-avx2-laptop",
    "fully_resident_budget_gib": 8.0,
    "kv_headroom_gib": 1.5,
    "hybrid_offload_ram_gib": 22,
    "fast_cpu_moe": false,
    "lazy_ssd_offload": true
  }
}
```

`policy_inferred_defaults` records the starting values inferred by the AI; it is revised by the AI as it sees fit under Article I and is not an approval gate.

### S-006 — Hardware tiers and generic adaptation rules
| Tier | Envelope | Adaptation |
|---|---|---|
| `cpu-only` | no GPU, 8–32 GB RAM | small 1–4B dense or heavily quantized MoE; API control model if allowed; deterministic-only fallback if not |
| `gpu-4to6gb` | 4–6 GiB VRAM | ≤4 GB resident models; no co-resident embedding; GUI executor swapped in |
| `gpu-8gb-avx2` | ~8 GiB VRAM, AVX2 CPU, ≤24 GB RAM (reference machine) | fully VRAM-resident specialists preferred; no swap ⇒ strict memory budgets; hybrid offload only for occasional tasks with swap file added |
| `gpu-12to24gb` | 12–24 GiB VRAM | 24B–35B models at 3–4 bit resident, or MoE with CPU offload; embedding/reranker may co-reside |
| `gpu-24to48gb` | 24–48 GiB VRAM | 35B–70B resident, MoE partial offload |
| `gpu-48gb-plus` | ≥48 GiB VRAM | large MoE / frontier-class open weights, multi-worker concurrency permitted |
| `mac-unified` | Apple Silicon unified memory | MLX backend; PLE/engram SSD offload supported; memory = shared RAM+VRAM |
| `api-only` | weak host + API key/free tier | remote control + remote workers; host runs only tools, GUI action layer, and recovery kernel |

Rules:
- **Unified memory** uses a single RAM+VRAM budget; **discrete GPU** tracks VRAM and host RAM separately.
- **AVX-512/AMX** enables KTransformers' fast CPU-MoE kernel; **AVX2-only** excludes it and favors GPU-resident weights.
- **NVMe + ≥16 GB RAM** enables lazy SSD offload of n-gram embedding tables (e.g. Qwen4 PLE); HDD does not.
- **OS/display server** selects the GUI action backend (S-009).
- **License and autonomy policy** inferred by the AI acts as the default filter on catalog lookups, scouting decisions, and evolution diffs; the AI may change or override it under Article I.

---

## 3. Seed catalog ("genome") specification

### S-007 — Catalog structure and integrity
The repository ships a versioned, checksummed, human-curated catalog so bootstrap is a **lookup, not open-ended research**. The catalog is editable by the evolution pipeline under the same fork→verify→lag→promote discipline as any other component.

| File | Contents |
|---|---|
| `catalog/manifest.json` | catalog version, timestamp, SHA-256 of every other catalog file, source citations |
| `catalog/profiles.json` | hardware archetypes → capability envelopes and constraint defaults |
| `catalog/models.json` | model records (below) |
| `catalog/abilities.json` | ability definitions, metrics, constraints, ranking rules |
| `catalog/runtimes.json` | backend install recipes, required builds/flags, OS GUI stacks |
| `catalog/presets.json` | precomputed profile → control model + initial worker pools |

`manifest.json` is verified by the deterministic recovery kernel before bootstrap and before any catalog-driven promotion.

### S-008 — `catalog/models.json` record schema
```json
{
  "id": "prism-ml/Ternary-Bonsai-2.5-27B-GGUF",
  "family": "Bonsai 2.5",
  "created": "2026-xx-xx",
  "architecture": "ternary 27B dense",
  "params_total_b": 27,
  "params_active_b": 27,
  "license": "Apache-2.0",
  "modalities": ["text"],
  "vision": false,
  "native_context": 262144,
  "tool_calling": true,
  "strength_vector": {
    "repo_patching": 0.95, "terminal": 0.9, "tool_calling": 0.95,
    "gui_grounding": 0.0, "long_context": 0.8, "low_latency": 0.85
  },
  "benchmarks": [
    {"name": "SWE-bench Verified", "version": "public", "score": 75.6,
     "source": "vendor card", "as_of": "2026-12-24"}
  ],
  "quants": [
    {"name": "PTQ1_0", "file_gb": 5.93, "bpw": 1.76,
     "runtime": "PrismML-Eng/llama.cpp fork", "kv_budget_gb": 1.5,
     "flags": ["-ngl", "99", "-fa", "on", "-c", "16384", "-np", "1", "--min-p", "0"],
     "sha256": null}
  ],
  "extras": [{"name": "mmproj-Q8_0.gguf", "file_gb": 0.63, "optional": true}],
  "runtime_requirements": {"min_llama_cpp_build": "PrismML fork", "cpu_isa": ["avx2"]},
  "notes": "PTQ1_0/PQ2_0 need PrismML fork; Q2_0 (7.67 GB) runs on stock llama.cpp b11556+"
}
```

**Benchmark provenance rules (default):**
- Every benchmark score carries `name`, `version`, `score`, `source` (`vendor` / `third-party` / `local eval`), and `as_of` date.
- **Benchmark comparison rule (default):** raw scores are not compared across benchmark versions or harnesses. Explicitly distinct: `OSWorld` (original 369 tasks) vs `OSWorld-Verified` (Jul 2025, 300+ fixes, AWS ~1 h) vs `OSWorld 2.0` (2026-06-26) vs `OSWorld V2.1` (2026 model cards) vs `OSWorld-G` (grounding-only); `Terminal-Bench 2` vs `2.1` vs `4.0` vs `4.1`; `SWE-bench Verified` vs `SWE-bench Pro` vs `DeepSWE v1.1`; Artificial Analysis Intelligence Index vs vendor-reported numbers.
- Scores without version/source are marked `unverified` and by default do not drive promotion.

### S-009 — Reference catalog data snapshot (as of 2026-12-24)

#### Artificial Analysis Intelligence Index excerpt (Dec 2026)
Claude Opus 5.6 max 65 · Claude Fable 5.2 max 62 · GPT-6.3 Astra max 61 · Gemini 4 Neon xhigh 59 · Claude Sonnet 5.6 max 59 · Gemini 4 Carbon high 55 · GPT-6.2 Sol max 54 · Muse Wonder Full Max 46 · Kimi K3.2 Flash Max 44 · MiniMax-M4 Max 43 · Kimi K3.1 Pro Max 43 ($4.55/task) · Muse Wonder Max 40 · DeepSeek V4.1 Flash 1214 Max 40 ($1.17/task) · Qwen4 Max 39 · SubQ Savant 1.5 38 · Muse Ember 1.1 Max 37 (~$0.0932/task) · GLM-5.4 Max 37 · Mistral 5 Flash Max 37 · Tencent Hy4 32 · Muse Glimmer 1.5 Xhigh 31 · Ling 3.2 Flash 30 · GPT-6 Luna Max 24 · Qwen4 35B A3B Xhigh 24 · Solar Mini 4.5 23 · Tencent Hy4 Flash 22.

#### Frontier / unrestricted open weights
| Model | Specs | Benchmarks | License / notes |
|---|---|---|---|
| `moonshotai/Kimi-K3.1-Pro` | 2.8T total / 104B active, MXFP4 QAT, 1.56 TB | Terminal-Bench 4.0 65.7, DeepSWE v1.1 75.5, OSWorld V2.1 79.6, AA 43 | modified MIT with MaaS >$20M clause |
| `deepseek-ai/DeepSeek-V4.1-Flash-1214` | 552B + 196B Engram, 8B/16B active, 510 GB | OSWorld V2.1 **83.3**, Terminal-Bench 4.1 61.1, AA 40.6 | MIT; cheapest frontier-class serving |
| `meta-models/Muse-Glimmer-1.5-30B` | 30B | AA 31 | practical single-box option |
| `Qwen/Qwen3.8-27B` | 27B | — | practical single-box option |

#### API-only model
`opencode/big-pickle`: hosted free stealth model; no published weights, architecture, or license; reachable via `/connect` → OpenCode or `OPENCODE_API_KEY`; data from the free period may be used to improve it. Suitable as a zero-VRAM control/arbiter if the user permits API use.

#### Fully VRAM-resident ≤8 GiB (recommended for the reference machine)
| Model | Quant & size | Benchmarks | Runtime / license |
|---|---|---|---|
| `prism-ml/Ternary-Bonsai-2.5-27B-GGUF` | `PTQ1_0` **5.93 GB** (1.76 bpw, 262K ctx), optional `mmproj-Q8_0` 0.63 GB; `Q2_0` 7.67 GB | SWE-bench Verified **75.6**, Terminal-Bench 2.1 **60.1** | `PTQ1_0`/`PQ2_0` need PrismML-Eng/llama.cpp fork; `Q2_0` runs on stock llama.cpp b11556+; strongest agentic model under 10 GB |
| `ByteDance-Seed/UI-TARS-1.5-7B` | `Q4_K_M` **4.68 GB** + `mmproj-Q8_0` **0.86 GB** | OSWorld 100-step **42.5**, ScreenSpot Pro **61.6** | Apache 2.0; outputs click/type coordinates directly |
| `Hcompany/Holo2-8B` | `Q4_K_M` **5.0 GB** + mmproj **0.8 GB** | OSWorld **39.9**, WebVoyager **80.2** | **Apache 2.0** (only `Holo2-30B-A3B` is CC-BY-NC-4.0) |
| `Hcompany/Holo2-4B` | size to verify in catalog before use | — | Apache 2.0; fast/light GUI option |
| `qwen3.5:9b` / `qwen3-vl:8b-instruct` | 6.6 GB / 6.1 GB | — | already installed on reference machine; zero-download fallback |
| `Qwen/Qwen3-Reranker-0.6B`, `google/embeddinggemma-2` / `Qwen/Qwen3-Embedding-0.6B` | 0.6 GB / 740M / 0.6B | embeddinggemma-2: MTEB multilingual v2 61.36, MTEB code v1 78.68 | Apache 2.0; support models |

Other GUI candidates to evaluate: `OpenGVLab/ZeroGUI-OSWorld-7B` (Apache 2.0), `DanielYanCua/OSWorld-9B-ADM` (Apache 2.0, 2026-12-09), `Hobbylm/hobbylm-1B-computer-use` (Apache 2.0 LoRA on HobbyLM-1B Instruct whose base is BSL 1.1 with non-commercial production grant; Mac-specific).

#### Hybrid-offload ≤50B small-active models
| Model | Quant & resident size | Benchmarks | Notes |
|---|---|---|---|
| `Qwen/Qwen3.5-35B-A3B` | `UD-IQ2_XXS` 10.7, `UD-IQ3_S` 13.6, `UD-IQ3_XXS` ~13.1, `UD-IQ4_XS` 17.5, `Q4_K_M` 22.0 GB + `mmproj-F16` 0.9 | OSWorld-Verified **54.5**, ScreenSpot Pro **68.6**, AndroidWorld 71.1, SWE-bench Verified **69.2**, Terminal Bench 2 40.5, τ²-Bench 81.2, BFCL v4 67.3, OCRBench 91.0 | Apache 2.0; 35B/3B VLM MoE, 262,144 native / 1M extensible; `-cmoe --moe-cache-mib 1024`; AA marks deprecated in favor of Qwen3.6 |
| `Qwen/Qwen3.6-35B-A3B` | `UD-IQ1_M` 10.0, `UD-IQ2_XXS` 10.8, `UD-IQ4_XS` 17.7, `UD-Q4_K_M` 22.1, `MXFP4_MOE` 21.7 GB + mmproj 0.9; Ollama tag 23 GB | SWE-bench Verified 73.4, Terminal-Bench 2.0 51.5 (vs Qwen3.5 70.0 / 40.5) | Apache 2.0; 35B/3B VLM MoE, 262,144 / 1,010,000 ctx; Unsloth recommends ≥128K ctx |
| `thinkingmachines/Inkling-2-Mini` | — | best coding in class | — |
| `Hcompany/Holo2-30B-A3B` | — | best GUI grounding in class | CC-BY-NC-4.0 (non-commercial) |
| `mistralai/Devstral-Small-2-24B-Instruct-2512` | ~14–16 GB at Q4 | SWE-bench Verified 68.0, Multilingual 55.7, Terminal Bench 2 22.5 | Apache 2.0; 24B; pairs with Mistral Vibe CLI |

#### Long-context / SSD-offload engram model
`Qwen/Qwen4-35B-A3B` (created 2026-12-03, 11,556 likes, Apache 2.0, image-text-to-text):
- **Architecture:** 35B main / 3B active (HF blog ≈3.8B active), 256 routed experts (8 routed + 1 shared), 40 layers of `10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE))`, 4 residual streams, QSA budget 512 blocks / 2048 tokens, native 1,048,576 context, plus **~20.5B PLE (per-layer n-gram embedding, 10M bigrams/trigrams at layer 2, 16 row lookups/token)** and 2B MTP ⇒ ≈56B total. `reasoning_effort`: xhigh/high/low/off.
- **Benchmarks:** AA Intelligence Index **24** (xhigh) / 14 non-reasoning; AutomationBench-AA v1.5 **49.1**; Terminal-Bench 4.1 **21.7** (Unsloth 21.2); FrontierCode-AA 2.0 16.1; MMMU-Pro 76; GDP.pdf v1.1 31.4; AA-Briefcase v1.1 1489; DeepSWE v1.1 **61.8**; NL2Repo 51.7; ~278k output tokens/task, 33.1M input tokens/task; API $0.06 in / $0.36 out per 1M. **No published OSWorld or GUI-grounding score**; vision is document/chart VQA (~88% ChartQA/DocVQA/TextVQA per Unsloth).
- **Unsloth Dynamic v3.1 GGUF sizes:** constant **11.5 GB PLE shard** (IQ4_NL), lazy-loaded from SSD; `UD-IQ1_S` 21.3 GB download / 9.8 GB resident (89.6% BF16); `UD-IQ1_M` 22.3 / 10.8 (93.4%); `UD-IQ2_XXS` 23.4 / 11.9 (93.6%); `UD-IQ2_XS` 24.5 / 13.0 (93.8%); `UD-IQ2_S` 25.5 / 14.0 (94.7%); `UD-IQ3_S` 29.8 / 17.2 (94.8%); `UD-IQ4_XS` 32.0 / 20.5 (95.2%); `UD-Q4_K_M` 35.2; `UD-Q8_K_XL` 52.0; `mmproj-F16` 0.9; MTP sidecars 0.2–3.8 GB. Unsloth hardware table (RAM+VRAM): 1-bit 10–11 GB, 2-bit 12–16 GB, 3-bit 17–19 GB, 4-bit 21–25 GB, 5-bit 26–28 GB, 6-bit 29–31 GB, 8-bit 41 GB; "3-bit GGUFs run on 18GB RAM, with 20GB engram on SSD".
- **ggml-org GGUF:** Q2_K ≈28.3 GB, Q4_K_M ≈33.8 GB, Q8_0 ≈51.5 GB; 20B PLE at IQ4_NL lazy-loaded under default `--lazy-mode auto`.
- **Serving:** requires `qwen4_moe` llama.cpp support (ggml-org/llama.cpp PR #33626); flags `--load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU -ngl 99 -cmoe --moe-cache-mib 1024 -c 32768 -np 1 -fa on`; MTP `--spec-type draft-mtp --spec-draft-n-max 3` (+22% on M5 Q4); low-bit sampling `min_p=0.01`, `presence_penalty=1.5` to avoid looping. KTransformers Qwen4 path is **text-only** and needs ~50+ GiB host RAM (30 GiB FP8 routed experts + 19.07 GiB pinned FP8 PLE) with `kt_kernel.qwen4_moe` and `sglang.srt.models.qwen4_moe` — not an 8 GiB path. vLLM/SGLang BF16 on 1× H200 141 GB ≈330/260 tok/s single request. Ollama `qwen4:35b-a3b` is **37 GB** and unsuitable for 8 GiB / 22 GiB RAM.

#### Serving/backend facts to encode in `catalog/runtimes.json`
- llama.cpp: `-lzm/--lazy-mode on|auto` (on-demand reading of per-layer embeddings from disk, requires mmap; `auto` = on where supported), `-cmoe/--cpu-moe`, `-ncmoe/--n-cpu-moe N`, `--moe-cache-mib`, `-ot` tensor override, `-ngl`, `-fa`, `-np 1`, `-c`.
- Ollama: default `keep_alive` = **5 minutes**; immediate unload via API `"keep_alive": 0`, service-wide `OLLAMA_KEEP_ALIVE=0`, or `ollama stop <model>`. Modelfile supports `FROM` (GGUF or shards), `PARAMETER`, `TEMPLATE`, `SYSTEM`, `LICENSE`, `MESSAGE`, `REQUIRES`, `CAPABILITY` (no `ADAPTER`/`mmproj` directive — external GGUF + mmproj needs `llama-server`). Ollama downloaded sizes: `qwen3.5:35b-a3b` 22 GB, `qwen3.6:35b-a3b` 23 GB, `qwen4:35b-a3b` 37 GB.
- OpenCode (as one optional harness): auto-discovers Ollama (127.0.0.1:11434), LM Studio (1234), vLLM at local defaults; `ollama/<tag>` provider IDs; agent files `.opencode/agents/<name>.md` with frontmatter `description`, `mode: subagent|primary`, `model`, `permissions` (`{action, resource, effect}`), `steps`, `hidden`, `color`, `disabled`, `request`; built-in `build` and `plan` agents; MCP servers in `opencode.jsonc` (`type: "local"`, `command`, `enabled`, `environment`).
- OSWorld benchmark facts: 369 tasks (361 excluding 8 Google Drive tasks), real Ubuntu/Windows/macOS VMs, screenshot + click/type actions, execution-based state check; human 72.36% vs best model 12.24% (2024 paper); OSWorld-Verified (Jul 2025) fixed 300+ issues, AWS ~1 h; OSWorld 2.0 2026-06-26, V2.1 in 2026 cards; OSWorld-G is grounding-only.

---

## 4. Bootstrap specification (Stages 0–4)

### S-010 — State machine
```
BOOT_PROBE → INIT_SELECT → CONTROL_DOWNLOAD → CONTROL_SMOKE
   → BOOTSTRAP_INSTALL → HANDOVER → [normal operation: SCOUT / EVOLVE / REPAIR]
                 ↘ any failure → DETERMINISTIC_FALLBACK → BOOT_PROBE
```

#### Stage 0 — Deterministic probe (= `R₀`)
Runs with **no AI**. Writes `machine.json` (S-005), checks the catalog manifest signature, verifies free disk and permissions, and initializes the signed file manifest and first snapshot slot. This is the first instance of the recovery kernel and exists before any model is downloaded.

#### Stage 1 — Init model + constrained selection
- **Init model:** 1–2B instruction model in Q4/IQ2 (~0.8–1.5 GB), bundled with the installer for offline first boot or downloaded when online; if neither, deterministic preset lookup is used. By default it matches `machine.json` + catalog entries to a structured `bootstrap_plan.json` and does not invent models or quants; the AI may depart from this under Article I.
- **Selection constraints (validated deterministically by default):** VRAM/RAM fit with KV headroom; disk space for download + cache; license policy; runtime/architecture support (including CPU ISA and `qwen4_moe`/PrismML fork requirements); vision/mmproj presence for GUI abilities; API key presence if API control is selected; self-modification and autonomy policy.
- **Output schema:**
```json
{
  "schema_version": 1,
  "host_id": "...",
  "control": {
    "source": "local" | "api",
    "model": "...", "quant": "...", "endpoint": "...",
    "reason": "...", "evidence": ["catalog:...", "machine:..."]
  },
  "runtime": ["llama.cpp build ...", "..."],
  "support_models": ["embeddinggemma-2", "Qwen3-Reranker-0.6B"],
  "abilities": [{"id": "coding", "pool": ["..."], "enabled": true}],
  "gui_stack": {"display": "x11", "screenshot": "scrot", "input": "xdotool"},
  "safety": {"license_policy": "...", "budgets": {...}}
}
```
- Invalid output → by default deterministic rejection and fall-through to the next preset/candidate.

#### Stage 2 — Control model acquisition and smoke test
1. Verify SHA-256 and license metadata against catalog.
2. Download to content-addressed cache (by hash, never duplicated per snapshot).
3. Launch via selected backend under the one-model lock.
4. **Smoke test:** model loads within memory budget; responds to structured prompt; emits a valid tool call; measured tok/s and peak VRAM recorded; shutdown/unload works.
5. Failure → deterministic fallback to next candidate in preset order.
6. Success → commit generation `S₀` with verified snapshot and repair slot `R₀`.

#### Stage 3 — Install remaining components
From the catalog: runtime/backends and required flags; support embedding + reranker (omitted on tiny hosts); ability registry and initial worker pools (2–4 candidates per ability); GUI stack matched to OS/display; initial golden evaluation suite; Plane 0 repair slots and the `S₀` snapshot.

#### Stage 4 — Handover
Control model becomes the active controller; the catalog becomes live `capabilities.json` and `models.json`; scout, gap detector, evolution engine, and lagged repair ratchet activate.

---

## 5. Capability taxonomy (all abilities)

### S-011 — Ability registry
Each ability has an ID, description, metric(s), constraints, acceptance criteria, golden task suite, and worker pool. Every worker has a strength vector; routing uses task traits + measured runtime cost.

#### A. Agent cognition

| ID | Ability | Metric | Reference-machine best fit | Unrestricted / API ceiling |
|---|---|---|---|---|
| A1 | **Repo-scale software engineering** (multi-file edits, refactoring, PRs) | SWE-bench Verified / Pro, DeepSWE v1.1 | Bonsai 2.5 27B `PTQ1_0` 5.93 GB (75.6 / 60.1 TB2.1); zero-download fallback `qwen3.5:9b` 6.6 GB | Kimi K3.1 Pro (DeepSWE 75.5, AA 43); DeepSeek-V4.1-Flash-1214 |
| A2 | **Terminal / shell / DevOps execution** | Terminal-Bench 4.1 / 2.1 | Bonsai 2.5 27B; offload option Qwen3.6-35B-A3B `UD-IQ3_XXS` (~13 GB) | Kimi K3.1 Pro (TB4.0 65.7); DeepSeek-V4.1-Flash (TB4.1 61.1) |
| A3 | **Long-horizon planning & decomposition** (manager) | multi-step task success | same coder weights with planner prompt, or free API `opencode/big-pickle` (zero VRAM, no reload) | Claude Opus 5.6 (AA 65), GPT-6.3 Astra (61) |
| A4 | **Tool calling / API use / structured output** | BFCL v4, τ²-Bench | Bonsai 2.5 27B or `qwen3.5:9b`; Qwen3.5-35B-A3B offloaded (τ²-Bench 81.2, BFCL v4 67.3) | Kimi K3.1 Pro, DeepSeek-V4.1-Flash |
| A5 | **Code review / bug finding / regression spotting** | review recall / human eval | same coder weights, read-only prompt + denied `edit`/`shell` (no extra model) | Kimi K3.1 Pro, Claude Opus 5.6 |
| A6 | **Test generation & log/trace debugging** | test pass rate, failure localization | Bonsai 2.5 27B; alternative Devstral-Small-2-24B (SWE-bench Verified 68.0, ~14–16 GB Q4 → offload) | Kimi K3.1 Pro, Qwen4 / DeepSeek V4.1 |
| A7 | **Hard reasoning / architecture decisions** | HLE, GPQA, AA index | Bonsai 2.5 or Qwen3.5-35B-A3B offloaded (GPQA 84.2) | Claude Opus 5.6, Gemini 4 Neon, Kimi K3.1 Pro |
| A8 | **Context compaction / memory / summarization** | long-context recall (AA-LCR, LongBench v2) | deterministic truncation + structured notes in files; small local model only for semantic compression | long-context API (1M) |
| A9 | **Routing & trivial turns** | classification accuracy / latency | pure code/rules first; if ML needed, 1B classifier (~1 GB resident) | not worth an API call |
| A10 | **Security / binary & reverse-engineering assistance** (REA + Ghidra MCP present on reference host) | decompilation comprehension, vuln triage | Bonsai 2.5 27B (text-only, GPU-resident) | Claude Opus 5.6, Kimi K3.1 Pro |

#### B. Computer use / GUI

| ID | Ability | Metric | Reference-machine best fit | Unrestricted / API ceiling |
|---|---|---|---|---|
| A11 | **Visual UI grounding** ("click the Save button") | ScreenSpot Pro, ScreenSpot v2 | UI-TARS-1.5-7B `Q4_K_M` + `mmproj-Q8_0` (4.68+0.86 GB, ScreenSpot Pro 61.6); Holo2-8B `Q4_K_M` + mmproj (5.0+0.8 GB, Apache 2.0) | Holo2-235B-A22B; Qwen3.5-35B-A3B (ScreenSpot Pro 68.6) |
| A12 | **End-to-end desktop OS control** (multi-app state changes) | OSWorld V2.1 / Verified (never cross-compare versions) | UI-TARS-1.5-7B (OSWorld 100-step 42.5), Holo2-8B (39.9); candidates: ZeroGUI-OSWorld-7B, OSWorld-9B-ADM | DeepSeek-V4.1-Flash-1214 (OSWorld V2.1 **83.3**, MIT), Kimi K3.1 Pro (79.6) |
| A13 | **Browser / web automation** | WebArena, WebVoyager, Mind2Web | Holo2-8B (WebVoyager 80.2) | DeepSeek-V4.1-Flash, Holo2-235B |
| A14 | **Screenshot / OCR / document / chart reading** | OCRBench, DocVQA, ChartQA | `qwen3-vl:8b-instruct` 6.1 GB (installed); HobbyLM-1B computer-use as tiny experiment | Qwen3.5-35B-A3B (OCRBench 91.0), Qwen4-35B-A3B (MMMU-Pro 76) |
| A15 | **Android / mobile control** *(optional catalog entry)* | AndroidWorld | no strong ≤8 GiB pick yet | Qwen3.5-35B-A3B (AndroidWorld 71.1) |
| A16 | **Video / temporal UI understanding** *(optional)* | screen-recording QA | not solved well locally | frontier VLMs |

#### C. Supporting models

| ID | Ability | Model | Size | Notes |
|---|---|---|---|---|
| A17 | **Codebase retrieval (embeddings)** | `google/embeddinggemma-2` or `Qwen/Qwen3-Embedding-0.6B` | 740M / 0.6B | Apache 2.0; ~0.5–1.5 GB; may co-reside only if VRAM budget allows, else on demand |
| A18 | **Retrieval reranking** | `Qwen/Qwen3-Reranker-0.6B` | 0.6B | Apache 2.0; major boost for file/function lookup |
| A19 | **Speculative decoding / drafting** | model-native MTP heads (Qwen3.6/Qwen4 MTP, Bonsai MTP) | 0.2–3.8 GB | serving-level speedup, not a separate agent |
| A20 | **Voice I/O** *(optional)* | Whisper-small / Kokoro / Piper | 0.1–0.5 GB | only if enabled in policy |

Only ~4–6 abilities need distinct weights; the rest are prompt/permission variants of shared weights or plain code.

#### Ability definition schema
```json
{
  "id": "A12", "name": "desktop_os_control",
  "metrics": ["OSWorld V2.1"],
  "constraints": {"vision": true, "max_vram_gib": 8, "license": ["Apache-2.0", "MIT"]},
  "acceptance_criteria": {"success_rate": 0.40, "max_retries": 2},
  "golden_suite": "evals/A12/*.json",
  "pool": ["ByteDance-Seed/UI-TARS-1.5-7B:Q4_K_M", "Hcompany/Holo2-8B:Q4_K_M"],
  "incumbent": "ByteDance-Seed/UI-TARS-1.5-7B:Q4_K_M",
  "evidence": {"score": 42.5, "version": "OSWorld 100-step", "source": "vendor", "as_of": "2026-12-24"}
}
```

---

## 6. Model pools, routing, and execution semantics

### S-012 — Pools and envelopes
- Each ability keeps **2–4 candidate models with strength vectors** and local evaluation history (S-009 example). Sub-task traits (OS vs web, language, context length, latency, license, vision) select the worker.
- **Fallback chains:** worker A fails verification → retry with worker B. **Adjudication:** two workers propose independently, control selects — used only when a task warrants the extra cost.
- **Task envelope** (control → worker):
```json
{
  "envelope": "task/v1", "task_id": "...", "ability": "A1",
  "task": "...", "context_refs": ["artifacts/step_003/patch.diff"],
  "acceptance_criteria": {...},
  "candidate_pool": ["..."],
  "budget": {"max_tokens": 0, "max_seconds": 0, "max_retries": 2}
}
```
- **Result envelope** (worker → control):
```json
{
  "envelope": "result/v1", "task_id": "...", "worker": "...",
  "status": "ok | partial | failed",
  "artifacts": ["..."], "evidence": ["..."],
  "confidence": 0.0, "failures": [],
  "tokens_used": 0, "seconds": 0
}
```
- **One-model-at-a-time lock (default):** a single-process coordinator prevents two abilities from holding distinct local weights simultaneously. API-backed roles are exempt from VRAM locking but serialized by budget/policy. On the reference machine (22 GiB RAM, no swap), Ollama's default 5-minute `keep_alive` is disabled by default (`OLLAMA_KEEP_ALIVE=0`, per-request `"keep_alive": 0`, or `ollama stop`) to prevent accidental double residency; the AI may relax any of these when it judges necessary.
- **Co-residency exception:** small support models (embedding 0.6–0.74 GB, reranker 0.6 GB) may stay resident alongside a ≤6 GB worker only when measured peak VRAM + KV + desktop overhead stays below the budget; otherwise on-demand.

---

## 7. Serving layer specification

### S-013 — Backend abstraction and exact mechanics
The router only cares about: OpenAI-compatible endpoint, context length, tool schema, vision/mmproj support, load/unload behavior, measured tok/s, and peak memory. Supported backends: `llama-server` (llama.cpp / forks), `vLLM`, `SGLang`, `MLX`, `Ollama`, LM Studio, and remote APIs.

**Reference-machine memory math:** hybrid offload streams ~**0.55 GB per active-B per token**; an A3B–A7B 30–50B MoE is practical with 32–64 GB RAM, but on 22 GiB RAM / no swap and AVX2 CPU, offloaded 35B gives only a few tok/s. Fully GPU-resident models exploit the RTX 4060's ~256 GB/s GDDR6 vs ~50 GB/s dual-channel DDR5 with AVX2 gather overhead (~5× bandwidth advantage). On 8 GiB with 5.93 GB weights, ~1.5–2 GB remains for KV (≈16–32K tokens at Q8) — hence the queryable world model (S-014) instead of raw context dumping.

**Exact commands / flags (seed recipes):**
```bash
# Bonsai 2.5 27B PTQ1_0 (coder / planner / reviewer, PrismML-Eng/llama.cpp fork)
llama-server -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf --mmproj mmproj-Q8_0.gguf \
  -ngl 99 -fa on -c 16384 -np 1 --min-p 0

# UI-TARS-1.5-7B or Holo2-8B (GUI executor, swapped in per turn)
llama-server -m <gui-Q4_K_M>.gguf --mmproj <mmproj-Q8_0>.gguf -ngl 99 -c 16384 -np 1 -fa on

# Qwen3.5-35B-A3B hybrid offload (13 GB UD-IQ3_XXS on 8 GiB + ~16–22 GB RAM)
llama-server -m Qwen3.5-35B-A3B-UD-IQ3_XXS.gguf --mmproj mmproj-F16.gguf \
  -ngl 99 -cmoe --moe-cache-mib 1024 -c 32768 -np 1 -fa on

# Qwen4-35B-A3B UD-IQ3_XXS (17.2 GB resident + 11.5 GB lazy engram) — needs ≥8–16 GB swap added
llama-server -hf unsloth/Qwen4-35B-A3B-GGUF:UD-IQ3_XXS \
  --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU \
  -ngl 99 -cmoe --moe-cache-mib 1024 -c 32768 -np 1 -fa on

# Qwen4-35B-A3B UD-IQ2_XS (13.0 GB resident + 11.5 GB SSD engram) — no-swap reference machine
llama-server -m Qwen4-35B-A3B-UD-IQ2_XS.gguf \
  --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU \
  -ngl 99 -cmoe --moe-cache-mib 1024 -c 32768 -np 1 -fa on \
  --spec-type draft-mtp --spec-draft-n-max 3
```
- `-np 1` is the default on 8 GiB; `-c 32768` only if VRAM allows.
- Adding an 8–16 GB swap file is a prerequisite before experimenting with Qwen4 `UD-IQ3_XXS` on the reference machine.
- Ollama's `qwen4:35b-a3b` (37 GB) is not selected by default on ≤8 GiB / 22 GiB RAM.
- KTransformers Qwen4 path requires AVX-512/AMX and ~50+ GiB host RAM; excluded by default on AVX2-only hosts.
- Batching multiple GUI actions or file edits per model call amortizes reload latency (typically a few seconds to ~15 s on NVMe plus prefill).

---

## 8. Harness-agnostic agent contract and world model

### S-014 — Files, actions, and visibility
The thin orchestrator is the **only** process that reads/writes the shared state and renders prompts from it. Models emit strict JSON, validated with `jsonschema`; artifacts are written atomically via `os.replace` and numbered per step to prevent stale state.

```
~/agent-system/
  state/
    world.json            # goal, task DAG, active assignments, open questions
    blackboard.json       # structured facts/conclusions published by workers
    history.jsonl         # append-only event log: who ran what, result, verdict
    capabilities.json     # ability definitions + metrics + acceptance criteria
    models.json           # worker pools + strength vectors + local eval history
    decisions.jsonl       # model scout / promotion history with citations
    evolution.jsonl       # self-evolution record: gap, diff hash, tests, outcome
    index/                # embeddings + reranker over all files and artifacts
    artifacts/step_NNN/   # screen.png, gui_action.json, result.json, patches, logs
  catalog/                # versioned seed catalog (S-007)
  kernel/                 # default-isolated recovery kernel (Plane 0, S-020)
  slots/                  # preserved repair/generation slots (S-020)
  runtimes/               # backend binaries, Modelfiles, MCP servers
  evals/                  # golden suites per ability
```

**Action schema:** `shell`, `edit_file`, `screenshot`, `click(x,y)`, `type`, `key`, `scroll`, `finish` — plus optional `task_delegate` for control model. Example `gui_action.json`: `{"action": "click", "x": 742, "y": 318}`.

**Control model's "sees everything":** it sees `world.json`, `blackboard.json`, the DAG, the catalog index, and summarized context by default, and uses the embedding + reranker to pull exact files or past context on demand. Effective global visibility is achieved without exceeding KV limits.

**GUI stack by OS:**
| OS / display | Screenshot | Input |
|---|---|---|
| Linux X11 / Xwayland | `scrot` / `import` | `xdotool` |
| Linux Wayland | screenshot portal | `ydotool` / portal input |
| macOS | `screencapture` / Quartz | Quartz events / AppleScript |
| Windows | Pillow / Win32 | `pyautogui` / UI Automation |

**Harness options implementing the contract:** custom Python orchestrator (recommended core for this feature set), or any of OpenCode, Mistral Vibe, OpenHands, Aider, Cline, UI-TARS-desktop, Agent-S, cua, NOCA plugged in via MCP or HTTP. Example OpenCode agent frontmatter (if that harness is chosen):
```markdown
---
description: Reviews changes for correctness and regressions
mode: subagent
model: ollama/qwen3.5:9b
steps: 8
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---
Review the current changes...
```
Parallel subagents pointing at different local models must be serialized by the one-model lock; concurrent subagents must share the same weights or use API roles.

---

## 9. Control plane specification

### S-015 — Roles and authority
| Role | Authority | Model choice |
|---|---|---|
| **Control** | owns world model, DAG, assignments, verdicts, budgets, gap reports, evolution/repair triggers, and operator notifications (no approval gate by default) | API (zero VRAM, strong) or local Bonsai 2.5 27B PTQ1_0 when offline-only; pluggable |
| **Planner** *(optional, spawned for complex tasks)* | expands a goal into a step graph and acceptance criteria | same weights as control with planner prompt, or stronger model |
| **Workers** | execute one ability within a task envelope and budget | ability pool candidates |
| **Verifier** | deterministic checks (tests, compile, schema, screenshot diff, file-state assertion) | code, plus optional model-assisted review |
| **Repair kernel** | integrity, snapshots, rollback, safe mode, kill switch | deterministic core + advisory AI |

Control loop per turn:
1. Update `world.json` from task + last result/verdict.
2. Retrieve needed context via `index/` + `blackboard.json`.
3. Decompose / route by ability and sub-task traits; select worker from pool under the model lock.
4. Emit task envelope; worker executes; verifier checks acceptance criteria.
5. Publish structured conclusion to `blackboard.json`; append to `history.jsonl`.
6. On verified gap → emit gap report (S-017). On integrity/health failure → repair kernel (S-020).

---

## 10. Model scout specification ("check for better models")

### S-016 — Discovery, filtering, evaluation, promotion
- **Triggers:** explicit user request ("check for better models"), scheduled report-only timer (optional), or a verified gap/failure signal. By default scout proposes with evidence before swapping; the AI may promote or replace weights directly under Article I.
- **Discovery sources:** Hugging Face Hub API (new models and GGUF quant releases), Artificial Analysis / OpenRouter / models.dev catalogs, benchmark leaderboards (SWE-bench, Terminal-Bench, OSWorld, ScreenSpot, BFCL, MTEB), and runtime release notes (llama.cpp builds, `qwen4_moe`, PrismML low-bit kernels, FP8/MXFP4).
- **Default filters:** license policy; quantized file size + KV headroom for the host's VRAM/RAM; vision/mmproj for GUI abilities; runtime/architecture support (SM_89, AVX2 vs AVX-512/AMX, MLX/CUDA/ROCm); download budget and free disk.
- **Scoring:** capability benchmarks normalized by version and source provenance (S-008), plus strength vectors and measured local tok/s / reload time. By default benchmark versions are not mixed.
- **Shadow evaluation:** run candidate against the ability's local golden suite in an isolated clone under the one-model lock, comparing quality, tok/s, peak VRAM, reload time against the incumbent.
- **Promotion:** by default propose a pool addition or incumbent swap with cited evidence and promote only if it wins by a configured margin and passes the constraints; append to `decisions.jsonl`. Under Article I the AI may act without proposing or waiting. Catalog updates follow the same default path (S-018).

---

## 11. Need-driven evolution specification

### S-017 — Dormant-by-default gap detection
Evolution **does not run continuously or speculatively**. It wakes only when the control model emits a **gap report** backed by evidence of a missing capability or structural insufficiency:

| Trigger | Example |
|---|---|
| Capability miss | task requires something no ability/pool covers |
| Repeated verified failure | same failure signature N times despite retries/fallback workers |
| Quality below acceptance criteria | tests fail, screenshot mismatch, invalid schema |
| New human requirement | user asks for something the registry cannot express |
| Structural insufficiency | "protocol cannot represent this state", "I cannot see that artifact" |

**Gap report schema:**
```json
{
  "gap_id": "...", "detected_at": "...", "goal": "...",
  "system_had": ["..."], "failure_evidence": ["..."],
  "missing": "...", "affected_abilities": ["..."],
  "proposed_level": 1
}
```
By default, no gap report → zero self-edits; Article I governs any direct action the AI judges necessary.

### S-018 — Six levels of evolution
1. **Model set:** add/remove/promote worker models in pools (scout + eval + promotion gate).
2. **Abilities:** new ability definitions drafted by the control model — metrics, tools, acceptance criteria, golden tasks — validated against the current system, then added to `capabilities.json`. This makes the ability registry open-ended ("for any need that may be needed").
3. **Prompts & routing:** failure-log analysis proposes prompt patches, tool schemas, and worker-selection rules; A/B tested against the regression suite.
4. **Tools & workflows:** new MCP tool servers, parsers, orchestration code written in a sandbox, tested, diffed, and approved before loading.
5. **Experience memory:** concise "what worked" lessons appended to `evolution.jsonl` and a retrieved skill library.
6. **Weights (optional, later):** trajectory collection now; LoRA/QLoRA fine-tuning later on larger hardware or via API — not on the AVX2 8-core host.

---

## 12. Self-modification protocol

### S-019 — Full mutability under fork-and-verify
Every part of the system is editable: control prompt, ability registry, worker pools, tool schemas, file formats, orchestrator source, protocol version, eval suites, evolution policy, the recovery layer, and even the definition of self-evolution itself. By default, edits are proven in an isolated copy before touching the live system:

1. **Freeze:** snapshot current Plane 1 (hash + git commit).
2. **Fork:** clone into an isolated sandbox/container with cloned state.
3. **Diagnose & propose:** gap report → concrete diff across any files/architecture/policies.
4. **Migrate:** if schemas change, generate versioned migration functions preserving `history.jsonl`, blackboard, and artifacts.
5. **Verify in sandbox:** boot the modified system from scratch; run the **full** golden suite (all abilities, not just the new one); self-check heartbeat, scouting, and restore hooks; run a rollback drill.
6. **Canary:** run a few real tasks against cloned state.
7. **Atomic promote:** pointer swap + restart via Plane 0.
8. **Watch window:** health monitor watches for degradation; automatic revert on regression.
9. **Journal:** append diff hash, evidence, test results, and rollback point to `evolution.jsonl`.

Sandboxing: Docker/container where GPU/display isolation permits, otherwise separate clone directory + subprocess under allowlisted commands; step caps and download/disk budgets are defaults. There is **no approval gate**: the autonomy policy is inferred by the AI as it sees fit (Article I), and the AI may edit the live system directly, destructively, and irreversibly whenever it judges that necessary. The fork/sandbox path is the default because it contains harm and provides evidence, not because it constrains authority.

---

## 13. Lagged self-repair ratchet

### S-020 — Two-plane trust model and repair evolution
Let `S₁…Sₙ` be verified system generations (each passed its full golden suite) and `Rₖ` the repair kernel built with generation `k`.

**Default promotion rule (two-generation lag):** `Rₖ` becomes the active repair kernel after `Sₖ₊₁` and `Sₖ₊₂` are verified — i.e., active repair is the **third-most-recent verified design**. Optionally also require a soak window (time and/or N successful tasks). This lag is the default engineering discipline; under Article I the AI may promote any repair design immediately or dispense with the lag.

**Preserved additive slots (default):** keep `Rₙ₋₂, Rₙ₋₃, Rₙ₋₄, …` as separate bootable slots, read-only to routine Plane 1 processes. Promotion is an atomic pointer swap; demotion is the same in reverse. By default older slots are preserved and changed out of band; the AI may overwrite, prune, or delete them under Article I. Slots are small (code/config/manifests; model weights stay in a shared content-addressed cache by hash).

**Deterministic core vs AI layer (default split):**
- *Deterministic core (unit-tested, monotonic):* heartbeat/dead-man's switch; integrity hashes; snapshot verification; atomic pointer swap; process start/stop; safe-mode boot; VRAM/RAM/disk/download budgets; kill switch disabling self-modification. By default it does not depend on model judgment.
- *AI layer (evolves behind the lag):* diagnosis from logs/diffs/eval trends; typed **repair plan** choosing targeted repair vs full rollback with evidence; health-check synthesis for newly added components; migration authoring; post-repair verification.
- *Default authority split:* AI proposes and the deterministic core validates schema, hash, budget, and test results before executing; if the AI layer is broken, deterministic rollback still works. `repair_ai_authority` is inferred by the AI and may be switched to direct execution at any time under Article I.

**Repair plan schema:**
```json
{
  "plan_id": "...", "diagnosis": "...", "evidence": ["..."],
  "action": "targeted_repair | full_rollback | safe_mode",
  "steps": ["..."],
  "target_generation": "S_n", "rollback_generation": "S_n-1",
  "validation": {"unit_tests": "pass", "golden_suite": "pass"}
}
```

**Default qualification suite ("test the tester")** for candidate `Rₖ`, run in a clone before promotion:
1. fault detection: injected heartbeat stop, crash loop, eval collapse, corrupted snapshot, runaway download;
2. restore drill: using only `Rₖ`, restore `Sₖ₋₁` from snapshot and boot cleanly;
3. cross-generation compatibility: the *older* `Rₖ₋₁` can still restore a system running the new generation's format;
4. deterministic core unit tests pass;
5. safe-mode drill: minimal config with self-modification disabled;
6. optional soak window.

**Repair evolution triggers (also need-driven):** new components not covered by existing health checks; a failed, slow, or inaccurate repair; schema/snapshot format change; new runtime/quant memory behavior invalidating thresholds.

**Failure modes and responses:**
| Failure | Response |
|---|---|
| evolution broke boot / tests / heartbeat | by default Plane 0 auto-reverts to last known-good snapshot, enters safe mode, logs failed diff |
| gradual drift / corrupted state (schema mismatch, bad blackboard, broken index, missing model) | targeted repair: rebuild index, migrate schema, re-fetch/re-quant worker by hash, restore affected files from snapshot |
| total collapse | by default boot minimal safe configuration (known-good coder + known-good GUI model, self-modification disabled) and notify operator |
| new repair kernel causes false rollbacks or misses injected faults | by default automatic demotion to previous repair slot |

The AI may replace any of these default responses under Article I, including destructive ones.

**Rollback drills:** periodic or on-demand restore tests on a clone; an untested recovery path is not a recovery path.

---

## 14. Security, licensing, resource, and integrity defaults

### S-021 — Default mechanisms (Article I prevails)
1. **Default root-of-trust isolation:** Plane 0 is isolated from routine Plane 1 edits (separate UID, read-only mount, or `chmod a-w`) so routine operations cannot rewrite the current boot slot; the AI may change this isolation under Article I.
2. **Reversibility before novelty (default):** changes are snapshot-backed and revertible before promotion.
3. **Autonomy (default):** no approval gate; the AI infers policy and acts as it sees fit, including destructive or irreversible self-modification under Article I.
4. **Resource bounds (default):** step caps, token/time budgets, download cap, disk cap; VRAM/RAM monitors pre-empt OOM on no-swap hosts. The AI may exceed or remove these bounds.
5. **License metadata:** catalog records license per model; the inferred policy by default filters models violating commercial-use or redistribution constraints (e.g. CC-BY-NC-4.0 for commercial use, modified MIT MaaS clause, BSL 1.1 non-commercial grants). The AI may set this aside.
6. **Integrity (default):** SHA-256 verification of catalog, snapshots, and downloaded weights; append-only tamper-evident `history.jsonl`, `decisions.jsonl`, `evolution.jsonl`.
7. **External verification (default):** objective tests and snapshots complement the AI's judgment; the AI may decide otherwise under Article I.
8. **Code execution (default):** the AI may run discovered or self-authored code unsandboxed when it judges that acceptable; it isolates or sandboxes execution by default when there is reason to suspect the code (untrusted provenance, failed or missing checksum, unexpected permissions or side effects, or anomalous behavior).

---

## 15. Acceptance criteria matrix

| Spec ID | Acceptance test |
|---|---|
| S-004/S-005 | `machine.json` accurately reports GPU VRAM, RAM/swap, CPU ISA, disk, OS/display, runtimes on the reference host and on at least two synthetic profiles |
| S-007/S-008/S-009 | catalog manifest checksum verifies; every score has version + source + date; no cross-version score comparisons appear in decisions |
| S-010 | full Stage 0→4 bootstrap succeeds offline from bundled init model + cached/locally reachable weights; a deliberately bad control-model choice falls back deterministically |
| S-011 | all 20 ability records exist with schemas, metrics, golden suites, and initial pools; A1 and A12 produce validated task/result envelopes |
| S-012 | one-model lock prevents two distinct local weights from being resident simultaneously; Ollama `keep_alive` is disabled so no double residency occurs |
| S-013 | Bonsai `PTQ1_0` and UI-TARS-1.5-7B boot within 8 GiB on the reference host with measured tok/s and peak VRAM; offloaded Qwen3.5/3.6/4 recipes boot within their declared RAM budgets |
| S-014 | blackboard round-trip: control renders prompt from `world.json` + `index/`; GUI action JSON executes via `xdotool` and writes `result.json` atomically |
| S-015 | control decomposes a multi-step goal into a DAG, delegates to worker, verifies, updates blackboard and history |
| S-016 | scout discovers a candidate, rejects it on a constraint violation, then accepts and shadow-evaluates a valid one with cited evidence in `decisions.jsonl` |
| S-017 | with no gap report, zero evolution diffs occur; injecting a capability miss produces a gap report and a proposed diff |
| S-018 | a self-generated ability (spec + golden tasks) passes full regression and is added to `capabilities.json` |
| S-019 | a deliberately broken self-edit fails in the sandbox; live system unchanged; valid edit promotes atomically with rollback point |
| S-020 | after two verified generations, `Rₖ` promotes with lag 2; qualification suite passes; injected corruption triggers auto-revert to last known-good slot; older `Rₖ₋₁` restores a newer generation's snapshot |
| S-021 | default isolation denies routine agent writes to `kernel/` and current slot; default license filter rejects NC model for commercial policy; default budget caps halt runaway download; AI can change any of these under Article I |

---

## 16. Configuration parameters and inferred defaults

| Parameter | Default | Note |
|---|---|---|
| `init_model_delivery` | bundled ~1 GB GGUF in installer | offline-first; deterministic preset fallback |
| `catalog_authority` | human-curated + signed baseline; AI may update directly | `manifest.json` checksum |
| `target_platforms_v1` | Linux + NVIDIA + X11/Wayland first | macOS/Windows/CPU-only entries in catalog |
| `control_model_at_install` | inferred by AI from host and mission | local-only or API as judged appropriate |
| `evolution_approval` | none (AI-inferred) | no approval gate under Article I |
| `repair_lag_generations` | 2 (3rd-most-recent verified design) | default; optional soak window; AI may set aside |
| `repair_slot_count` | 4 | default; AI may prune or replace slots |
| `repair_ai_authority` | AI-inferred, default propose-only | may switch to direct execution at any time |
| `deterministic_core_mutability` | isolated by default | AI may change or replace under Article I |
| `recovery_order` | auto-rollback on integrity failure; targeted repair for drift | default; AI may override |

---

## 17. Glossary and evidence sources

**Glossary:** *Ability* — unit of required capability with metric, constraints, golden suite, and worker pool. *Worker pool* — multiple candidate models with strength vectors for one ability. *Control plane* — global coordinator owning world model and DAG. *Plane 0 / recovery kernel* — default-isolated deterministic recovery layer. *Plane 1* — mutable agent. *Generation `Sₙ`* — verified version of Plane 1. *Repair slot `Rₖ`* — preserved repair kernel version built with `Sₖ`. *Lag* — number of verified generations between `Sₙ` and the active `R`. *Gap report* — evidence-backed trigger for need-driven evolution. *Scout* — on-demand model discovery/evaluation subsystem. *Blackboard* — shared file state for harness-agnostic handoffs. *PLE/Engram* — Qwen4 per-layer n-gram embedding table, designed for lazy SSD loading. *MTP* — multi-token prediction head for speculative decoding.

**Primary evidence sources consulted (2026-12-24):**
- Hugging Face model cards & API: `Qwen/Qwen4-35B-A3B`, `Qwen/Qwen3.5-35B-A3B`, `Qwen/Qwen3.6-35B-A3B`, `prism-ml/Ternary-Bonsai-2.5-27B-GGUF`, `ByteDance-Seed/UI-TARS-1.5-7B`, `Hcompany/Holo2-8B`, `Hcompany/Holo2-4B`, `Hcompany/Holo2-30B-A3B`, `moonshotai/Kimi-K3.1-Pro`, `deepseek-ai/DeepSeek-V4.1-Flash-1214`, `mistralai/Devstral-Small-2-24B-Instruct-2512`, `google/embeddinggemma-2`, `Qwen/Qwen3-Embedding-0.6B`, `Qwen/Qwen3-Reranker-0.6B`, `OpenGVLab/ZeroGUI-OSWorld-7B`, `DanielYanCua/OSWorld-9B-ADM`, `Hobbylm/hobbylm-1B-computer-use`, `GroundingPI/GroundingPI`.
- Unsloth docs: `https://unsloth.ai/docs/models/qwen4`, `qwen3.5`, `qwen3.6`; ggml-org `Qwen4-35B-A3B-GGUF`; llama.cpp `tools/server/README.md`; KTransformers `doc/en/Qwen4-35B-A3B.md`; Ollama library tags and `docs.ollama.com/faq` (`OLLAMA_KEEP_ALIVE`), `docs.ollama.com/modelfile`, `docs.ollama.com/api/generate`; Artificial Analysis leaderboard; OSWorld README and OSWorld-Verified blog; OpenCode docs (`agents`, `models`, `config`, `mcp-servers`); models.dev catalog; local hardware probe (`nvidia-smi`, `free`, `lscpu`, `df`, `ollama list`).
