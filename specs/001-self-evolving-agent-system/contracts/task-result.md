# Contract: Task / Action / Result envelopes (v1)

**Feature**: `001-self-evolving-agent-system`

Internal contract between control loop, tools, verifier, and any future
surface (web/messaging/MCP). All envelopes are JSON, schema-versioned
(`schema_version: 1`), validated with pydantic on every boundary crossing.
The model proposes; deterministic code disposes.

## WorkUnit task envelope (control → executor)

```json
{
  "schema_version": 1,
  "task_id": "01J...",
  "goal_id": "01J...",
  "seq": 3,
  "title": "Fix failing parser test",
  "capability": "coding",
  "cwd": "/home/operator/project",
  "instructions": "…bounded, self-contained…",
  "acceptance": [
    {"kind": "command", "run": "pytest tests/test_parser.py -q", "expect_exit": 0}
  ],
  "budget": {"max_steps": 20, "max_wall_seconds": 900},
  "context_refs": ["artifact:<sha256>", "file:src/parser.py"]
}
```

Rules: instructions must be executable without hidden conversation state;
acceptance entries are deterministic checks (command exit, file assertion,
schema validation); budget is enforced by the executor, not advisory.

## Action envelope (model → approval gate → tool)

Exactly one action per model turn (batching is a later optimisation).

```json
{
  "schema_version": 1,
  "action_id": "01J...",
  "task_id": "01J...",
  "kind": "shell | file_edit | file_read | network | system",
  "payload": { "command": "pytest -q" },
  "rationale": "verify the fix"
}
```

Payloads by kind:
- `shell`: `{command, cwd?, timeout_seconds?}`
- `file_edit`: `{path, diff}` (unified diff; applied atomically, pre-image
  hash checked)
- `file_read`: `{path, range?}`
- `network`: `{method, url, body_ref?}` (outward by default)
- `system`: `{operation, args}` (process, service, package operations)

The approval gate adds, deterministically:
`classification: routine|destructive|irreversible|outward`,
`approval: not_required|approved|denied|queued`, `classified_by: rules-v1`.
A model-supplied classification field is ignored if present.

Classification defaults (rules-v1, extensible as data):
- `file_read`, reads inside workspace, test/build commands → routine
- edits inside goal workspace → routine; edits outside → destructive
- `rm`, overwrite outside workspace, `git push --force`, kill → destructive
- network writes, publish/send/spend, credential use → irreversible/outward
- package installs from network → outward (download budget applies)

## Result envelope (executor/verifier → control)

```json
{
  "schema_version": 1,
  "task_id": "01J...",
  "status": "verified | failed | blocked",
  "summary": "Parser test passes; 1 file changed.",
  "evidence": ["artifact:<sha256>"],
  "checks": [
    {"acceptance_index": 0, "passed": true, "detail": "exit 0, 12 passed"}
  ],
  "actions_taken": 4,
  "blocking_step": null
}
```

Rules: `verified` requires every acceptance check passed — model opinion
never upgrades a failed check. `failed`/`blocked` must name
`blocking_step` and include evidence. Evidence artifacts are
content-addressed and immutable.

## Serving adapter contract (control → backend)

```text
start(model_record, context_tokens) -> handle     # acquires model lock
chat(handle, messages, tools) -> response         # structured output
stop(handle)                                      # unload, wait VRAM free
metrics(handle) -> {load_seconds, peak_vram_mib, tokens_per_second}
```

Backends: none primary. Each catalog preset declares eligible backends
(Ollama, llama.cpp, vLLM, MLX, remote API); the validator selects per
preset+host and audits the choice (research.md R-03). Remote API is
reachable only with `allow_api` policy opt-in; hybrid-offload presets only
with `allow_offload` opt-in and validator RAM-headroom pass (R-04). No backend may bypass the
model lock for local weights (FR-009).
