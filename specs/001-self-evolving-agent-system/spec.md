# Feature Specification: Self-Evolving Computer-Use Agent System

**Feature Branch**: `[001-self-evolving-agent-system]`  
**Created**: 2026-12-25  
**Status**: Clarified 2026-12-27; plan/tasks complete; analyze remediation cycles 1–3 applied 2026-12-27 (v1 slice annotated below)  
**Input**: User description: "see @old-project/SPECIFICATION.md , you are not forced to take it work by word by to see the meaning of those specs and choose the specs for the current project according to them."

## Clarifications

### Session 2026-12-27

- Q: What must the first working release of Teli include for you to call it a success? → A: Bootstrap on a host plus coding/terminal goal execution with audit and rollback basics; GUI computer-use and self-evolution come later.
- Q: Which machines must the first release actually run on? → A: Linux x86_64 with NVIDIA GPU first (the operator's machine as reference host); portable design, other hosts validated later.
- Q: Where should Teli models come from by default in the first release? → A: Local-first — catalog models run on the host; remote APIs only if the operator opts in.
- Q: By default, which actions should Teli ask permission for before doing them? → A: Only destructive, irreversible or outward-facing actions; routine work is free. This is a default only — other autonomy modes (ask-always, never-ask) must remain available and switchable.
- Q: How should the operator talk to Teli in the first release? → A: CLI in the terminal — submit goals, status, audit, stop. Richer surfaces may wrap the same core later.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Bootstrap and Operate on a New Host (Priority: P1)

As an operator, I want the system to inspect the machine it is installed on and configure itself
to run usefully on that machine, so I can start giving it goals without manually selecting models,
runtimes, or capability settings.

**Why this priority**: Without reliable host-aware startup, no other capability can be used. This is
the minimum viable product: a system that can come up on a supported host and accept work.

**Independent Test**: Can be fully tested by installing the system on a clean supported host,
starting it, and confirming it produces a host profile, selects a compatible operating
configuration, completes a readiness check, and accepts a simple user goal.

**Acceptance Scenarios**:

1. **Given** a supported host with no prior system configuration, **When** the operator starts the
   system for the first time, **Then** the system records a host capability profile, selects a
   compatible operating configuration, and reaches a ready state.
2. **Given** a host that cannot support the preferred configuration, **When** startup selection
   fails validation or readiness checks, **Then** the system falls back to the next compatible
   configuration and reports the outcome without requiring manual repair.
3. **Given** a host with limited connectivity, **When** required remote resources are unavailable,
   **Then** the system uses locally available approved resources or a safe limited mode and clearly
   reports what capabilities are unavailable.

---

### User Story 2 - Complete Computer-Use and Coding Goals (Priority: P1)

As an operator, I want to give the system high-level goals that may require software work, terminal
actions, file changes, browser use, or desktop interaction, so it can complete real computer tasks
end to end.

**Why this priority**: The core mission is useful computer-use assistance. Bootstrapping alone has no
user value unless the system can execute tasks.

**Independent Test**: Can be fully tested by submitting representative goals (a coding change, a
terminal/file task, and a desktop or browser task) and confirming the system plans work, executes
actions, verifies outcomes, and returns evidence of completion or a clear failure report.

**Acceptance Scenarios**:

1. **Given** a ready system and a software task with acceptance criteria, **When** the operator
   submits the task, **Then** the system produces the requested changes, verifies them against the
   stated criteria, and returns a result with evidence.
2. **Given** a task that requires desktop or browser interaction, **When** the system executes the
   task, **Then** it observes the screen/state, performs the necessary actions, and confirms the
   expected visible outcome or reports why it could not.
   *(v1 status: deferred — GUI/browser half, see FR-006; v1 records a gap and reports clearly
   instead. Full scenario retained for the later feature.)*
3. **Given** a task that requires multiple steps and different capabilities, **When** the system
   works on the task, **Then** it decomposes the work into bounded steps, tracks progress, and
   completes the goal or returns a partial result with remaining blockers.

---

### User Story 3 - Recover Safely from Bad Changes (Priority: P2)

As an operator, I want the system to protect itself from bad self-changes and runtime failures, so a
faulty update or malfunction can be diagnosed and rolled back without losing the ability to recover.

**Why this priority**: A self-modifying, computer-operating system is high-risk. Recovery is required
before broader autonomous evolution can be trusted.

**Independent Test**: Can be fully tested by introducing a known-bad change or simulated failure in an
isolated trial and confirming the system detects the failure, preserves a known-good state, restores
operation, and records the incident.

**Acceptance Scenarios**:

1. **Given** a known-good system state, **When** a proposed change fails validation before promotion,
   **Then** the live system remains unchanged and the failure evidence is recorded.
2. **Given** a promoted change that causes a verified health or acceptance failure, **When** the
   failure is detected, **Then** the system restores the last known-good state or enters a safe
   limited mode that preserves recovery capability.
3. **Given** a corrupted or incompatible working state, **When** recovery is initiated, **Then** the
   system can restore required state from a verified snapshot and resume or safely halt with an
   auditable report.

---

### User Story 4 - Improve Only When Evidence Shows a Gap (Priority: P3)

As an operator, I want the system to improve itself based on real capability gaps and measured
results, so it becomes more capable over time without unnecessary risky changes.

**Why this priority**: Self-evolution is a key product goal, but it must be constrained by evidence
and recovery to avoid regressions and drift.

**Independent Test**: Can be fully tested by presenting a repeated, verified capability gap and
confirming the system records the gap, evaluates a candidate improvement in isolation, promotes it
only when acceptance criteria improve, and records the decision evidence.

**Acceptance Scenarios**:

1. **Given** repeated verified failures caused by a missing capability, **When** the system reviews
   the evidence, **Then** it creates a gap record that identifies the needed capability, observed
   failures, and acceptance criteria for improvement.
2. **Given** a candidate improvement, **When** it is evaluated, **Then** the system tests it in
   isolation against the relevant acceptance checks and compares results to the current baseline
   before promotion.
   *(v1 status: deferred — no evolution engine in v1, see FR-016; v1 records gap evidence only.
   Full scenario retained for the later feature.)*
3. **Given** no verified gap, **When** the system is operating normally, **Then** it does not make
   speculative self-modifications to live behavior.

---

### User Story 5 - Preserve Operator Visibility and Control (Priority: P3)

As an operator, I want to inspect what the system decided, why it decided it, and what it changed,
and I want to be able to stop it, so I can trust and govern autonomous operation.

**Why this priority**: Visibility and intervention are necessary for safe use, debugging, and
governance, especially when the system can act on the computer and modify itself.

**Independent Test**: Can be fully tested by running a task that triggers decisions and a controlled
change, then confirming the operator can review the audit history, current state, and outcomes, and
can interrupt or stop execution.

**Acceptance Scenarios**:

1. **Given** the system has completed actions or made decisions, **When** the operator requests
   status or history, **Then** the system presents the current state, key decisions, evidence, and
   resulting changes in a reviewable form.
2. **Given** the system is executing a task or evaluation, **When** the operator issues a stop or
   shutdown instruction, **Then** the system halts further actions safely and records the
   interruption.
3. **Given** a material policy or capability change, **When** the change is applied, **Then** the
   audit record includes what changed, why, the evidence used, and the recovery point.

---

### Edge Cases

- What happens when host resources are too limited for the preferred operating configuration?
- How does the system handle a model, tool, or runtime that is available but fails readiness checks?
- What happens when a task requires permissions, credentials, or network access that are not
  available?
- How does the system handle a desktop/browser action target that has moved, is obscured, or differs
  from the expected state?
- What happens when two tasks compete for the same exclusive resource or would exceed resource
  budgets?
- How does the system handle an improvement that passes local checks but causes a regression in an
  unrelated capability?
- What happens when audit storage, snapshots, or configuration records are missing or corrupted?
- How does the system handle ambiguous or unsafe operator goals?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST inspect the host environment at startup and produce a capability profile
  covering compute, memory, storage, operating environment, available runtimes, connectivity, and
  relevant policy constraints.
- **FR-002**: System MUST select an initial operating configuration that is compatible with the host
  capability profile and recorded policy constraints before accepting normal work.
- **FR-003**: System MUST provide a deterministic safe fallback path when preferred startup
  selections are unavailable, invalid, or fail readiness checks.
- **FR-004**: System MUST allow the operator to submit high-level goals and MUST convert accepted
  goals into bounded, trackable work units with acceptance criteria.
- **FR-005**: System MUST support software-engineering work, including reading and modifying project
  files, running command-line tasks, and verifying results against stated criteria.
- **FR-006**: System MUST support computer-use work, including observing screen or application state,
  performing user-interface actions, and verifying expected outcomes.
  *(v1 status: deferred beyond v1 per Clarifications/Scope Boundaries; v1 keeps the capability-
  registry seam and records a gap when such work is requested.)*
- **FR-007**: System MUST maintain a shared task state that records goals, active work, results,
  evidence, open questions, and completion status.
- **FR-008**: System MUST route work to the most suitable available capability for the task and MUST
  provide a fallback when the selected capability fails verification.
- **FR-009**: System MUST enforce exclusive use of capacity-limited resources to prevent conflicting
  simultaneous use that would exceed the host's safe operating envelope.
- **FR-010**: System MUST record material decisions, actions, evaluation results, and changes in an
  append-only audit history with timestamps and evidence references.
- **FR-011**: System MUST create verified recovery points before promoting changes that affect live
  behavior or system structure.
- **FR-012**: System MUST evaluate proposed live changes in isolation before promotion, including
  checks that cover affected capabilities and existing critical capabilities.
  *(v1 status: partial — pre-promotion validation (shadow-evaluation probe set, acceptance checks)
  plus a verified recovery point before any live config/code change; full isolated evaluation of
  self-changes is deferred with self-evolution.)*
- **FR-013**: System MUST restore the last known-good state or enter a safe limited mode when a
  verified integrity, health, or acceptance failure indicates the current state is unsafe.
- **FR-014**: System MUST detect capability gaps only from verified evidence such as repeated
  failures, unmet acceptance criteria, or unsupported operator requests.
- **FR-015**: System MUST create a gap record for each verified capability gap that states the
  needed capability, observed evidence, affected scope, and acceptance criteria for improvement.
- **FR-016**: System MUST compare candidate improvements against the current baseline using
  objective acceptance criteria before promotion.
  *(v1 status: deferred beyond v1 — no candidate improvements are promoted in v1; the golden-task
  suite is kept as the future baseline.)*
- **FR-017**: System MUST keep recovery capability available across normal updates and self-changes,
  including preserved recovery points and a verified restore path.
- **FR-018**: System MUST allow the operator to inspect current status, task progress, decision
  history, and applied changes.
- **FR-019**: System MUST allow the operator to pause, interrupt, or shut down active work at any
  time.
- **FR-020**: System MUST treat external models, tools, and downloadable artifacts as untrusted until
  their integrity and compatibility have been verified.
- **FR-021**: System MUST apply resource and safety limits by default for downloads, storage use,
  execution time, step counts, and external exposure, and MUST record any policy override with
  justification.
- **FR-022**: System MUST keep governance, requirements, and implementation planning as separate
  managed artifacts so changes to one do not silently rewrite the others.

- **FR-023**: System MUST support multiple autonomy modes governing when operator approval is
  required (at minimum: ask before any state change; ask only before destructive, irreversible
  or outward-facing actions; never ask). The default mode is ask-only-before-destructive;
  the active mode MUST be switchable by the operator and revisable by the AI under the
  constitution, with changes recorded in the audit history.

- **FR-024**: System MUST provide a command-line interface in v1 through which the operator
  submits goals, inspects status and audit history, and pauses or stops work. Additional
  interfaces (web, messaging) are out of scope for v1 but MUST NOT be precluded by the design.

### Key Entities *(include if feature involves data)*

- **Host Profile**: The observed capabilities, constraints, and policy-relevant facts about the
  machine where the system runs.
- **Operating Configuration**: The selected set of capabilities, models/tools, limits, and runtime
  choices used for a specific host and mission.
- **Goal**: An operator-requested outcome with context, constraints, and acceptance criteria.
- **Work Unit**: A bounded task derived from a goal, assigned to a capability, with status,
  budget, evidence, and result.
- **Capability**: A named ability the system can perform (for example planning, coding, terminal
  execution, desktop control, or document understanding) with acceptance criteria and candidate
  providers.
- **Artifact**: A produced or observed item used as evidence, such as a file change, screenshot,
  log, report, or test result.
- **Recovery Point**: A verified restorable snapshot of system state that can be used for rollback.
- **Gap Record**: Evidence-backed description of a missing or insufficient capability, including
  failure evidence and required improvement criteria.
- **Audit Event**: An append-only record of a material decision, action, evaluation, change, or
  operator intervention.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On a supported host, 95% of first-time startup attempts reach a ready or safe-limited
  state within 15 minutes without manual configuration.
- **SC-002**: At least 90% of operator-submitted goals in a representative acceptance suite end with
  either verified completion evidence or a clear failure report that identifies the blocking step.
- **SC-003**: 100% of promoted live changes have an associated verified recovery point and recorded
  acceptance-check result before promotion.
- **SC-004**: In recovery drills, 100% of injected pre-promotion failures leave the live system
  unchanged, and at least 95% of injected post-promotion failures restore a known-good or
  safe-limited state within 5 minutes.
- **SC-005**: 100% of material decisions and live changes can be traced to an audit record
  containing timestamp, actor/role, evidence reference, and outcome.
- **SC-006**: Across a defined regression suite, promoted improvements produce no more than a 2%
  drop in pass rate for unaffected existing capabilities.
- **SC-007**: In a 30-day observation window, zero speculative live self-modifications occur without
  a linked gap record and acceptance criteria.

**v1 measurement proxies** (full statistics above are the feature-level targets; v1 is judged on
these observable minima, recorded in quickstart-results — see plan.md Testing strategy):
SC-001: bootstrap exercised on the reference host (zero-download, ≤2 min) plus ≥20 simulated host
profiles (fixture probes: missing GPU, low VRAM/RAM, offline, missing runtimes, unsatisfiable
presets), each reaching `ready` or `safe-limited` with audited reasons and no manual repair.
SC-002: golden suite of ≥20 curated coding tasks; ≥90% end in verified completion or a failure
report naming the blocking step (outcome accounting is the criterion, not raw pass rate).
SC-004: ≥20 injected failures in drills (≥10 pre-promotion, ≥10 post-promotion); 100% of
pre-promotion injections leave the live system unchanged, and post-promotion injections
restore known-good/safe-limited within 5 minutes at a rate of ≥95% for any sample size
n≥10 (failures allowed = floor(0.05·n); rounding in the operator's favour is not
permitted — at n=10 that is 10/10, at n=20 at most 1 failure). SC-006 remains not-applicable in v1
(no promoted improvements); SC-007 is asserted in tests in its v1 form: no
self-modification mechanism exists and direct writes anywhere inside Teli's
own checkout (whole tree) are destructive-classified — but under the trusted-workspace model (plan.md, contracts/
task-result.md) that is a guardrail, not containment: routine execution of trusted
workspace code is not sandboxed in v1, so SC-007 is not claimed "by construction"
against code the operator's workspace itself runs.

## Assumptions

- The initial operator is a technical or semi-technical user who can install the system and provide
  high-level goals.
- For v1, a supported host is Linux x86_64 with an NVIDIA GPU (reference host: the operator's machine); the design remains portable to other hosts, which are validated in later releases.
- Supported hosts provide sufficient resources for at least one safe operating configuration, even if
  that configuration has reduced capability.
- Model providers are local-first by default: catalog models run on the host, and remote APIs are
  used only when the operator explicitly opts in. Offline operation is supported when required
  resources are already available locally.
- Desktop and browser automation depend on the host's available accessibility/screen-control
  permissions and interface availability.
- Initial releases prioritize correctness, recoverability, and auditability over maximum autonomy or
  peak performance.
- Weight training/fine-tuning on end-user hosts is out of scope; improvement is limited to
  configuration, capability selection, workflow, and artifact evolution unless a later specification
  expands scope.
- Distributed multi-host execution is out of scope for this specification.

## Dependencies

- Access to host system information and permissions needed for capability probing.
- Access to at least one compatible model/runtime source (local cache, bundled resource, or approved
  remote provider).
- Host permissions for file system, terminal, and (when used) screen capture/input control.
- Operator-provided mission goals and any credentials required for external services the operator
  asks the system to use.

## Scope Boundaries

**First release (v1) scope** (clarified 2026-12-27):

- Host-aware bootstrap and configuration selection (User Story 1).
- Coding and terminal/file goal execution with verification (the coding half of User Story 2).
- Audit history, recovery points and rollback basics (User Stories 3 and 5, basic form).
- Deferred beyond v1: desktop GUI / browser computer-use, and evidence-driven self-evolution (User Story 4).

**In scope** (full feature, across releases):

- Host-aware bootstrap and configuration selection.
- Goal-driven planning, execution, verification, and reporting for coding and computer-use tasks.
- Capability routing, fallback, and resource arbitration.
- Auditability, recovery points, rollback/safe mode, and operator interruption.
- Evidence-driven self-improvement and controlled promotion of changes.

**Out of scope**:

- Training model weights on the operator's host as a core capability.
- Voice-first interaction as a required capability.
- Mobile device control as a required capability.
- Multi-host distributed orchestration as a required capability.
- Unverifiable claims of improvement without recorded evidence. 
