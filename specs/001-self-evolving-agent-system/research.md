# Research: Teli v1 design decisions

**Feature**: `001-self-evolving-agent-system` | **Date**: 2026-12-27

Phase 0 output. Each decision records what was chosen, why, and what else was
considered. Decisions marked **Departure** differ from `old-project/`; per the
operator's instruction (2026-12-27), old-project is prior art, not a
constraint — the constitution and clarified spec are the binding constraints.
No NEEDS CLARIFICATION items remain.

Reference host facts (probed 2026-12-27, not assumed): RTX 4060 Laptop,
8188 MiB VRAM (~648 MiB used by desktop at probe), driver 595.112.07,
Ryzen 7 7435HS 16 threads AVX2-only, 22 GiB RAM, 0 swap, 351 GB free NVMe,
Python 3.14.4, Ollama 0.40.26 with `qwen3.5:9b` (6.6 GB) and other 8B-class
models already cached, no standalone `llama-server`.

---

## R-01 Language, packaging, dependencies

- **Decision**: Python 3.11+, `uv` + `pyproject.toml`, src layout. Runtime
  deps limited to `pydantic`, `httpx`, `typer`, `rich`; stdlib for the rest.
- **Rationale**: Same core choice as old-project (readable, self-inspectable,
  portable). `uv` gives reproducible environments and fast installs, and is
  already the tool the operator's machine uses for Spec Kit.
- **Alternatives**: Rust/Go (better binaries, worse self-modification
  legibility and slower iteration for an agent-edited codebase); conda/poetry
  (heavier than uv for this scope).

## R-02 Bootstrap selection: deterministic first, no init model in v1 — **Departure**

- **Decision**: Preset selection is a deterministic validator walking a
  catalog fallback chain. No init/selection model in v1.
- **Rationale**: Old-project Stage 1 used a bundled 1.7B-class init model to
  propose a bootstrap plan, then validated it deterministically. But the
  validator already makes the decision safe; the model only adds a download,
  a failure mode, and nondeterminism to the one path that must work on a
  cold machine (SC-001). With one reference tier in v1, preset matching is a
  table lookup. A selection model becomes interesting when the catalog/tier
  space outgrows hand-authored presets — that is a later feature, and the
  validator contract stays identical.
