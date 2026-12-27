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
- Append-only JSONL audit log (`<state-dir>/audit.jsonl`, outside any
  generation, never rolled back) — source of truth for decisions
  (FR-010, SC-005).
- SQLite (WAL mode) for queryable state: goals, work units, artifacts index,
  recovery points, read/written through the generation pointer
  (`<state-dir>/current/teli.db`; layout normative in data-model.md
  RecoveryPoint). The audit log can rebuild the history index, but goal
  state restore comes from recovery-point snapshots, not audit replay.
- JSON files for host profile, operating configuration, policy (all under
  `current/`), catalog (`catalog/*.json`, checksummed, in-repo; the
  manifest excludes itself).
- Content-addressed artifact store (`<state-dir>/artifacts/<hash[:2]>/<hash>`,
  retained across rollback) and model weights referenced by digest, never
  copied per generation.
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
measurably (flock-serialised JSONL append across CLI invocations + fsync
on material events only; see Cross-process mechanics).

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
| II. Reversibility and Verified Recovery (Default) | Changes reversible, proven before promotion | Recovery points (git tag + state snapshot, hash-verified) before any live config/code change; restore drill is part of the test suite, not an aspiration. **Scoped claim**: "proven before promotion" in v1 covers config/policy/catalog changes (shadow-evaluation probe set + acceptance checks + verified recovery point); full isolated-copy evaluation of candidate self-changes is **not** built — FR-012 is partial, deferred with evolution, and this row must not be read as claiming it | PASS (scoped as stated) |
| III. Evidence-Driven, Need-Based Evolution (Default) | No speculative self-modification; no model admitted on published scores alone — host constraints + local shadow evaluation required | v1 ships **no** self-evolution; it ships the evidence substrate (audit, gap records as data) evolution will later consume. SC-007's v1 form is asserted in tests (see trusted-workspace model). Model admission at bootstrap requires the local **shadow-evaluation probe set** (Bootstrap step 4: structured-output, tool-call format, short coding task with deterministic check; results audited; failure → next preset), not published scores or a bare smoke test | PASS |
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
Principle II's scoped claim (above) is recorded the same way: v1 proves
config/policy changes before promotion; isolated-copy candidate
evaluation arrives with self-modification, which v1 cannot perform —
and the approval classifier makes direct writes to Teli's own checkout
destructive from any goal. That is a guardrail, not containment (trusted-
workspace model below): SC-007 is asserted for direct actions, not claimed
"by construction" against workspace code the operator chose to run.
No other violations. Complexity Tracking records these deviations;
they are deferrals with rationale, not silent non-compliance.

