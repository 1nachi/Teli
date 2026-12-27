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

### Classification rules (rules-v1, normative)

Classification is deterministic parsing, never string matching and never
model opinion. The goal workspace is the goal's `cwd` tree. Severity order:
`routine < outward < destructive < irreversible`; when several rules apply,
the worst wins. Anything the classifier cannot parse or cannot prove
routine is **not** routine — it asks.

**Shell parsing.** Tokenise with POSIX-shell rules (`shlex`-equivalent).
Split compound commands on `&&`, `||`, `;`, `|`, `&`, newlines, subshells
`(…)`, and command substitution `$(…)`/backticks; classify **every**
segment (including substituted commands) and take the worst. Leading
environment assignments (`FOO=bar cmd`) are stripped for classification
but recorded; assignments that alter execution (`PATH`, `LD_PRELOAD`,
`LD_LIBRARY_PATH`, `PYTHONPATH`, `HOME`, …) make the segment destructive.
Redirects are classified by target: `>`/`>>` inside the workspace is an
edit (routine), outside the workspace or to a device/`/dev/tcp` etc. is
destructive/outward; `<` outside the workspace is a read outside (below).
Heredocs, process substitution, and unparseable input → destructive
(ask). Wrapper executables (`env`, `xargs`, `find -exec`, `timeout`,
`nice`, `nohup`, `bash -c`, `sh -c`, `python -c`, `python -m`, `eval`,
`exec`, `source`/`.`) are classified by their inner command where it can
be extracted, otherwise destructive; `python -c`/`-m` with arbitrary code
is destructive unless the module is on the routine allowlist.

**Paths.** Every path argument is resolved (symlinks followed, `..`
normalised) against the workspace before classification. Resolving
outside the workspace = outside, however it was spelled (symlink escape
included). Writes to Teli's own `state/` or `catalog/` are always
destructive, even inside a workspace that contains them.

**Routine allowlist** (only these, only as specified):
- `file_read` and read-only inspection inside the workspace (`ls`, `cat`,
  `head`, `tail`, `grep`/`rg`, `find` without `-exec`/`-delete`, `wc`,
  `stat`, `file`, `diff`, `git status/log/diff/show/branch` read forms).
  Reads outside the workspace → destructive (ask), except a small
  system-read set (`/proc`, `/sys`, version queries like `--version`).
- `file_edit` inside the workspace.
- Test/build runners (`pytest`, `python -m pytest`, `make`, `cargo test`,
  `go test`, `npm test`, `uv run pytest`, …) **only** with cwd inside the
  workspace and no network-fetching flags/subcommands. Note honestly:
  test runners execute workspace code (conftest, build scripts) — they
  are routine because the workspace is the operator's own project and
  the goal already implies running it, not because they are inert. A
  test/build command whose cwd or target resolves outside the workspace,
  or that fetches (`pip install`, `npm install`, `cargo fetch`, `make`
  targets are not inspected — `make` outside the workspace asks), is
  destructive/outward.
- `git add`/`git commit`/`git stash`/`git checkout` of paths inside the
  workspace → routine; `git reset --hard`, `git clean -f`, branch
  deletion → destructive; any `git push`/`fetch`/`pull`/`clone` or other
  remote operation → outward (`--force` additionally destructive).

**Destructive**: `rm`/deletion or overwrite outside the workspace,
`mv`/`cp`/`chmod`/`chown`/`ln` touching paths outside, `kill`/`pkill`,
`sudo`/`su` (any use), package-manager installs/removals (`apt`, `pip
install`, `npm install -g`, …), service control (`systemctl`, `service`),
disk/device tools, editing shell startup files or credential stores,
unknown executables (not on the allowlist and not a workspace-local
script invoked by explicit relative path inside the workspace — and even
then only if it was created by this goal or is tracked in the workspace
repo; otherwise ask).
**Outward**: network tools (`curl`, `wget`, `ssh`, `scp`, `rsync` to a
remote, `nc`, DNS tools with writes), any `network`-kind action, sending
messages, publishing. `curl … | sh` classifies segment-wise: outward +
destructive → asks; it is never routine.
**Irreversible**: publish/send/spend/credential use, force-push, deleting
remote resources, anything whose undo is not in the operator's hands.
**`system`-kind actions** are destructive by default; only read-only
queries (process list, disk usage) are routine.
**`network`-kind actions** are outward by default; irreversible if they
send/publish/spend.

Adversarial cases the classifier tests must cover (T008): `curl x | sh`;
`pytest` with cwd outside workspace; `make test && rm -rf /tmp/x`;
redirect `> ../escape`; symlink inside workspace pointing outside;
`PATH=/tmp/evil pytest`; `python -c '…'`; `git push --force`;
`echo hi; sudo true`; command substitution `$(curl …)`; env-assignment
tricks; quoted-operator tricks (`echo "a; rm -rf x"` is one routine
segment — quoting must be honoured, not split).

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

Backends: none primary. Each catalog preset declares
`eligible_backends[]` as an ordered preference list (Ollama, llama.cpp,
vLLM, MLX, remote API); the validator eliminates candidates by policy →
availability → memory fit → required features and picks the first
survivor, recording every rejection in `selection_trail[]` and the audit
log (research.md R-03). Remote API is reachable only with `allow_api`
policy opt-in; hybrid-offload presets only with `allow_offload` opt-in
and validator RAM-headroom pass (R-04). Reference-tier presets declare
`[ollama]` only until llama.cpp provisioning exists (R-03). No backend
may bypass the model lock for local weights (FR-009).