- **Alternatives**: Init model as old-project (rejected for v1, above);
  operator manually picks model (violates User Story 1's point).

## R-03 Serving backends: none primary, chosen per preset/host — amended 2026-12-27

- **Decision**: No backend is primary. Each catalog preset declares
  `eligible_backends[]` as an **ordered preference list** (Ollama,
  llama.cpp, vLLM, MLX, remote API — order is the preset author's
  declared preference for that preset, e.g. hybrid-offload presets list
  llama.cpp first for layer-split/KV control, simple VRAM-resident
  presets may list Ollama first for zero-setup model management, Apple
  presets MLX, big-GPU presets vLLM). Selection is a deterministic
  algorithm, not a judgement call: the validator walks the preset's
  ordered list and eliminates backends that fail, in order, (1) policy
  (`allow_api` for remote API, `allow_offload` for hybrid presets),
  (2) availability (per daemon kind: binary present + version in the
  per-backend supported range + daemon reachable **or startable** for
  Ollama; endpoint configured + credential env present for the API —
  never a bare presence/reachability check), (3) memory
  fit (VRAM, and RAM headroom for offload per R-04), (4)
  `runtime_requirements.required_features[]` ⊆ provided features; the
  **first surviving backend wins**. (Cycle-3 correction: an earlier
  draft of this paragraph summarised availability too loosely, which
  contradicted the daemon semantics below; the per-daemon-kind rule
  is the decision.) The reference-tier
  preset chain is local-first with the **API preset last**, so
  automatic selection reaches a remote API only after every local
  preset is rejected and only under `allow_api`. `Preset.eligible_backends[]` is the authoritative ordered
  list; `ModelRecord.runtime_requirements.eligible_backends[]` is a
  constraint intersected with it, never a second order. Availability
  is per daemon kind (data-model.md `BackendRecord.daemon`): for Ollama,
  binary present + version in the catalog-declared supported range +
  (daemon reachable **or startable** — the adapter starts `ollama serve`
  itself before acquire/shadow, audited, ownership recorded, and leaves
  a Teli-started daemon running; it never kills an external
  (operator- or other-state-dir-started) one); for llama.cpp/vLLM, server binary present + version in range (the
  adapter starts its per-model server child); for MLX — in-process,
  no daemon kind (cycle 5) — package importable + version in range
  + `darwin`/`arm64`; for the remote API, endpoint configured +
  credential env var present (key never stored), version range n/a;
  the `stub` backend is test-only and validator-rejected without
  `--allow-stub`. Required features use the
  closed vocabulary in data-model.md (`hybrid_offload`,
  `kv_cache_control`, `structured_output`, `tool_calling`,
  `vision_input`, `long_context`). Acquire/shadow infrastructure
  failure retries the preset's next surviving backend before the next
  preset; model-attributable shadow failure advances the preset chain.
  Same catalog + same host profile + same policy therefore
  always yields the same backend. Every eliminated candidate and its
  rejection reason is recorded in
  `OperatingConfiguration.selection_trail[]` and the audit log. All
  backends implement one adapter contract (`start/chat/stop/metrics`);
  the control loop never knows which backend is underneath. Adapters
  are implemented as presets need them: Ollama and llama.cpp first,
  the remote-API adapter in US2 (tasks.md T049 — before it lands,
  `--allow-api` validates/selects but shadow fails as an audited infra
  failure), vLLM/MLX by the same contract when a host profile or
  preset calls for them. Daemon ownership is keyed by
  backend@endpoint in `state/daemon.json`; a reachable daemon with no
  record in this state dir is external and never killed (cycle 3).
- **Provisioning (v1)**: the reference host has Ollama installed and no
  `llama-server`, so reference-tier presets declare `eligible_backends:
  [ollama]` only until llama.cpp provisioning exists — the validator
  must never select a backend bootstrap cannot actually start. The
  llama.cpp adapter is still built and tested against stub/fixtures,
  and the probe detects `llama-server` when present; hybrid-offload
  presets declare `[llama.cpp]` and are selectable only on hosts where
  it is provisioned. When a preset declares llama.cpp, its GGUF weights
  are acquired exactly like any catalog model: budgeted download (or
  local cache hit), SHA-256 digest verified against the catalog record
  before first load, never loaded unverified (FR-020).
- **Rationale**: Operator direction (2026-12-27): no backend primary, all
  used as needed where one is better than another. "Better" is encoded
  once, reviewably, as the preset's ordered preference list — not
  re-decided at runtime — which is Principle VI (no lock-in,
  interchangeable implementations) applied literally while keeping
  selection deterministic catalog/validator logic, not model judgment,
  so it stays testable (amended after analyze finding A1/E2).
- **Alternatives**: Ollama-only v1 (rejected by operator — convenience on
  the reference host does not justify a primary); building on an existing
  agent harness (opencode etc.) — rejected: Teli owns its control loop and
  audit trail, and harness lock-in is what Principle VI forbids.

## R-04 Model class for v1: VRAM-resident 8–9B by default; hybrid offload optional — **Departure**

- **Decision**: v1 presets use fully VRAM-resident models that fit
  weights + KV in ~7.4 GiB usable VRAM with ≥1 GiB headroom (reference:
  cached `qwen3.5:9b` Q4-class, 6.6 GB). 30B-class hybrid CPU/GPU offload is
  an **optional catalog preset** for hosts that can afford it, never the
  default and never selected on the reference host: the validator only
  admits an offload preset when probed free RAM covers the CPU-resident
  weights + KV cache with at least 8 GiB headroom left for OS/desktop, and
  the operator explicitly opts in (`--allow-offload` / policy). On hosts
  with 32 GiB+ RAM (or larger VRAM) this makes bigger models available
  without code changes; on 22 GiB/no-swap hosts it stays off.
- **Rationale**: Old-project targeted Bonsai 27B PTQ1_0 and 35B-A3B hybrid
  offload on this host. That is frontier-chasing on a machine with 22 GiB
  RAM and **no swap**: one OOM kills the desktop session, and tok/s through
  AVX2-only CPU offload makes the control loop painful. v1's job is to prove
  bootstrap → goal → verify → audit → rollback end-to-end; model quality is
  a catalog swap later, which is exactly what the catalog is for.
- **Alternatives**: Hybrid offload as default (rejected, OOM risk above);
  hybrid offload banned outright (rejected — other hosts can afford it,
  and the catalog + validator exist precisely to gate this per-host);
  API-first control model (rejected by clarified local-first default).

## R-05 Storage: JSONL audit + SQLite state + JSON catalog — **Departure (partial)**

- **Decision**: Append-only JSONL audit log (hash-chained) as source of
  truth for decisions; SQLite WAL for queryable state (goals, work
  units, artifacts, recovery points) under the `current/` generation
  pointer; catalog and host profile as JSON files; artifacts
  content-addressed by SHA-256. Correction (cycle 2): the DB is **not**
  fully rebuildable from audit — audit rebuilds the history index, but
  goal/work-unit state restore comes from recovery-point snapshots
  (audit is never rolled back; artifacts are retained).
- **Rationale**: Old-project used pure file blackboard (`world.json`,
  `blackboard.json`, `history.jsonl`). Files are legible and diffable —
  kept for audit/catalog/config. But "show me all failed work units for goal
  X with their evidence" over JSON files becomes ad-hoc scanning code;
  SQLite is stdlib, single-file, transactional, and boring. The audit log
  stays JSONL because append-only + hash chain + human readability matter
  more there than query speed.
- **Alternatives**: Pure files (above); Postgres/daemon DB (operational
  weight, violates offline/simplicity); event-sourcing everything into
  SQLite only (loses the legible append-only trail Principle VII wants).

## R-06 Retrieval: no embeddings index in v1 — **Departure**

- **Decision**: Context assembly uses bounded file reads, `ripgrep`-style
  search (stdlib fallback), and explicit artifact references. No embedding
  model, no vector index in v1.
- **Rationale**: Old-project planned embedding + reranker retrieval (~1.3 GB,
  another resident-model contender for 8 GiB VRAM). Coding goals in a named
  workspace don't need semantic retrieval to be useful; they need the right
  files, which search + model judgment provides. Retrieval returns when
  goals span large corpora or long histories — with gap evidence (Principle
  III), not speculation.
- **Alternatives**: SQLite FTS5 keyword index (cheap, possible v1.1);
  embeddings now (rejected, above).

## R-07 Recovery core: in-package module, filesystem isolation, no ratchet yet — **Departure (scope)**

- **Decision**: Plane 0 is `src/teli/recovery.py` — deterministic, imports
  nothing from control, runnable via `teli doctor/rollback` when control is
  broken. Recovery points = state-dir-scoped git tag `teli-rp-<state_id>-<id>` + hash-manifested state
  snapshot; promotion/rollback = new generation + atomic `current`
  symlink swap. Correction (cycle 2): isolation in v1 is
  **approval-gate classification only** under the trusted-workspace
  model — there are no filesystem-permission or OS-user boundaries in
  v1 (everything runs as the operator's user). Separate OS user,
  read-only mounts, sandboxing, lag-2 ratchet and qualification suite
  are deferred hardening.
- **Rationale**: The ratchet protects against self-modification; v1 has no
  self-modification, so building the full ratchet now is ceremony without a
  threat model. What v1 needs is the *seam* and the *drill*: verified
  recovery points, tested restore, safe mode. Those are built. When
  evolution lands, slots already exist to lag.
- **Alternatives**: Full old-project Plane 0 from day one (rejected, above);
  no recovery core until evolution (rejected: FR-011/013/017 and SC-003/004
  are v1 requirements, and retrofitting recovery is how systems die).

## R-08 Approval gate: deterministic classifier, typed actions

- **Decision**: The model proposes typed actions (shell / file-edit /
  network / system envelopes); a rule-based classifier labels each
  routine/destructive/irreversible/outward; autonomy mode decides whether
  to ask. The model never self-classifies. Shell payloads are parsed, not
  pattern-matched as strings: tokenise, split compound commands, classify
  every segment (worst classification wins), resolve all paths against
  the goal workspace, and default unknown executables to
  destructive/outward (ask). The full rules-v1 specification, including
  the routine allowlist and adversarial cases, is normative in
  contracts/task-result.md (amended after analyze finding A2 — "test/build
  commands are routine" alone was a bypass: test runners execute workspace
  code, so they are routine only inside the workspace with no network
  flags, and anything unparseable asks).
- **Rationale**: FR-023 modes are only meaningful if classification is not
  negotiable by the thing being gated (Principle V). Typed envelopes also
  make audit records and golden-task assertions precise.
- **Alternatives**: Free-text command + model-judged risk (unsafe, untestable);
  sandbox-everything via Docker (valuable later for untrusted code; in v1
  the workspace is the operator's own project and Docker GPU passthrough
  complicates the reference host — shell actions run bounded as the operator
  user with budgets and classification).

## R-09 Concurrency: serial goals, one model, queue

- **Decision**: One active goal at a time; additional goals queue. One
  resident local model (file lock). Work units within a goal run serially.
- **Rationale**: 8 GiB VRAM and no swap make parallelism a resource bug, not
  a feature (FR-009). Serial execution keeps audit order total and recovery
  reasoning simple.
- **Alternatives**: Parallel work units on API models (later, opt-in);
  multi-process workers (deferred with evolution).

## R-10 Catalog integrity and licensing

- **Decision**: Catalog files carry per-file SHA-256 in `manifest.json`;
  model records carry digest, size, license, source, and provenance
  (benchmark name/version/date where cited). Bootstrap refuses unverified
  digests and license-policy violations, audit-logging rejections.
- **Rationale**: Directly from old-project S-007/S-008 and Principle VII;
  this part needed no improvement. Benchmark scores are never compared
  across versions (Principle III).
- **Alternatives**: Trusting registry metadata at runtime (violates FR-020
  and offline-first).

## R-11 Interfaces: CLI only, contract-first

- **Decision**: `teli` CLI per contracts/cli.md; task/result/action
  envelopes per contracts/task-result.md are the internal contract any
  future web/messaging/MCP surface wraps.
- **Rationale**: Clarified FR-024. Contract-first keeps FR-024's
  "must not preclude" honest without building surfaces nobody asked for.
- **Alternatives**: MCP server in v1 (old-project had it; deferred — it is
  an integration surface, not core mission, and can wrap the same envelopes).

## R-12 Testing: golden tasks + fault injection from the start

- **Decision**: Golden coding tasks with deterministic acceptance, stub-model
  integration tests for CI-speed, real-model runs as manual/nightly gates,
  fault injection for recovery paths.
- **Rationale**: SC-002/SC-004 are measurable only if the suites exist.
  Stub backend keeps the loop testable without GPU nondeterminism.
- **Alternatives**: Manual testing only (unverifiable claims — explicitly
  out of scope in the spec).