**Post-design re-check (after Phase 1 artifacts)**: PASS with the
documented deviations/scoped claims above, unchanged by design. The data model keeps
policy/autonomy as data (I), recovery points as first-class verified
entities (II, IV-seam), gap records without an evolution engine (III),
deterministic classifiers in contracts (V), catalog records with
license/digest/provenance (VI, VII). No new complexity was introduced by
the contracts; the CLI is the only external surface. Analyze remediation
(2026-12-27) added the shadow-evaluation admission gate (III), the
deterministic backend-selection algorithm (VI/R-03), normative classifier
rules (V/R-08), and the resume path (FR-019) without changing scope.
Remediation round 2 (2026-12-27, second analyze) hardened the classifier
(allowed-option lists; Teli's own checkout destructive to write — SC-007),
completed the queue/pause/resume lifecycle, specified cross-process
locking/claim mechanics, and bounded shadow evaluation, still without
changing scope. Remediation cycle 1 (analyze round 3) stated the trusted-
workspace threat model explicitly (softening SC-007 "by construction"
wording), added stale-claim reclaim, bootstrap/rollback/policy interlocks,
backend/probe catalog data, and classifier/lifecycle/policy-surface edges.
Remediation cycle 2 (analyze round 4) defined daemon availability/
ownership, claim fencing, the maintenance lock, classifier option
closure, lifecycle exit codes, recovery-point layout/reconciliation,
API/stub catalog records, routing fallback, policy cap semantics, the
closed audit event list, exact validator fit formulas, and
pre-bootstrap behaviour, still without changing scope. Remediation
cycle 3 (analyze round 5) made routing fallback executable in order
(unload → load → shadow → reload-old on failure, model-lock transfer,
re-resolve-per-write, brief exclusive maintenance sections with a
deadlock-free lock protocol), extended maintenance-lock coverage to
every DB flag writer and AI `policy_revise`, persisted readiness
(`state/readiness.json`) with failure-retains-previous semantics,
protected Teli's checkout as a whole tree with named-safe `/proc`/`/sys`
reads and credential-env scrubbing, classified doctor checks
integrity vs advisory (doctor verify-then-truncate-then-report),
keyed daemon
ownership by backend@endpoint, defined generation copy-forward and
pre-bootstrap policy adoption, pinned JSON error/nullability shapes,
persisted consumed counters, ordered rollback with compensating
actions, and canonical audit hashing — still without changing scope. Remediation
cycle 4 (analyze round 6) made recovery-point identity monotonic
outside any restored DB (scan DB + snapshots + git tags + audit under
the exclusive lock, ids never reused, snapshot self-row
`verified=false` reconciled against the audit-recorded manifest
hash), tabulated routing interruption by phase × pause/stop/claim
loss, gave doctor a per-form lock protocol with a side-effect-free
candidate check, completed `Entity.field` task citations, bounded
brief exclusive sections with a recorded holder exempting heartbeat
age from the 900 s reclaim, added routing backend retry and the
adapter switch operation, a writer matrix, readiness/doctor edges,
per-command JSON outcome-vs-error shapes, daemon endpoint provenance,
credential-assignment closure, the missing audit events and
budget-override grant path, tier-match precedence, the multi-GPU
formula, and capability cross-validation — still without changing
scope. Remediation cycle 5 (analyze round 7) scoped recovery-point
tags to the state dir (`teli-rp-<state_id>-S<n>`, foreign/legacy
tags ignored), split point states into verified/corrupt/unverified
with doctor re-hashing every recorded-verified point, completed
`Entity.field` citations (incl. `ModelLock.*`), added the
holder-release heartbeat grace, ordered policy promotion
(candidate incl. catalog-manifest copy → candidate check → point →
swap), reconciled MLX as in-process with exact reachable/startable
definitions, split routing budget skip-vs-exhaustion with
incremental audited charges reconciled on reclaim, mapped corrupt
state to per-command JSON outcomes, completed the readiness
combinations and doctor-form semantics, completed catalog
cross-validation, made capability `unavailable` computed, and
pinned the writer-matrix stores (resume-jump counter, generation
ids, audit index) — still without changing scope. Remediation
cycle 6 (analyze round 8, final under the cycle cap) required
catalog completeness (exact capability set, non-empty ProbeSet
with all three kinds, structural-vs-complete validation tiers
reconciling the T004 skeleton), added corrupt-state paths to
every per-command JSON row with doctor-on-corrupt-audit writes
defined exactly, added audited operator retirement of corrupt
recovery points so `--clear-safe` can succeed, completed
`schema_version` citations for every carrier entity, and closed
the remaining edges: no-GPU vs MLX precedence, generation-carried
catalog manifest with bootstrap as the only catalog-adopting
operation, holder-record kinds with grace preserved across
holders, stale-daemon-beside-replacement reporting, gap
threshold/dedup lifecycle, incarnation-scoped `state_id`
recovery, `chat()` response/usage/error shape with closed
system/network enums, residual JSON field definitions, and
per-event actor/outcome — still without changing scope.
Terminology note: constitution "repair kernel" = this plan's "recovery
core"; constitution text is unchanged (amendment is the operator's call).

## Architecture (v1 vertical slice)

```
                        ┌────────────────────────────────────────────┐
  operator ── CLI ────► │ teli (typer)                               │
                        │  bootstrap | run | resume | pause | status │
                        │  audit | stop | mode | policy | rollback   │
                        │  doctor                                    │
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
                 │ lock    │ │files │ │         │  │ artifacts/<h[:2]>/<h>│
                 └──────┬──┘ └──────┘ └─────────┘  │ generations/ snapshots/│
                        │                          └──────────────────┘
                 ┌──────▼───────────────┐   ┌────────────────────────┐
                 │ backend adapter (per preset)  │   │ catalog/ (in repo)     │
                 │ local model, 8 GiB   │   │ models, presets,       │
                 └──────────────────────┘   │ profiles, abilities,   │
                                            │ backends, probes,      │
                                            │ manifest (checksums)   │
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
  profiles.json          # hardware tiers (`match_rules` + preset chains)
  abilities.json         # capability registry data (incl. deferred gui/browser)
  backends.json          # backend records: provides-features, supported versions
  probes.json            # versioned shadow-evaluation probe set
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
   never assumed OK. Output: `state/current/host-profile.json` (data-model.md).
2. **Select** (deterministic in v1 — departure from old-project, see
   research.md R-02): match host profile to a tier in `profiles.json`, walk
   that tier's `Profile.preset_chain[]` (the sole fallback-chain definition;
   there is no per-preset fallback pointer), validate each
   candidate (license policy → weights+KV ≤ usable VRAM by the exact
   formulas in data-model.md (usable = total − desktop reserve − 1 GiB
   headroom, counted once) → disk → runtime present → digest known;
   under `--offline`, model already cached is also a validation check).
   Backend selection per preset is
   the R-03 algorithm: `Preset.eligible_backends[]` is the authoritative
   ordered list, intersected with `ModelRecord.runtime_requirements.
   eligible_backends[]` (constraint, not a second order), then eliminate
   by policy (`allow_api`/`allow_offload`, effective values incl. one-run
   flag overrides) → availability (per daemon kind, data-model.md: for
   Ollama, binary present + version in range + daemon reachable **or
   startable**; for API, endpoint configured + credential env present)
   → memory fit → `required_features[]` (closed
   vocabulary; a backend's provided features and supported version range come
   from `catalog/backends.json`, manifest-checksummed — data-model.md),
   first survivor wins. First valid
   preset+backend wins; every rejected preset and backend candidate is
   recorded with its reason in `selection_trail[]` and audit. An explicit
   operator `--preset` that fails validation — including model uncached
   under `--offline` — is a hard error (exit 2, no fallback, no config —
   contracts/cli.md); the chain is for automatic selection. The
   reference-tier chain is local-first with the **API preset last**
   (data-model.md Profile/Tier).
   Reference-tier presets declare `[ollama]` only until llama.cpp is
   provisioned on the host (R-03); hybrid-offload presets declare
   `[llama.cpp]` and require it present. Tier matching is
   first-match by ascending `Profile.priority`, no-match exhausts
   with `no_tier_matched`, VRAM terms use the single selected GPU
   (largest usable, never summed), and catalog load cross-validates
   capability providers against model capabilities before selection
   (data-model.md, cycle 4).
3. **Acquire**: before acquire/shadow, the selected adapter **ensures its
   daemon**: if the backend needs a daemon and it is down but startable
   (Ollama: binary present, local endpoint), the adapter starts it
   (`ollama serve`), audits `backend.daemon_started`, and records
   ownership in `state/daemon.json` keyed by backend@endpoint (data-model.md DaemonRecord). A
   daemon that fails to start is a backend-attributable infra failure
   (retry next backend, below). If the model is already in the selected backend's local store with the
   catalog digest, use it (zero-download path). Otherwise download with a
   budget cap, verify SHA-256/digest before first use (FR-020); unverified
   artifacts are never loaded. For llama.cpp presets this means the GGUF
   file: cache hit by digest, else budgeted download + SHA-256 verify,
   same rule as every backend. **Backend retry**: an acquire or
   shadow-evaluation failure attributable to the backend (daemon error,
   load failure, infra failure) retries the preset's **next** surviving
   backend before advancing to the next preset; a model-attributable
   shadow failure (below) advances the preset chain directly. Every
   retry is recorded in `selection_trail[]`/audit with its reason.
4. **Shadow evaluation** (Principle III admission gate — a model is not
   admitted on published scores or a bare smoke test): load the model and
   run the fixed, **versioned** v1 probe set (probe-set version lives in
   the catalog, is manifest-checksummed, and is recorded in the audit
   event `bootstrap.shadow_evaluation`) — (a) structured-output probe:
   respond to a schema-constrained prompt with valid JSON matching the
   schema; (b) tool-call probe: emit a well-formed typed action envelope
   for a canned task; (c) coding probe: fix a small seeded bug, checked
   deterministically (seeded test passes). **Bounds** (probe execution
   runs model-written code before any approval gate exists, so it is
   fenced like a goal action): the probe set itself is catalog data
   (`catalog/probes.json`, versioned, manifest-checksummed). Probes run in a
   fresh temp workspace outside Teli's checkout/state, per-probe timeout
   (default 120 s), writes confined to the temp workspace under the same
   classifier-equivalent restrictions as goal actions (Teli-checkout
   rule included), temp workspace deleted after. Consistent with the
   trusted-workspace model, this confinement is classifier-equivalent, not
   an OS sandbox: there is no sandbox in v1 and network is **not**
   OS-blocked for probe code — stated honestly rather than claimed. **Determinism**:
   decoding is temperature 0 / fixed seed where the backend supports it;
   a failed probe is retried **once** before it counts as failed, so one
   stochastic miss does not reject a good model. **Failure kinds** are
   distinguished and audited: infrastructure failure (backend crash,
   timeout, OOM) → retry next backend for the same preset (step 3);
   model failure (wrong/invalid output after retry) → next preset.
   Measure load time / peak VRAM / tok/s; unload. All three probes must
   pass; results (probe-set version, pass/fail per probe, retries,
   metrics, output artifact hashes) are audit-logged. The coding
   probe's fixture is inline `fixture_files` in `catalog/probes.json`,
   materialised into the temp workspace (data-model.md ProbeSet); probe
   code runs with the credential-scrubbed environment (classifier
   section). An **explicit `--preset`** whose acquire or shadow
   evaluation fails (after within-preset backend retry for infra
   failures) is a hard error: **exit 1, no chain advance, no config
   change** — the operator asked for that preset. Automatic selection
   exhausting all presets → **safe-limited mode** only when no previous
   ready configuration exists (persisted `state/readiness.json`,
   data-model.md Readiness): CLI works, status/audit/doctor work, goal
   execution refuses with a clear report (FR-003), exit 3. Exhaustion
   on **re-bootstrap with a previous ready configuration** leaves that
   configuration and readiness fully intact, reports that the previous
   configuration was retained, and exits 1 — a failed re-bootstrap
   never downgrades a working system. The golden
   suite (US2) is the deeper evaluation; this probe set is the admission
   minimum before the model ever serves a goal.
5. **Ready**: build the new state generation by **copy-forward**
   (data-model.md generation carry-over: DB/policy/host-profile copied
   from the current generation, config replaced, host profile replaced
   by the fresh probe; policy from fresh defaults only if none exists,
   else carried — and a pre-bootstrap `state/policy.json` is adopted
   into the first generation and removed after success),
   candidate-check it, then — only if a live generation exists
   and its catalog-manifest copy differs from the repo manifest —
   take the pre-change `catalog_change` point of the still-live
   state, atomically swap `state/current`, then take the
   post-selection recovery point snapshot of the new generation
   (bootstrap is the only catalog-adopting operation: complete
   catalog validation before selection, and the catalog-change
   order/failure/audit/reported-id rules are normative in
   data-model.md acceptance ordering; ids allocated by the monotonic
   scan outside the restored DB, scoped to this state dir's
   `state_id` tag prefix — `S0` only when no in-scope point trace
   exists, ids never reused, foreign/legacy tags ignored —
   data-model.md RecoveryPoint identity),
   write `state/readiness.json` (`ready`), clear any safe mode, emit
   `recovery.promoted` (`flow: bootstrap`, `point_id` = the
   post-selection point — also the CLI/`bootstrap.ready` reported
   `recovery_point_id`, never the pre-change point), then
   `recovery.safe_mode_cleared` iff safe mode was cleared, then
   the GapRecord closure sweep (`gap.closed` per non-terminal
   gap for a capability the selected preset provides —
   data-model.md GapRecord), and audit the whole selection trail
   (audit order per the canonical data-model.md AuditEvent
   audit-order statement). If the pre-change point fails,
   bootstrap aborts before the swap; if the post-selection
   snapshot fails, the `current` swap is rolled back and a
   verified pre-change point is retained: first bootstrap leaves
   no config, re-bootstrap leaves the previous
   configuration/readiness/catalog fully intact; exit 1
   `recovery_point_failed`, audited. A swap failure (decided by
   re-reading `current`), a readiness-write failure, a
   safe-mode-clear failure, or a `recovery.promoted`/
   `recovery.safe_mode_cleared`/`policy.adopted`/
   `bootstrap.ready` append failure after the physical acts —
   on **every** bootstrap (catalog-change, non-catalog
   re-bootstrap, and first bootstrap alike) — compensates the
   same way: swap back (first bootstrap: remove `current`,
   leaving no config), restore the recorded readiness/safe-mode
   files verbatim (absence restored as absence; an adopted
   pre-bootstrap policy file likewise), remove the candidate,
   retain every verified point taken, and emit no further
   `gap.closed`/`policy.adopted`/`bootstrap.ready` (events
   already appended stand; a `gap.closed` append failure alone
   leaves the swap standing) — exit 1 `hard_failure`,
   `details.previous_retained: true` on re-bootstrap and
   `false` on first bootstrap, `bootstrap.failed` audited iff
   the audit is appendable, no automatic retry; a failed
   compensation (including a failed swap-back after a
   post-selection point failure) enters safe mode and reports
   `previous_retained: false` (data-model.md acceptance
   ordering). A failed re-bootstrap for
   any reason likewise leaves the previous config/readiness intact (exit codes in contracts/cli.md).
   Bootstrap holds the **maintenance lock** for its whole run (below) and
   refuses while a goal is active, or while `queued`/`paused`/`blocked`
   goals exist unless `--force` lists and overrides them.

### Goal execution (User Story 2 coding half, FR-004/005/007/008)

- `teli run "<goal>" [--cwd DIR] [--accept "<check>"]` creates a Goal,
  asks the control model to decompose it into bounded Work Units (each with
  acceptance criteria and a step/time budget), then executes serially:
  model proposes an action (shell command or file edit, typed envelope) →
  approval gate classifies it → tool executes bounded → verifier checks →
  result + evidence artifact recorded → next unit.
- Routing (FR-008) in v1 is deliberately thin: one control model from the
  operating configuration, with preset-level fallback. **Routing fallback
  design (normative, executable order — cycle 3)**: when verification of
  the same capability fails `routing_fallback_threshold` (default 2)
  times consecutively (persisted `Goal.capability_failure_counts`), the
  loop considers, in chain order, each next preset in the tier's
  `preset_chain[]` after the current preset that (a) provides the failing
  capability, (b) validates against the host profile and the goal's
  persisted effective allow-flags, and (c) is not the current preset.
  The switch then executes in exactly this order:
  1. **Acquire first, unload later**: for the first qualifying candidate,
     ensure its daemon and acquire/verify its model (download counted
     against the goal's `consumed_download_bytes`, partial downloads
     included — data-model.md Goal) while the current
     model is still resident — no VRAM is needed to fetch weights, and
     an acquire failure here costs nothing live. **Backend retry
     (cycle 4)**: an infra acquire failure (daemon start failure,
     load/network/download transient) retries the **same preset's
     next surviving backend** in validator order before the next
     preset is considered; a model-attributable failure (digest
     mismatch, license/validation) advances to the next preset. A
     candidate whose uncached model size exceeds the remaining
     download budget, or whose effective budget caps are already met
     by consumed counters (cap re-evaluation, data-model.md), is
     skipped with that reason before any acquire. **Skip vs
     exhaustion (cycle 5)**: a cap already met before the candidate
     is tried skips it (all skipped ⇒ `blocked` naming the
     capability); exhaustion caused by the tried candidate's own
     shadow/download charges fails the goal naming the budget —
     precedence and incremental charge persistence/reconciliation
     are normative in data-model.md Goal.
  2. **Brief exclusive maintenance section #1 — recovery point**: take
     the maintenance lock exclusively (lock protocol below; wait bound
     120 s), create+verify a recovery point of the pre-switch state
     (`recovery.point_created` with the candidate validation/acquire
     acceptance result in its detail), release the lock. One pre-switch
     point guards the whole fallback attempt, however many candidates
     are tried. If the lock cannot be acquired in 120 s, the fallback
     is aborted before anything live changes and the goal ends
     `blocked` naming the maintenance lock (exit 1).
  3. **Unload current → load candidate → shadow**: unload the current
     model, load the candidate, run the shadow-evaluation probe set
     (bounded as in bootstrap; audited `routing.shadow_evaluation`;
     probe tokens/API calls charged to the goal's consumed counters,
     no step consumed — data-model.md Goal). A shadow **infra**
     failure retries the same preset's next surviving backend
     (unload candidate → load same model on next backend → shadow;
     the old model is not reloaded between backend retries) before
     any next preset; a shadow **model** failure advances the preset
     chain via step 4. Shadow charges are persisted incrementally per probe
     (`routing.charge_recorded` + conditional-owner counter write,
     reconciled from audit on reclaim — data-model.md Goal). If
     accounting the shadow charges exhausts a
     token/API cap, the candidate is not swapped in: unload it,
     reload the old model, and end the goal `failed` naming the
     budget (`budget.exhausted`, exit 1) — this is exhaustion
     caused by the tried candidate, not a cap-met skip, and no
     further candidate is tried.
     Shadow cannot precede unload — one resident model (FR-009) means
     the candidate can only be probed in the current model's place.
     **Model-lock transfer**: the model lock is held by the control
     process for the whole switch and is **never released between
     unload and load**; its registry record (owner pid/start-time,
     goal, claim generation) stays the same owner throughout, only the
     resident-model field transitions current → `null` (in transition)
     → candidate, updated atomically under the lock file's flock, so no
     other process can acquire the slot mid-switch. **Same-model
     shortcut**: if the candidate's model digest, backend, and
     `context_tokens` are all identical to the resident model's, unload/
     load/shadow are skipped entirely (the resident model is already
     admitted at that context) and only the config swap (step 5) runs;
     same model at a different context or on a different backend
     unloads, reloads, and shadows like any candidate. **Adapter
     switch operation (cycle 4)**: the switch is exactly
     `stop(old_handle)` (unload model, wait VRAM free, daemon left
     running — for llama.cpp its per-model server child stops) →
     registry `resident: null` → ensure candidate daemon (already
     ensured at acquire) → `start(candidate)` → registry
     `resident: candidate`, all under the control process's held
     model lock and lock token: adapters never acquire or release
     the model lock themselves during a switch, and `start`/`stop`
     are distinct operations (contracts/task-result.md serving
     contract). An `api` candidate has no local residency: the local
     model is still unloaded, the registry records the API model as
     resident, and the lock stays held so no local model can load
     concurrently.
  4. **On candidate load/shadow failure: reload the old model** —
     unload the candidate if it loaded, reload the previous
     model/backend/context under the same held model lock, and verify
     it is resident again (load success; no repeat shadow — it was
     already admitted). Audit `routing.fallback_failed` for the
     candidate, then try the next qualifying candidate from step 1
     (the step-2 recovery point still guards). If reloading the old
     model itself fails, the goal ends `blocked` naming the reload
     failure (exit 1), a GapRecord is recorded/updated (`cause:
     reload_failed`, immediate trigger, deduplicated), and
     config/readiness still name the old preset — the next `run`'s adapter `start()`
     retries the load from a known configuration.
  5. **Brief exclusive maintenance section #2 — generation swap**: on
     shadow pass, take the maintenance lock exclusively (wait bound
     120 s), build the new generation by copy-forward with the
     candidate config incl. the live generation's
     `catalog-manifest.json` copy carried verbatim (never the
     repo's current manifest — routing does not adopt a catalog;
     a legacy generation with no copy carries the legacy-unknown
     marker, never the repo manifest — data-model.md generation
     carry-over), run the side-effect-free candidate check
     (incl. candidate preset exists in the repo catalog)
     against it in its temp directory (failure: unload candidate,
     reload old, `routing.fallback_failed`, no swap), swap `current`, update
     `state/readiness.json` (`ready`, new preset), release the lock,
     then audit `routing.fallback` (with acceptance result) and
     `recovery.promoted` (`flow: routing`), then run the
     GapRecord closure sweep (`gap.closed` per non-terminal gap
     for a capability the candidate preset provides —
     data-model.md GapRecord), before the goal continues.
     **Claim and flag recheck before swap (cycle 4)**: inside the
     exclusive section, before building/swapping the generation, the
     control process re-reads the goal row fresh and verifies the
     owner triple still matches itself and neither `pause_requested`
     nor `stop_requested` is set; a lost claim or a set flag aborts
     the swap (interruption table below) — config never swaps under
     a superseded owner or over a recorded operator interruption.
     If this lock acquisition times out after a passed shadow, the
     candidate is unloaded, the old model reloaded (step 4), and the
     goal ends `blocked` naming the maintenance lock — config never
     names a model that is not the one the goal will use.
  The goal then **continues with its consumed budget preserved**
  (persisted consumed counters stay spent; the work unit that failed is
  retried under the new preset). If no chain preset qualifies, or every
  qualifying candidate fails acquire/shadow: record/update the
  deduplicated GapRecord for the capability (`cause:
  routing_exhausted` — an immediate gap trigger, data-model.md
  Policy/GapRecord; the verified failures that tripped routing
  already counted toward `gap_failure_threshold`) and end the goal
  `blocked` naming the capability (exit 1),
  with the old model resident and the old config/readiness untouched.
  The capability registry exists as data so later releases add pools
  without redesign.
- **Routing interruption table (cycle 4, normative)**. Pause/stop are
  DB flags (SIGTERM is sent only after the flag write succeeds —
  cross-process mechanics); the loop re-reads flags and verifies the
  claim owner triple at every routing phase boundary, before unload,
  and inside the swap section (above). "Reload old" means unload any
  candidate, reload the previous model/backend/context under the held
  model lock, and verify residency; config/readiness name the old
  preset in every row until the swap commits. Pause ends the goal
  `paused` (`pause_reason = operator`, exit 5), stop ends it
  `stopped` (exit 6, stop wins over pause), claim loss makes no
  goal-state writes, audits `goal.claim_lost`, and exits 6 — in every
  claim-loss row cleanup still unloads the candidate and best-effort
  reloads the old model before releasing the model lock, because the
  next claimant's config names the old preset; if that reload fails,
  no model is left resident and the next `start()` retries the load.

  | Phase | Pause requested | Stop requested | Claim lost |
  |---|---|---|---|
  | Acquire (old resident) | Abort acquire (partial download counted, quarantined); old resident/config untouched; pause | Same cleanup; stop | Abort acquire; old resident untouched; exit 6, no writes |
  | Recovery-point section (exclusive) | Flag writers wait behind the section (30 s bound; on timeout exit 2, flag **not** set, no SIGTERM — retry); a flag recorded before the section is honoured after release, before unload: point stays verified, old resident/config; pause | Same; stop | Heartbeat age behind the verified section is reclaim-exempt (lock protocol); a claim already lost before the section aborts routing before unload, point stays verified, old resident; exit 6 |
  | Unload current | Complete the unload, reload old, then pause; reload failure → `blocked` naming reload, exit 1 | Complete unload, reload old, then stop; reload failure still stops (terminal, config old, none resident), exit 6 | Complete unload, best-effort reload old; exit 6, no writes |
  | Load candidate | Abort load, unload candidate if resident, reload old, pause; reload failure → `blocked` exit 1 | Same cleanup, then stop (reload failure still stops, exit 6) | Unload candidate, best-effort reload old; exit 6 |
  | Shadow | Abort probes (probe process group reaped, model call aborted best-effort; tokens/API calls already spent stay consumed), unload candidate, reload old, pause | Same cleanup, then stop | Same cleanup, best-effort reload old; exit 6 |
  | Reload-old (after candidate failure) | Interruption deferred until reload completes, then pause; reload failure → `blocked` exit 1 | Deferred until reload completes/fails, then stop either way, exit 6 | Deferred until reload completes/fails; exit 6, no writes |
  | Generation swap (exclusive) | A flag set before the section aborts the swap at the recheck: unload candidate, reload old, pause. During the section flag writers wait (30 s; timeout exit 2 flag-not-set, no SIGTERM, retry after). A flag set after the swap commits is honoured at the next step boundary with the candidate resident and configured — routing is not rolled back | Same, with stop | Claim recheck inside the section aborts the swap: unload candidate, best-effort reload old, exit 6, config unchanged. Claim loss detected only after the swap commits leaves the candidate configured; cleanup unloads it (next claimant loads from config), exit 6 |

  A pause/stop flag already set when the fallback threshold trips
  prevents routing from starting at all: the interruption is honoured
  at that step boundary first.
- Verification is deterministic first: exit codes, operator-supplied
  acceptance command, test suites discovered in the target repo, file-state
  assertions. Model self-assessment is recorded but never counts as proof.
- Every goal ends in exactly one of: verified completion with evidence, or a
  failure report naming the blocking step (SC-002).

### Approval gate & autonomy modes (FR-023, FR-021)

Deterministic classifier (`approval.py`) labels every proposed action
`routine` / `destructive` / `irreversible` / `outward` per the normative
rules-v1 in contracts/task-result.md: shell payloads are tokenised and
split into compound segments (each classified, worst wins; any construct
outside the enumerated grammar asks), routine tools carry **allowed-
option lists** (unlisted option asks — `find -exec`, `git diff
--ext-diff`, `pytest -p`, `make -f` outside, bare `uv run` sync risk),
paths are resolved (symlinks/`..`) against the goal workspace, unknown
executables default to ask, test/build runners are routine only inside
the workspace with no network/code-loading flags (they execute workspace
code — routine because the goal implies running the operator's project,
not because they are inert), and **writes anywhere inside Teli's own
checkout — the whole resolved repo tree, any path, no enumerated
sublist — or inside the state directory, plus the closed lockfile list
in contracts/task-result.md, are destructive regardless of workspace**
— direct self-modification through the goal loop requires operator
approval. Cycle-3 classifier closure: `/proc` and `/sys` reads are
routine only for the named safe files enumerated in
contracts/task-result.md (every other `/proc`/`/sys` path asks);
background execution (`&`, `nohup`, `setsid`, `disown`) asks;
credential assignment in **any** form asks (leading assignment,
`env NAME=value …`, `export`/`declare`/`local`/`typeset`/`readonly`
assignments, any compound segment — contracts/task-result.md),
including assignment to the custom name in `Policy.api_credential_env`
even when it matches no credential pattern; the shell
executor scrubs credential environment variables (`Policy.
api_credential_env` plus every `*_KEY`/`*_TOKEN`/`*_SECRET` name) from
the action environment and reaps the action's whole process group on
action end, timeout, stop, and claim loss.

**Trusted-workspace threat model (v1, explicit).** The approval gate is a guardrail against *direct* destructive/outward actions proposed as typed actions; it is **not containment**. Routine execution of workspace code — test/build runners, goal-created scripts, project hooks — runs as the operator's OS user and can in principle do anything that user can, including network access and writes outside the workspace (including Teli's own checkout). v1 has no OS sandbox. The operator must therefore only run goals in workspaces they trust, exactly as they would running that project's tests themselves. Sandboxing (e.g. bubblewrap, no-network, workspace-only writes) is a future hardening option, deferred beyond v1.
Classification is rule-based on the typed action envelope, not model
opinion — the model cannot talk its way past the gate. Modes:
`ask-always`, `ask-destructive` (default; asks on outward/irreversible
too — normative table in contracts/task-result.md), `never-ask`
(prompts off; budgets/audit/classification still on). In ask modes the
CLI prompts with the exact action and its classification;
non-interactive runs queue the action and pause the goal (exit 4) rather
than guessing, and `teli resume` later **re-classifies** and re-presents
the queued approval for grant/deny (contracts/cli.md). Mode/policy
changes go through `teli mode` / `teli policy set` (persisted, audited,
recovery point first) or audited AI policy revisions (Principle I);
`--mode`/`--allow-api`/`--allow-offload` flags are one-run overrides
that never persist. Budgets (steps, wall-clock, download bytes, disk,
API calls, tokens; fixed fresh-policy defaults, preset budgets as caps —
effective = min(policy, preset cap), work-unit budget =
min(remaining goal budget, per-unit cap) — in data-model.md Policy) are
enforced by the same layer; overrides require justification text
written to audit. Policy (`state/current/policy.json`) is canonical for
mode/allow-flags/budgets; the operating configuration holds only the
resolved snapshot with effective-value sources. **Interlocks**: bootstrap
and rollback refuse (exit 2, message naming the active goal) while a goal
is active, and refuse while `queued`/`paused`/`blocked` goals exist
unless `--force` lists them first; both hold the maintenance lock (below)
and check for active/queued goals **inside** the lock, closing the
claim race. `policy set`/`mode` during an active goal are accepted, audited,
and apply per the mid-goal timing table in data-model.md Policy (never
mid-action; a goal's `mode_override` beats policy mode for that goal);
`policy set`/`mode set` before first bootstrap create the state
directory and a policy file with defaults, with the recovery point
deferred to bootstrap's first point (there is no prior state to snapshot —
`mode` is sugar for `policy set autonomy_mode`, same exception); if
recovery-point creation fails, the operation that needed it aborts before
making its change, exits 1, and is audited (an AI `policy_revise` whose
recovery point fails is refused and audited, loop replans).

### Model serving on 8 GiB (FR-009)

- One resident local model at a time, enforced by a file lock + registry
  (`model_lock.py`); acquire refuses a second distinct model.
- No backend is primary. Each catalog preset declares
  `eligible_backends[]` as an ordered preference list (Ollama, llama.cpp,
  vLLM, MLX, remote API); the validator eliminates candidates by policy →
  availability → memory fit → `required_features[]` and picks the first
  survivor — deterministic, same inputs, same backend — recording every
  rejection in `selection_trail[]`/audit (research.md R-03). First
  adapters implemented: Ollama and llama.cpp (the latter stub/fixture-
  tested until `llama-server` is provisioned; reference-tier presets
  declare `[ollama]` only, hybrid-offload presets declare `[llama.cpp]`
  and require it present); vLLM/MLX/API implement the same adapter
  contract (`start/chat/stop/metrics`) as presets need them, with no
  control-loop changes (Principle VI, research.md R-03).
- Unload-after-goal semantics (e.g. Ollama `keep_alive=0`, llama.cpp server
  stop): `stop()` unloads the **model** after goal completion or idle
  timeout; wait for VRAM release before next acquire. It does not stop a
  daemon (below). Context size is set
  from the preset so weights + KV ≤ usable VRAM (usable already nets out
  the 1 GiB headroom — data-model.md formulas); on the
  reference host that means a ~6–7 GB Q4-class 8–9B model (e.g. the cached
  `qwen3.5:9b`) with modest context. 30B-class hybrid offload presets exist
  in the catalog as an opt-in for hosts whose probed RAM headroom passes
  the validator (at least 8 GiB spare after CPU-resident weights + KV);
  they are never selected on the 22 GiB/no-swap reference host
  (research.md R-04).
- Remote API backend exists only behind explicit opt-in — persisted
  `Policy.allow_api` (via `teli policy set allow_api true`) or one-run
  `--allow-api` flag on `bootstrap`/`run` — with the same envelope
  contract. On `run`, `--allow-api` permits an API backend **only if the
  bootstrapped preset declares an API backend eligible**; otherwise it is
  exit 2 with an explanation — never a silent preset switch (re-bootstrap
  with an API-eligible preset is the operator's explicit move).
- **Daemon ownership rule (normative)**: availability for Ollama is
  binary present + (daemon reachable **or startable**), so a down daemon
  never makes a provisioned backend "unavailable" (data-model.md). The
  adapter's `start()` **ensures** the daemon before acquire/shadow/goal
  execution, starting `ollama serve` if needed (audited
  `backend.daemon_started`, ownership recorded in `state/daemon.json`
  keyed by `"<backend_id>@<endpoint>"` with pid + start time —
  data-model.md DaemonRecord). A **Teli-started daemon persists across
  invocations and is left running** after bootstrap and after goals;
  `stop()` unloads the model only (`keep_alive=0`). It is stopped only
  by explicit operator action (`teli doctor --stop-daemon` — which
  refuses while a goal is active in this state dir and warns it cannot
  see other state dirs — or the operator killing the pid `teli status`
  shows). A reachable daemon with no record in this state dir's map is
  **external** (operator-started, or Teli-started under a different
  state dir) and is **never killed by Teli**, under any path; a backend
  change adds a map record, never overwrites another backend's. One-off probes
  (`doctor` reachability) never start a daemon — they report
  down-but-startable. llama.cpp's per-model server process is the
  adapter's own child and is stopped by `stop()`; that is model unload,
  not daemon ownership. Endpoint provenance per backend (Ollama
  `$OLLAMA_HOST`/default, API policy endpoint, llama.cpp/vLLM
  adapter-managed ephemeral, MLX/stub in-process), normalisation, and
  the daemon-object values for `api`/`stub`/`llama.cpp` are normative
  in data-model.md DaemonRecord; stale daemon records are cleared
  only by write-capable commands. MLX is **in-process** (no
  `mlx_http` daemon kind anywhere, cycle 5): availability is
  package + version + `darwin`/`arm64`, `startable` is always
  false, and `reachable` means a verified model-lock registry
  names it resident; llama.cpp/vLLM `reachable`/`startable` are
  the exact child-health/binary definitions in data-model.md
  DaemonRecord.

### Audit (FR-010, SC-005)

Append-only `audit.jsonl`, one JSON object per line: `ts`, `seq`, `actor`
(operator/control/recovery/system), `event`, `goal_id`/`work_unit_id`,
`evidence` (artifact hashes), `outcome`, `prev_hash` (hash chain so tampering
or truncation is detectable). Material events fsync (enumerated in
data-model.md AuditEvent, with the closed event-name list and per-event
detail schema). **Torn tail**: truncation of a torn/partial last
line (crash mid-append), its placement in the chain, and the
doctor terminal-truncation exception are the canonical
data-model.md AuditEvent audit-order statement, incorporated by
reference; the write-capable command set and torn-tail mechanics
(verify the complete-line prefix under the audit flock, a corrupt
prefix never truncated or appended to, lost seq range recorded,
seq continuing at last-valid + 1) are data-model.md AuditEvent.
Earlier lines are never rewritten, and a corrupt non-tail line
is a hard integrity error (doctor names it as `audit_chain`,
data-model.md DoctorRecord canonical enumeration). Concurrent CLI
invocations (`mode`, `stop`,
`pause`, `policy`, `bootstrap`, the control loop) all append through one
flock-serialised protocol (below) — `seq`/`prev_hash` allocation cannot
race. `teli audit` renders human-readable history; the rebuildable
SQLite audit index (`state/audit-index.db`, writer matrix) caches
it for queries and is never a source of truth. The audit log is
created pre-bootstrap by the first state-creating command
(data-model.md AuditEvent), so policy history is never outside
the chain.

### Recovery core — Plane 0 (User Story 3 basics, FR-011/013/017)

Deterministic, no model calls, importable and runnable even if the control
plane is broken (`teli doctor`, `teli rollback` work in safe-limited mode):
- **Recovery point** = git tag `teli-rp-<state_id>-<id>` on code
  (state-dir-scoped; foreign/legacy unscoped tags ignored) +
  immutable snapshot
  directory of state (config, policy, catalog manifest, DB checkpoint,
  host profile) with a hash manifest; verified by re-hashing before it
  counts (FR-011, SC-003). Ids are allocated monotonically outside any
  restored DB (scan DB + `snapshots/` + in-scope git tags + audit
  under the exclusive lock, never reused); the snapshot DB's
  self-row reads `verified=false` forever and the point state
  (`verified`/`corrupt`/`unverified`) is reconciled against the
  audit-recorded manifest hash + acceptance + tag — doctor
  re-hashes every recorded-verified point, so a corrupt formerly-
  verified point is a `snapshot_rehash` integrity failure,
  while a never-verified point is an `unverified_points`
  advisory (data-model.md DoctorRecord canonical enumeration;
  RecoveryPoint point states). Audit is never
  snapshotted/rolled back; artifacts are retained. Candidate
  acceptance uses the side-effect-free `check_candidate_generation`,
  never plain doctor (data-model.md DoctorRecord).
- **Promote** = candidate generation (copy-forward for bootstrap/
  routing/policy, snapshot copy for rollback — data-model.md generation
  carry-over) built in a temp directory, acceptance-checked there, then
  atomic `state/current` symlink swap under the exclusive maintenance
  lock, emitting `recovery.promoted` with its flow; **rollback** = the
  ordered sequence with compensating actions in data-model.md
  (schema version read from the tag via `git show` before any checkout,
  detached-HEAD checkout, swap, DB reconciliation); **safe mode** =
  CLI + audit + doctor + rollback only, goal execution disabled
  (exit 3). Persisted readiness (`state/readiness.json`) is separate
  from the safe-mode overlay; effective-readiness precedence is
  safe-mode > readiness record > unbootstrapped (data-model.md).
- **Heartbeat**: there is no heartbeat file. The recovery heartbeat is
  the active goal's claim heartbeat (refresher thread, below) plus the
  last-doctor record (`state/doctor-last.json`). With no active goal,
  heartbeat is not-applicable. **Safe-mode entry/exit (normative)**:
  entered only on a failed `doctor` integrity check, a failed rollback,
  a failed re-bootstrap leaving integrity in doubt, or operator
  `teli doctor --safe`; a stale claim is reclaimed first and safe mode
  follows only if the integrity check then fails (precedence: reclaim →
  integrity check → safe mode). Exited by `teli doctor --clear-safe`
  after all checks pass, or by a successful rollback/bootstrap.
  Safe-limited (bootstrap exhaustion with no previous ready
  configuration) is a different state: ready-less
  but integrity-sound, persisted in `state/readiness.json`; a failed
  re-bootstrap never downgrades a ready system into it. `status`
  reports the effective readiness (`unbootstrapped | ready |
  safe-limited | safe-mode`) plus the persisted record and safe-mode
  overlay separately. Doctor checks, severities, and the
  healthy/`--clear-safe` outcomes are the canonical
  data-model.md DoctorRecord enumeration, incorporated by
  reference.
- v1 isolation is classifier-level, under the trusted-workspace model
  above (recovery state not writable by direct tool actions; approval gate
  treats Teli's own checkout — the whole resolved repo tree, any path —
  the closed lockfile list, and the state
  directory as destructive write targets from any goal workspace). It is
  not OS containment. Separate-OS-user isolation, sandboxing
  (bubblewrap/no-network/workspace-only writes), and the lagged ratchet are
  deferred hardening (research.md R-07).
- **Rollback scope**: Teli's own repo checkout + state directory only,
  never a goal workspace. A dirty Teli working tree makes rollback refuse
  (exit 2, dirty paths listed) instead of discarding operator work.

### Cross-process mechanics (stop / pause / status / queue / resume)

`run`/`resume` execute in the foreground; `status`, `stop`, `pause`,
`audit`, `mode`, `policy` are separate CLI invocations sharing
`<state-dir>/current/teli.db` (SQLite WAL, through the generation
pointer) + `<state-dir>/audit.jsonl`, where state-dir resolves
once (`--state-dir` > `$XDG_STATE_HOME/teli` > `~/.local/state/teli` —
this fallback chain is the only one, everywhere). Global options
(`--state-dir`, `--json`, `--quiet`) come **after the subcommand**
(`teli status --json`, never `teli --json status`).

- **Single-active claim**: exactly one goal is active at a time. Claiming
  is one SQLite transaction (`BEGIN IMMEDIATE`) performed while holding a
  **shared** flock on `<state-dir>/maintenance.lock` (below): check no
  goal is `planning`/`running`, then transition the claimant to
  `planning`, recording claim ownership on the Goal (`claim_owner_pid`,
  `claim_owner_start_time`, `claim_heartbeat_at`, and
  `claim_generation` incremented — the fencing token).
  `run` with another goal active persists its goal `queued` (with its
  effective `allow_api`/`allow_offload`/`mode_override` persisted on the
  Goal at submission, so an orphaned queued goal keeps the operator's
  intent) and **blocks in the foreground**, polling, until it can claim;
  `resume` behaves the same. Concurrent `resume` of the same goal
  therefore serialises — two loops never run one goal.
  **FIFO fairness**: claim order is by (`queued_at`, `seq`); the claim
  transaction enforces oldest-first — a younger invocation cannot claim
  ahead of an older queued goal, it keeps polling. Queue persistence is
  crash recovery, not a daemon: **only `queued` goals are orphan-picked-up**
  (`paused`/`blocked` never are — explicit `resume` only). The next
  `run` invocation executes the **oldest queued orphan first, in the same
  invocation** (approval prompts shown as usual), then its own goal,
  repeating FIFO until its own goal has run; its exit code is its **own
  goal's outcome**, with each orphan outcome reported in output. If an
  orphan pauses for approval (exit-4 condition) or operator pause, the
  invocation exits with that code (4/5) and its own goal remains
  `queued`; an orphan ending verified/failed/blocked/stopped does not
  stop the invocation. `teli resume` also accepts `queued` goals
  directly. One stated exception: an **explicitly requested**
  `teli resume <GOAL_ID>` takes priority over the FIFO queue (operator
  intent beats queue order), still under the single-active claim —
  **starvation bound**: after 3 consecutive explicit-resume jumps over
  the same oldest queued orphan, the next claim must take that orphan
  first (the 4th explicit-resume invocation executes the orphan, then
  the resumed goal; the counter resets when the orphan is claimed).
  A waiting invocation whose goal is completed/stopped/paused by another
  invocation (orphan pickup, `stop`, `pause`) exits with **that
  outcome's exit code** (verified 0, failed/blocked 1, approval pause 4,
  operator pause 5, stopped 6) and a message naming what happened.
- **Stale-claim reclaim**: on any claim attempt, a `planning`/`running`
  goal whose owner is dead (pid gone or start-time mismatch — pid reuse),
  or whose `claim_heartbeat_at` is stale (> 120 s) with the owner pid
  not verifiably alive, or stale > 900 s regardless of pid liveness
  (hung owner; brief exclusive maintenance sections may legitimately
  delay the refresher — lock protocol below; heartbeat age behind a
  verified exclusive holder record covering the goal (recorded
  `goal_id`, or unknown-null) is exempt from
  the 900 s reclaim, cycle 4; a dead covering or unknown-null
  holder's synthesized release grace likewise defers reclaim —
  lock protocol below), is
  transitioned to
  `blocked` with `blocked_reason = interrupted` and `claim_generation`
  incremented, audited (`goal.interrupted`), and the claim proceeds — a
  killed control process never wedges the queue. The operator
  force-releases/revives such a goal through the normal `teli resume`
  blocked path (retry/replan/abandon).
- **Claim fencing (normative)**: a dedicated **heartbeat refresher
  thread** in the control process refreshes `claim_heartbeat_at` every
  10 s — including during model calls, shell execution, and approval
  waits — by conditional update on the owner triple (pid, start time,
  `claim_generation`); 0 rows updated sets the lost-claim flag. The loop
  checks owner+generation **at every step boundary, before executing a
  classified action (after any approval grant), and before every
  goal-state write** (writes are conditional on the owner triple). On
  losing the claim the loop stops executing immediately — **an
  in-flight shell action's process group is killed at once** (SIGTERM
  to the group, 2 s grace, SIGKILL, reap; the executor registers the
  live process group precisely so claim loss, stop, and timeout can
  reap it), an in-flight model call is aborted best-effort — performs
  no further actions and no goal-state writes, appends
  `goal.claim_lost` to audit, reports
  `interrupted: claim lost to another invocation`, and the foreground
  invocation exits 6. A reclaimed-and-revived old owner is therefore
  fenced by generation even if its process resumes.
- **Maintenance lock (normative, cycle-3 protocol)**: `<state-dir>/
  maintenance.lock`, an `flock`. It exists so a generation swap can
  never interleave with a DB write. **Shared holders** (brief, one
  write transaction each): the claim transaction, and **every DB flag/
  state writer** — `pause`/`stop` flag writes, the heartbeat refresher,
  and the control loop's goal-state/step-boundary writes. Every such
  writer **re-resolves `current` fresh for each write** (resolves the
  symlink, opens that generation's DB, writes, closes); no writer
  caches a resolved DB path or connection across a swap, so a write
  after a swap lands in the new generation's copy-forwarded DB, where
  the goal row and its claim triple were carried. Shared acquisition
  waits: claim attempts poll 1 s up to **30 minutes**, then exit 2
  (`maintenance in progress; goal remains queued`); `pause`/`stop` and
  other flag writers wait up to **30 s**, then exit 2 with the flag
  **not** set (retry is the operator's move — the message says so);
  the refresher tries for up to 5 s and otherwise **skips that beat**
  (next beat in 10 s; the stale-claim window below absorbs brief
  exclusive sections). **Exclusive holders**: `bootstrap` and
  `rollback` for their whole run; `policy set`/`mode set` and AI
  `policy_revise` for their recovery-point + candidate-generation +
  swap section; routing fallback for its two brief sections (recovery
  point, generation swap — routing design above). Exclusive
  acquisition waits up to **120 s** (polling), then fails: operator
  commands exit 2, an AI `policy_revise` is refused + audited
  (`policy.revision_refused`, step consumed, loop replans), routing
  aborts as specified above. **No lock upgrade, ever**: a process
  holding the lock shared never requests it exclusive while holding
  shared — it releases shared first. That is what makes routing's
  exclusive acquisition during goal execution deadlock-free: execution
  itself holds **no** maintenance lock (the claim transaction's shared
  hold ended before execution began), so the routing control process
  first verifies its own goal is the active claimant (owner triple
  matches itself), then requests exclusive as a fresh acquisition;
  the only shared holders it can wait behind are brief flag/claim
  transactions, which drain — a claim transaction behind it sees the
  active goal and does not claim, and other claimants wait shared
  behind the exclusive section under the 30-minute bound. Bootstrap/
  rollback acquire exclusive **first**, then check for active and
  queued/paused/blocked goals **inside** the lock — so a claim either
  commits before the check (and is seen) or waits behind the lock; the
  race is closed. `policy set` during an active goal takes exclusive
  briefly (snapshot + candidate generation + swap); claims and flag
  writers wait behind it under their bounds above. **Brief
  exclusive-section bound (cycle 4)**: policy/routing exclusive
  sections during an active goal have a **maximum hold target of
  30 s**. The snapshot/copy set is size-bounded to make that
  attainable: before entering a brief section the operation estimates
  the copy set (DB file + WAL + config/policy/host-profile/
  catalog-manifest); if it exceeds **512 MiB**, a policy change
  during an active goal refuses exit 2 (`maintenance_timeout`,
  nothing changed, retry when no goal is active — with no active goal
  the section may hold longer) and a routing fallback aborts before
  unload with the goal `blocked` naming the exclusive-section size
  bound (exit 1). Bootstrap and rollback hold exclusive for their
  whole run with no active goal and are not brief sections. The 30 s
  figure is a target, not a mid-section abort: a section that
  overruns completes (aborting mid-swap would be worse), and the
  consequences are stated — pause/stop flag writers wait 30 s and
  then **fail exit 2 with the flag not set and no SIGTERM sent; the
  operator retries**, so pause/stop during a long exclusive section
  is **not guaranteed** on the first attempt. **Holder record +
  release grace (cycle 5, fields completed cycle 6)**: **every**
  exclusive holder — `bootstrap`, `rollback`, `policy`
  (`policy set`/`mode set`/AI `policy_revise`), `routing` (both
  brief sections), and `doctor` (`--safe`/`--clear-safe`/
  `--stop-daemon`/`--retire-point`, and plain doctor's exclusive
  safe-mode-entry phase) — writes
  `<state-dir>/maintenance-holder.json`
  `{schema_version, holder, last_released}` atomically after
  acquiring, where each of `holder`/`last_released` is `null` or
  `{holder_kind, operation, pid, process_start_time, goal_id,
  goal_id_unknown, acquired_at, released_at}`: `holder_kind` is
  exactly `bootstrap|rollback|policy|routing|doctor`, `operation`
  is a short string naming the section (e.g. `routing_swap`,
  `doctor_clear_safe`), `goal_id` is the covered goal or `null`:
  for **every** holder kind it is the `planning`/`running` goal
  active at acquisition, else `null` (routing's own goal is that
  goal; read from the live generation's DB at acquisition, and
  `null` when no live generation/readable DB exists).
  `goal_id_unknown` (bool, required on every entry) records
  **why** `goal_id` is `null`: `true` exactly for an
  **unknown-null** entry — a live generation exists but its DB
  is unreadable or `current` unresolvable, so an active goal
  cannot be ruled out — and `false` for a recorded goal and for
  **known-none** (readable DB with no `planning`/`running` goal,
  or no live generation). No kind that can read the active goal
  records `null` over it — doctor, bootstrap, and rollback
  sections block that goal's refresher exactly as policy/routing
  sections do, so they cover it too (bootstrap/rollback then
  refuse on it inside the lock; the record still covers the
  refresher delay their refusal caused); the one `null` that can
  sit over an active goal is unknown-null, and because its
  section blocked that goal's refresher for its whole duration
  it **covers any goal** for exemption/grace matching, exactly
  as a covering entry covers its recorded goal.
  `released_at` is `null` while held. **Before releasing the
  flock** the holder moves its record into `last_released` with
  `released_at` set and sets `holder: null` — retained, not
  removed. An unknown-null holder's release does the same and
  thereby **confers grace like a covering holder**: replacing
  an earlier `last_released` extends any prior covering grace
  (later `released_at`, and the unknown-null entry matches any
  goal), never erases or shortens it; a known-none release
  confers no grace. **Holder-record write failure (normative)**:
  an acquire write (including folding a pre-existing covering
  entry, below) that fails **fails the section closed before its
  body runs** — the flock is released, nothing the section would
  have changed is changed, and the failure is reported in the
  operation's existing integrity-failure shape (bootstrap/
  rollback/operator policy/doctor `--stop-daemon`/
  `--retire-point`: exit 1 `integrity_failure`, daemon/point
  untouched; plain/`--safe`/`--clear-safe` doctor: exit 1 doctor
  object, safe mode untouched; AI `policy_revise`: refused;
  routing: fallback aborted, goal `blocked` exit 1, old
  model/config untouched or candidate unloaded and old reloaded
  per section), auditing the operation's existing failure event
  when the audit is appendable — no holder-specific event
  exists. A release write is retried while the flock is still
  held for up to 5 s; if it still fails, the `holder` entry is
  left in place, the flock is released (the completed section is
  not undone and its exit is unchanged), and the failure is
  reported in the operation's output. A holder process that
  stays alive (routing/AI policy) retries the release write at
  its next step boundary and before its next exclusive section;
  a holder that exits leaves a dead entry whose release the
  next observer synthesizes (below), and a next exclusive holder
  that does not itself cover the same goal first **folds** a
  pre-existing covering or unknown-null `holder` entry into
  `last_released`
  (`released_at` = fold time) before overwriting `holder`, so a
  failed release cannot be silently overwritten — a fold-write
  failure is an acquire failure, above. **Grace is never
  overwritten (cycle 6)**: a new exclusive holder acquiring during
  a previous holder's grace window writes only the `holder`
  field and leaves `last_released` untouched, so the earlier
  section's grace survives a following section; `last_released`
  is replaced only by a later release. That replacement cannot
  lose the grace: a following holder that acquired while the
  goal was still active recorded that same goal (above), so its
  release replaces `last_released` with an entry covering the
  same goal and a later `released_at` — grace is thereby
  **extended** to the following release, never erased by it,
  however long the following section blocked the refresher.
  A known-none release (`goal_id: null`,
  `goal_id_unknown: false`) may replace a covering grace — no
  goal was active at that holder's acquisition, i.e. no live
  owner still needs it — and confers no grace of its own; an
  unknown-null release replaces it only with an entry that
  covers any goal from a later `released_at`, extending the
  grace (above). **Dead holder without
  release (last HIGH)**: an exclusive holder that dies mid-section
  (crash/kill) never performs that release write, so its `holder`
  entry is left covering the goal while only an earlier, possibly
  expired, grace sits in `last_released` — yet the section blocked
  the refresher until death (the flock frees only when the process
  dies), so a live owner blocked behind it for > 900 s must not
  become reclaimable merely because the covering holder died
  instead of releasing. The first write-capable observer to find a
  non-null `holder` that fails pid + start-time verification (pid
  gone, or start-time mismatch = pid reuse — the same liveness
  check as for claim owners) with a non-null `goal_id`, or
  unknown-null (`goal_id: null`, `goal_id_unknown: true` — it
  blocked a possibly-active goal's refresher for its whole
  section, so its death must not strip the grace either),
  **synthesizes the release**: under a shared maintenance hold (the
  claimant already holds one; a stale-record clearer takes one
  briefly, so no new exclusive holder can interpose and be
  clobbered) it atomically moves that entry into `last_released`
  with `released_at` = the detection time and sets `holder: null`,
  exactly as a live release would, except the timestamp is
  detection, not death (death time is unknowable, somewhere in
  `[acquired_at, detection]`; detection is when the exemption
  would otherwise vanish, so grace runs from there). Ordinary
  release grace then applies unchanged: heartbeat age is exempt
  until the earlier of `released_at + 120 s` and the first
  refresher beat after it (`claim_heartbeat_at > released_at` —
  the refresher, unblocked when the flock freed at death, normally
  beats within one 10 s interval and ends grace with a fresh
  heartbeat); reclaim polling below defers while that grace is
  active and the owner verifies alive, and if the refresher never
  beats (hung owner) or the owner dies, grace expiry/death lets
  reclaim proceed normally — synthesis delays a hung owner's
  reclaim by at most the 120 s grace, never wedges it. The
  synthesized entry replaces any earlier `last_released` (its
  `released_at` is later, so grace is extended, never shortened,
  exactly as a following holder's live release extends it), and
  the dead entry is thereafter an ordinary retained grace record:
  cleared only after grace expiry, never during grace. A
  synthesizer re-reads the record immediately before the atomic
  rename and abandons synthesis if `holder` is no longer the dead
  entry it detected (already synthesized), so concurrent
  synthesizers cannot shorten the window below 120 s from first
  detection. A dead known-none holder (`goal_id: null`,
  `goal_id_unknown: false`) covered no goal and is simply stale
  (its `holder` field cleared, any covering `last_released`
  preserved, no grace conferred); a dead holder whose
  goal's owner is also dead confers no deferral (reclaim polling
  requires a live owner) and reclaim proceeds. Read-only commands
  never synthesize or clear. If the synthesis write itself fails,
  a claimant that detected the dead covering or unknown-null
  holder still defers
  reclaim until detection + 120 s or a post-detection beat
  (in-memory anchor, not refreshed by polling) and never reclaims
  inside that window; the record is left for the next write-capable
  observer. A new exclusive holder acquiring over a dead holder's
  entry need not synthesize first **when it records that same
  still-active goal itself** (for a dead unknown-null entry,
  when it records the still-active goal that entry may have
  covered): its live exemption — and its own release or
  synthesized release — covers the refresher delay
  continuously. When it cannot (unknown-null over an unreadable
  DB, or a different goal), it folds the covering or
  unknown-null entry into `last_released` first (write-failure
  rule above); the folded unknown-null entry confers grace
  from the fold time like any synthesized release.
  Shared holders write no record. A verified live holder (pid +
  start time match) covering a goal — recorded `goal_id`, or
  unknown-null covering any goal — exempts that goal's
  heartbeat age from the
  900 s stale-claim reclaim for the section's duration **and
  through the release grace** recorded in `last_released`: until
  the earlier of `released_at + 120 s` and the first successful
  refresher beat after release (`claim_heartbeat_at >
  released_at`). **Reclaim polling (shared behaviour, cycle 6)**:
  every claim path (`run` claim, `resume` claim, orphan pickup)
  applies the same deferral — the claimant reads the holder
  record inside its shared hold (so it cannot race a release
  write), and while grace is active, the record covers the goal
  (`goal_id` equal to it, or an unknown-null entry), and the
  owner pid + start time verify alive, it **releases the
  shared hold and polls every 1 s** (re-acquiring shared and
  re-reading the record each poll, so exclusive sections are
  never blocked by the wait) until grace ends, the owner dies,
  or the claim wait bound (30 minutes) expires; only then does
  reclaim proceed or the claim time out. A dead owner's record
  confers no grace. A retained record whose grace has expired is
  stale and is cleared only by a write-capable command, never
  during an active grace window; a dead covering or
  unknown-null holder's entry is synthesized into grace
  (above), never simply cleared while it covers (or may cover)
  a goal; a dead known-none entry is cleared as stale and
  confers no grace. Doctor's per-form lock protocol (plain shared,
  `--safe`/`--clear-safe`/`--stop-daemon`/`--retire-point` exclusive, 120 s bounds)
  is normative in data-model.md DoctorRecord. **Lock ordering**:
  maintenance lock before daemon lock before audit lock, never the
  reverse; a writer that
  needs both takes maintenance first (recovery-point creation audits
  inside its exclusive section under this order), and flag writers
  release shared before appending their audit event. All config/
  policy/daemon/host-profile/readiness writes are atomic: tmp file in
  the same directory + fsync file + rename + fsync directory;
  `current` swaps the same way (tmp symlink + rename + fsync dir).
- **Audit append lock**: every audit writer takes an exclusive `flock`
  on `<state-dir>/audit.lock`; inside the lock it reads the tail
  (`seq`, `prev_hash`), appends its record(s), and fsyncs if material,
  then releases. No code path appends to `audit.jsonl` outside this
  protocol, so the hash chain cannot fork under concurrent invocations.
- **Writer matrix (cycle 4, normative)**. Every state writer, its
  lock, wait bound, whether it re-resolves `current`, its failure
  behaviour, and its audit event. Lock ordering maintenance → daemon
  → audit; model lock is held by the control process and never taken
  while holding maintenance shared. "Re-resolve" = resolve `current`
  fresh for that write, never a cached generation path.

  | Writer (object) | Lock | Wait | Re-resolve | On failure | Audit |
  |---|---|---|---|---|---|
  | `run` goal insertion (Goal row `queued`) | maintenance shared + DB `BEGIN IMMEDIATE` | 120 s | yes, inside the hold | timeout/refusal exit 2/3, **no goal persisted** | `goal.submitted` appended inside the hold (maintenance → audit) before release |
  | Claim / reclaim / resume claim (Goal claim fields) | maintenance shared + DB transaction | poll to 30 min | yes | timeout exit 2, goal stays `queued`/`paused` | `goal.claimed` / `goal.interrupted` / `goal.resumed` |
  | Heartbeat refresher (`claim_heartbeat_at`) | maintenance shared | 5 s, then skip beat | yes, per beat | 0 rows = claim lost (fencing); skipped beat absorbed by stale rules + holder exemption | `goal.claim_lost` by the loop |
  | Goal/work-unit/action state + consumed counters (step boundary) | maintenance shared, conditional owner triple | 30 s | yes | 0 rows = claim lost, no further writes, exit 6. **Shared timeout**: the next action/step does not start, the loop audits `goal.blocked` naming the maintenance timeout and exits 1; the goal row still reads `running` until stale-claim reclaim transitions it to `blocked`/`interrupted` (the audit event is the record meanwhile) | per-transition `goal.*`/`action.*` |
  | Pause/stop flag (`pause_requested`/`stop_requested`) | maintenance shared | 30 s | yes | timeout exit 2, flag not set, **no SIGTERM**, retry | `goal.pause_requested`/`goal.stop_requested` only on successful newly-set flag |
  | Direct stop of queued/paused/blocked goal | maintenance shared + DB transaction | 30 s | yes | timeout exit 2, goal unchanged, retry | `goal.stop_requested` + `goal.stopped` |
  | Policy/mode change + AI `policy_revise` (RP + candidate generation + swap) | maintenance exclusive (brief section) | 120 s | candidate built from live generation inside the hold | timeout: operator exit 2 nothing changed; AI refused, step consumed. RP failure: abort before change, exit 1 / refused | `recovery.point_created`/`point_verified` or `point_failed`, `policy.revised` (+ `budget.override` on a budget raise) or `policy.revision_refused`, `recovery.promoted` |
  | Bootstrap (generation + swap + RP + readiness + safe-mode clear + gap closure) | maintenance exclusive, whole run | 120 s to acquire | n/a (builds generation) | any failure leaves previous config/readiness intact (or none on first bootstrap), exit 1/2/3 per contract; swap/readiness/safe-clear/`recovery.promoted`/`bootstrap.ready` append failure on any bootstrap path compensates per data-model.md (swap back or `current` removal, verbatim restore, candidate removed, points retained; failed compensation enters safe mode, `previous_retained: false`) | `bootstrap.*`, `recovery.point_*`, `recovery.promoted`, `recovery.safe_mode_cleared` iff cleared, `gap.closed` |
  | Routing RP section; routing swap section (+ readiness) | maintenance exclusive (brief sections) | 120 s each | yes, claim/flag recheck inside swap section | RP-section timeout: fallback aborted, goal `blocked` exit 1, old resident. Swap-section timeout: unload candidate, reload old, `blocked` exit 1 | `recovery.point_*`, `routing.fallback`/`fallback_failed`, `recovery.promoted`, `gap.closed` |
  | Rollback (candidate generation + checkout + swap + reconcile + readiness/safe-mode) | maintenance exclusive, whole run | 120 s to acquire | n/a | compensating actions per data-model.md; exit 1, safe mode if integrity in doubt | `recovery.rollback` + `recovery.promoted`, or `recovery.rollback_failed` |
  | Plain doctor (`doctor-last.json`, torn-tail truncation, stale daemon-key clear; safe-mode entry on integrity failure) | maintenance shared for checks, then release + exclusive to enter safe mode; daemon lock for map clear; audit flock for truncation/event | 120 s each | yes, under shared hold; re-resolve + recheck under exclusive | shared timeout exit 2 writing nothing; exclusive timeout exit 1, problems named, safe mode not entered, warning | `audit.tail_truncated` if any, `doctor.checked`, `recovery.safe_mode_entered` if entered |
  | Doctor `--safe` / `--clear-safe` (safe-mode file + `doctor-last.json`) | maintenance exclusive | 120 s | yes | timeout exit 2, safe mode untouched; `--clear-safe` with integrity problems exit 1, safe mode remains | `doctor.checked`, `recovery.safe_mode_entered`/`_cleared` |
  | Doctor `--stop-daemon` (daemon kill + map key clear) | maintenance exclusive, then daemon lock | 120 s | yes | active goal/external/no record exit 2, daemon untouched | `backend.daemon_stopped` |
  | Daemon record write (adapter `start()` ensuring daemon) | daemon lock (brief map read-modify-write); bootstrap already holds maintenance exclusive, run/routing take daemon lock alone | 30 s | endpoint from config snapshot | timeout: daemon may be running unrecorded — treated as external thereafter, never killed; start proceeds only if reachable, else infra failure | `backend.daemon_started` |
  | Stale daemon-key / stale pidfile / stale pre-bootstrap policy / stale holder-record clearing | daemon lock for the map; atomic unlink otherwise; holder-record synthesis/clearing under a shared maintenance hold; **write-capable commands only** | 30 s (map) | n/a | read-only commands never clear or synthesize; a dead covering holder (`goal_id` non-null) or dead unknown-null holder (`goal_id: null`, `goal_id_unknown: true`) is synthesized into `last_released` grace, never simply cleared, while a dead known-none holder (`goal_id_unknown: false`) is cleared as stale with no grace; a failed clear/synthesis is an advisory under the canonical check for that record (`stale_daemon_record`/`stale_pidfile`/`stale_pre_bootstrap_policy`/`stale_holder_record`, data-model.md DoctorRecord enumeration), never fatal, and leaves the record for the next write-capable observer | none (doctor reports the advisory in `doctor.checked`) |
  | Audit append (any event) | audit flock exclusive | blocking flock (brief) | n/a | prefix verified under the flock before any truncation/append; only-torn tail truncation and `audit.tail_truncated` placement per the canonical data-model.md AuditEvent audit-order statement; corrupt prefix (torn fragment or not) never truncated/appended to | the event itself; `audit.tail_truncated` for truncation |
  | Pidfile (`run.pid`) | none (atomic rename, owner-only removal) | n/a | n/a | stale pidfile ignored by read-only, removed by next write-capable | none |
  | Model-lock registry (`model-lock.json`) | model-lock flock held by owner; registry atomic rename | acquire: refuse if held by another live owner | n/a | second distinct model refused (FR-009) | none (residency in `routing.*`/`bootstrap.*`) |
  | Artifact store + index row | none for content-addressed file; maintenance shared for the DB index row | 30 s (index) | yes (index) | state-ceiling check before write; orphan artifact files are harmless. **Shared timeout** on the index row: the artifact file stays (orphan, hash still citable as evidence), the step ends `blocked` naming the timeout, exit 1 | evidence refs in the owning event |
  | GapRecord insert/update/close | maintenance shared, conditional owner when in-goal (bootstrap closure inside its exclusive hold) | 30 s | yes | claim lost = no write. **Shared timeout**: `gap.recorded`/`gap.updated`/`gap.closed` is still appended (audit is the source), the row write is deferred and reconciled by the next write-capable command that reads gaps (insert-if-absent by audit seq; update by dedup key + occurrence count; closure by `gap.closed` seq; never double-counted/double-closed); doctor reports a missing index row as the `gap_index_row` advisory until then (data-model.md DoctorRecord canonical enumeration). A failed `gap.closed` append leaves the gap open for the next successful swap's sweep, swap standing (data-model.md GapRecord) | `gap.recorded` / `gap.updated` / `gap.closed` |
  | Pre-bootstrap policy (`state/policy.json`) | maintenance exclusive if state dir exists, else atomic create | 120 s | n/a (no generation) | invalid key/value exit 2, nothing written | `policy.revised` once an audit log exists; deferred RP stated in output |
  | Maintenance holder record | written by the exclusive holder itself (`holder` field on acquire, `goal_id` = goal active at acquisition for every holder kind, with `goal_id_unknown: true` exactly when that goal was unreadable (unknown-null, covering any goal) and `false` for a recorded goal or known-none; moved to `last_released` with `released_at` before flock release, retained for grace; a new holder never overwrites an active grace on acquire, and its release — covering or unknown-null — extends that grace to its own `released_at`, while a known-none release confers no grace); a dead covering or unknown-null holder's release is synthesized into `last_released` (`released_at` = detection time) by the first write-capable observer under a shared hold | n/a | n/a | expired-grace record confers no exemption; cleared by next write-capable command, never during active grace; synthesis-write failure still defers that claimant's reclaim to detection + 120 s / post-detection beat; unknown-null release/synthesis confers grace covering any goal and extends a prior covering grace, known-none confers none; acquire-write failure fails the section closed before its body, release-write failure retries 5 s under the flock then leaves the `holder` entry for synthesis/fold (lock protocol) | none |
  | Doctor `--retire-point` (point retirement + `doctor-last.json`) | maintenance exclusive; audit flock for `recovery.point_retired`/`doctor.checked` | 120 s | yes | ineligible point/missing justification exit 2, corrupt audit exit 1 `integrity_failure`, nothing written in either case | `recovery.point_retired`, `doctor.checked` |
  | State-identity record (`state/state-id.json`) | maintenance exclusive, atomic create-if-absent at first state creation; recovery rewrite by next write-capable command | 120 s | n/a (outside generations) | losing creator adopts the winner's record; disagreeing traces are integrity, never a silent re-mint | none (identity rides in `recovery.point_created`) |
  | Resume-jump counter (`state/resume-jumps.json`) | maintenance shared, inside the claim transaction | claim wait bound | n/a (outside generations) | timeout = claim timeout, counter unchanged; corrupt file treated as count 0, rewritten on next claim, doctor `resume_jump_counter` advisory (data-model.md DoctorRecord canonical enumeration) | none |
  | Generation id allocation (`gen-<ULID>`) | maintenance exclusive (candidate build) | section bound | n/a | collision regenerates the id; never reuses/overwrites a generation dir | `recovery.promoted.detail.generation_id` |
  | Audit index (`state/audit-index.db`) | audit flock, after the append it indexes | blocking flock (brief) | n/a (outside generations, never rolled back) | missing (beside an existing audit log)/corrupt/stale index is the `audit_index` advisory only (data-model.md DoctorRecord canonical enumeration); next write-capable command rebuilds it from `audit.jsonl` under the audit flock (doctor on a corrupt audit appends nothing and does not rebuild); read-only commands never rebuild/create/write it, scan JSONL directly, and report it only as stated (status `warnings[]` `audit_index: …`, audit stderr warning / no extra `--json` line, other read-only commands no field; exit codes unchanged) | none |
  | Routing charge reconciliation (`Goal.charge_reconciled_seq`) | maintenance shared, inside reclaim/resume-claim transaction | claim wait bound | yes | applied exactly once by seq; timeout = claim timeout, charges remain in audit for the next attempt | `routing.charge_recorded` (the source events) |

  **`run` eligibility + insertion are atomic (cycle 4)**: readiness
  (incl. missing/corrupt readiness record), safe-mode overlay,
  preset eligibility for `--allow-api`/`--allow-offload`, `--mode`,
  and `--cwd` are checked and the Goal row inserted inside one
  shared-maintenance hold with `current` re-resolved inside it, so a
  concurrent bootstrap/policy/routing/rollback swap cannot change
  the configuration between check and insertion; `goal.submitted`
  is appended before the hold is released. Refusals persist no goal.
  `resume` likewise re-checks readiness inside its claim
  transaction. Claim eligibility for a queued goal is re-checked at
  claim time under the same rule.
  **Writer-matrix stores (cycle 5, normative)**:
  - **Resume-jump counter**: `state/resume-jumps.json`
    `{schema_version, oldest_queued_goal_id, count, updated_at}`,
    outside any generation (queue fairness is not generation
    state). `oldest_queued_goal_id` is a goal id or **`null`**
    (exactly when `count` is 0 — no jumps are being counted
    against anyone); `count` is an int ≥ 0; `updated_at` is the
    last write's timestamp. Written atomically inside the claim
    transaction under the shared hold, with exactly these
    transitions: an explicit-resume claim that jumps the current
    oldest queued goal `G` sets `{G, count+1}` when the recorded
    id is already `G`, else `{G, 1}`; claiming the oldest queued
    goal itself (FIFO, orphan pickup, or the starvation-bound
    claim) resets to `{null, 0}`; a claim that jumps nobody and
    does not take the oldest queued goal leaves the record
    unchanged; if the recorded goal is no longer queued (stopped,
    claimed, or absent after rollback) the next claim check
    resets to `{null, 0}` before evaluating jumps — a stale id
    never counts against a different goal. **Rollback** does not
    roll this file back (the stale-id reset covers it). A corrupt
    file is treated as `{null, 0}`, reported by doctor as the
    `resume_jump_counter` advisory (data-model.md DoctorRecord
    canonical enumeration), and rewritten on the next
    claim — it never blocks a claim.
  - **Generation ids**: `gen-<ULID>` allocated at candidate-build
    time under the exclusive hold, regenerated on any collision
    with an existing `generations/<gen-id>` or `.tmp-` dir, never
    reused; recorded in `recovery.promoted` and as the `current`
    symlink target (data-model.md generation carry-over).
  - **SQLite audit index**: `state/audit-index.db`, outside any
    generation and never rolled back (audit itself never is), one
    table `audit_index(seq INTEGER PRIMARY KEY, ts, actor, event,
    goal_id, work_unit_id, outcome, hash)` plus
    `audit_index_meta(key, value)` holding `indexed_through_seq`.
    It is a **cache, never a source**: write-capable commands
    update it under the audit flock after appending; read-only
    commands use it only when `indexed_through_seq` reaches the
    audit tail, otherwise they scan `audit.jsonl` directly and
    write nothing. A missing (beside an existing audit log)/
    corrupt/stale index is the doctor `audit_index` advisory
    (data-model.md DoctorRecord canonical enumeration); the next
    write-capable command rebuilds it from the JSONL under the
    audit flock. Queries (`audit --goal`, status gap counts)
    must return identical results with or without it.
    **Read-only reporting of a bad index (normative)**: a corrupt
    index (unreadable, schema-mismatched, or
    `indexed_through_seq` beyond the audit tail), a missing
    index beside an existing audit log, or a stale index
    (`indexed_through_seq` behind the tail) is the `audit_index`
    advisory (data-model.md DoctorRecord canonical enumeration):
    read-only commands (`status`, `audit`,
    `policy show`, `mode` show, `rollback --list`, resume-list)
    never rebuild, create, delete, or otherwise write the index
    (its bytes — or absence — are unchanged by the read), derive
    every reported value by scanning `audit.jsonl`/the DB
    directly, and keep their usual exit codes. `status` reports
    it as one `warnings[]` entry `audit_index: <text>` (never in
    `integrity_problems[]`, exit still 0); `audit` renders the
    JSONL scan with a stderr warning naming `audit_index` in
    human mode and **no extra final line** in `--json` mode
    (the torn-tail/corrupt-audit final lines remain the only
    non-event lines, and the exit code is decided by the audit
    chain alone); the other read-only commands report no index
    field and are otherwise unaffected. Doctor reports it in
    `advisories[]` under that canonical check and, being
    write-capable, rebuilds it under the audit flock
    when it appends — on a corrupt audit it appends nothing, so
    it does not rebuild then either.
  - **Shared-lock timeout outcomes** are stated per writer in the
    matrix above; the general rule: a timed-out shared write
    changes nothing, sends no signal, and the caller's stated
    exit/retry behaviour applies — no shared writer retries
    silently past its bound or proceeds on a stale generation.
- **Stop/pause**: `teli stop`/`teli pause` set `Goal.stop_requested` /
  `Goal.pause_requested` in the DB (the mechanism — a shared-lock,
  re-resolve-per-write transaction per the lock protocol; 30 s wait
  bound, then exit 2 flag-not-set) and, **only after the flag write
  has succeeded** and only when the pidfile verifies a live control
  process for that same goal, SIGTERM that process as a latency
  optimisation. A failed/timed-out flag write sends **no SIGTERM**
  (cycle 4) — a signal without the recorded flag would be an
  unrecorded interruption. Successful flag writes audit
  `goal.pause_requested`/`goal.stop_requested`; the pause/stop
  guarantee during a brief exclusive section is retry-on-exit-2, as
  stated in the lock protocol.
  **Pidfile lifecycle (normative)**: `<state-dir>/run.pid` contains
  `{schema_version, pid, process_start_time, goal_id}` and is owned by
  the control process holding the claim: that process writes it
  atomically immediately after claiming, rewrites `goal_id` when it
  moves to the next goal (orphan pickup), and removes it on exit,
  pause, block, or terminal outcome **only if pid + start time still
  match itself** (never another process's pidfile). A waiting
  invocation writes no pidfile until it claims. The pidfile is trusted
  only if the pid is alive and its start time matches (pid-reuse
  check); a stale pidfile is ignored by read-only commands (`status`
  never removes it) and removed by the next write-capable command that
  encounters it. The loop polls the flags between actions and before
  each model turn; SIGTERM is handled by finishing/killing the current
  action's process group per budget rules and then honouring the flag
  — never by dying mid-write. **Stop wins over pause**
  if both flags are set. Stop → goal `stopped` (terminal,
  `stop_requested` cleared, foreground exits 6); pause → goal `paused`
  (`pause_reason = operator`, `pause_requested` cleared as the pause
  takes effect and again on resume claim) at the next step boundary,
  foreground invocation exits **5** (operator pause; 4 is reserved for
  approval-required pause).
- **Resume**: a goal paused on a queued approval (including a queued
  less-asking `policy_revise` from `never-ask`) persists its queued
  `Action` (`approval = queued`, `Goal.queued_action_id`); `teli resume
  [GOAL_ID]` reconstructs state from SQLite + audit after the original
  process has exited, **re-classifies** the queued action against
  current workspace/policy/mode (showing any change, grant afresh if it
  rose), and continues the loop in the foreground under the claim.
  `blocked` goals re-present the blocking step with retry/replan/abandon
  (contracts/cli.md). Deny/replan cycles consume goal step budget.
- `status` reads DB + `daemon.json` + `doctor-last.json` +
  `readiness.json` + `safe-mode.json`, never the model and never
  starts a daemon; it is read-only (never truncates a torn audit tail,
  never removes a stale pidfile). With no active goal it reports
  heartbeat not-applicable.
- **Exit codes for `run`/`resume` (normative, contracts/cli.md)**:
  0 verified · 1 failed or blocked (blocking step named) · 2 usage/
  config/not-bootstrapped/maintenance-timeout · 3 safe-limited or
  safe-mode refusal · 4 approval-required pause (queued approval) ·
  5 operator pause took effect · 6 stopped externally or claim lost.

### Testing strategy

| Layer | What | Gate |
|---|---|---|
| Unit | probe parsers (fixture outputs), catalog validator, approval classifier, budgets, audit hash chain, model lock, snapshot verify | every commit |
| Integration | bootstrap on reference host (zero-download + simulated missing model), goal loop against a stub model backend, CLI contract tests | every commit (stub), nightly/manual (real model) |
| Golden tasks | curated coding tasks in throwaway repos with deterministic acceptance (tests pass, file diffs match criteria); pass rate tracked per model/preset | preset/model changes |
| Fault injection | corrupt snapshot hash, kill control mid-goal, unavailable model, full disk budget, malformed catalog, daemon-down bootstrap (startable Ollama), claim fencing (revived stale owner executes nothing **and its in-flight shell process group is killed**), maintenance-lock races (bootstrap vs claim; routing exclusive sections vs pause/stop flag writers; refresher re-resolve across a generation swap), routing fallback candidate shadow failure → old model reloaded, re-bootstrap exhaustion retaining previous ready config | recovery changes |
| Drills | restore-from-recovery-point on cloned state; safe-mode entry/exit | release |

Success criteria mapping (v1 measurement proxies defined in spec.md):
SC-001 reference-host bootstrap + ≥20 simulated host profiles;
SC-002 golden suite ≥20 tasks, ≥90% verified-or-named-failure outcome
accounting; SC-003 promotion audit check; SC-004 ≥20 injected failures
(≥10 pre-/≥10 post-promotion) in drills, post-promotion restore rate
≥95% for any n≥10 (no rounding in the operator's favour); SC-005 audit trace query;
SC-006 not-applicable in v1; SC-007 asserted in its v1 guardrail form
(no promoted improvements, no self-modification mechanism, direct
Teli-checkout writes destructive — trusted-workspace model, not
containment). Recorded as such, not silently dropped. Full statistical forms remain the feature targets.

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
catalog/                 # models/presets/profiles/abilities/backends/probes.json + manifest.json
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

Documented, operator-approved deviations/scoped claims from constitution
defaults (see Constitution Check for evidence/scope/rollback impact):
Principle IV lagged ratchet and Principle VI per-ability pools, both
deferred until self-modification / multi-model capacity exists; and
Principle II's scoped claim (config/policy changes proven before
promotion in v1; isolated-copy candidate evaluation deferred with
evolution, FR-012 partial). No other violations.
