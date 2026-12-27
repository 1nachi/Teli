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
routine is **not** routine — it asks. Allowlists below are **allowed-option
lists**: an option not listed for a routine tool makes the segment ask
(destructive), even if it looks harmless. Inverting this (forbidden lists)
is how `find -exec` class bugs happen.

**Shell grammar.** Tokenise with POSIX-shell rules (`shlex`-equivalent).
The only compound forms classified segment-wise are `&&`, `||`, `;`, `|`,
`&`, newlines, subshells `(…)`, and command substitution `$(…)`/backticks —
every segment (including substituted commands) is classified and the worst
wins. **Any other shell construct asks (destructive)**: parameter expansion
`${…}`, arithmetic expansion `$((…))`, brace expansion `{a,b}`, process
substitution `<(…)`/`>(…)`, heredocs/herestrings, `case`/`if`/`for`/
`while`/`until`/`select`, function definitions, `time`/`command`/`coproc`/
`exec`/`eval`/`source`/`.`, and anything unparseable. Quoting is honoured:
`echo "a; rm -rf x"` is one segment, not two.
Redirects — all forms `>`, `>>`, `2>`, `2>>`, `&>`, `&>>`, `<>`, `>|`,
`<`, `<<<` (herestring asks, above) — are classified by **resolved
target**: write-redirect inside the workspace is an edit (routine),
outside the workspace, into Teli's own checkout/state (below), or to a
device/`/dev/tcp` etc. is destructive (outward for network devices);
read-redirect `<` outside the workspace is a read outside (below);
`2>/dev/null` and `>/dev/null` are routine.
Leading environment assignments (`FOO=bar cmd`) are stripped for
classification but recorded. Assignments to execution-altering variables
make the segment destructive; the list is **closed** by name and prefix:
`PATH`, `HOME`, `SHELL`, `ENV`, `BASH_ENV`, `ZDOTDIR`, `IFS`, `CDPATH`,
and any name starting `LD_`, `DYLD_`, `GIT_`, `PYTHON`, `NODE_`, `UV_`,
`PIP_`, `NPM_CONFIG_`, `CARGO_`, `RUSTFLAGS`, `GOFLAGS`, `JAVA_TOOL_`,
`_JAVA_OPTIONS`, `RUBYOPT`, `PERL5OPT`, `LUA_PATH`, `LUA_CPATH`. Any other
assignment is recorded and does not change classification.
Wrapper executables (`env`, `xargs`, `timeout`, `nice`, `nohup`, `bash -c`,
`sh -c`, `python -c`, `python -m`) are classified by their inner command
where it can be extracted exactly, otherwise destructive; `python -c`/`-m`
with arbitrary code is destructive unless the module is on the routine
allowlist (`pytest` via the test-runner rule below). `env` with any
execution-altering assignment (above) is destructive.

**Paths.** Every path argument is resolved (symlinks followed, `..`
normalised) against the workspace before classification. Resolving
outside the workspace = outside, however it was spelled (symlink escape
included).

**Teli's own checkout is never routine to write (SC-007).** Writes —
`file_edit`, shell redirects, `cp`/`mv`/`tee`/`sed -i`/etc. targets — that
resolve inside Teli's own repo checkout under `src/`, `.specify/`,
`.git/` (hooks included), `catalog/`, `state/`, or to `pyproject.toml`,
or anywhere inside the resolved state directory, are **destructive
regardless of the goal workspace** — including when the workspace *is*
Teli's repo. v1 has no self-modification, approved or otherwise, through
the goal loop: changing Teli itself is operator work outside a goal, or a
later feature with recovery-point promotion. (Reads of Teli's checkout
follow the normal workspace rules.)

**Routine allowlist** (only these, only with the listed options; any other
option asks):
- `file_read` inside the workspace; `file_edit` inside the workspace
  (subject to the Teli-checkout rule above).
- Read-only inspection inside the workspace, allowed options only:
  `ls` (`-l -a -h -R -t -S -1 --color=never`), `cat` (`-n`), `head`/`tail`
  (`-n N`, `-c N`; `tail -f` asks — unbounded), `wc`, `stat`, `file`,
  `diff` (no `--output`; plain two-file form), `grep`/`rg` (search flags
  only; no `--pre`, no `-f` file outside workspace), `find` (predicates
  `-name -iname -path -type -maxdepth -mindepth -size -mtime -newer -empty
  -print -print0` only — **never** `-exec`/`-execdir`/`-ok`/`-okdir`/
  `-delete`/`-fprintf`/`-fls`/`-fprint`/`-fprint0`/`-ls`).
  Reads outside the workspace → destructive (ask), except a small
  system-read set (`/proc`, `/sys`, `--version`/`-V` queries).
- `git` read forms, allowed options only: `status` (`--porcelain`,
  `--short`, `--branch`), `log`/`show`/`diff` (pathspecs inside workspace;
  **never** `--output`, `--ext-diff`, `--textconv`, `--open-files-in-pager`),
  `branch` with no args or `--list`/`-a`/`-r`/`-v` only (any other `branch`
  form, incl. `-D`/`-d`/`-m`, is destructive), `rev-parse`, `ls-files`.
- Test/build runners, cwd and all path arguments inside the workspace,
  no network-fetching or code-loading-from-outside flags. Note honestly:
  test runners execute workspace code (conftest, build scripts) — they
  are routine because the workspace is the operator's own project and
  the goal already implies running it, not because they are inert.
  Per runner: `pytest`/`python -m pytest` — no `-p`/`--override-ini`/
  `-o` pointing outside, no `--rootdir` outside, no plugin autoload from
  outside the workspace; `make` — no `-f`/`--file` outside, no `-C`
  outside (targets are not inspected; that residual risk is accepted and
  recorded, which is why cwd must be the workspace); `cargo test|build` —
  no `--manifest-path` outside, `--offline` required if a lockfile change
  would fetch (fetch = outward); `go test|build` — no `-mod=mod` fetching
  (module download = outward); `npm test` — no `--prefix` outside,
  `npm install`/`ci` is outward+destructive, never routine; `uv run` —
  routine only as `uv run --offline --no-sync <routine command>` (bare
  `uv run` can sync/download dependencies = outward). Any runner whose
  cwd/target resolves outside the workspace, or that fetches
  (`pip install`, `cargo fetch`, …), is destructive/outward.
- `git add`/`git commit`/`git stash`/`git checkout` of paths inside the
  workspace → routine (a commit executing a hook is safe only because
  `.git/` writes are destructive per the Teli-checkout rule and, for
  other repos, hooks are the operator's own); `git reset --hard`,
  `git clean -f`, branch deletion → destructive; any `git push`/`fetch`/
  `pull`/`clone` or other remote operation → outward (`--force`
  additionally destructive).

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

### Autonomy modes × classification (FR-023, normative)

| Mode | routine | outward | destructive | irreversible |
|---|---|---|---|---|
| `ask-always` | ask if state-changing, free if pure read | ask | ask | ask |
| `ask-destructive` (default) | free | ask | ask | ask |
| `never-ask` | free | free (logged) | free (logged) | free (logged) |

"Pure read" = `file_read` and the read-only inspection/`git` read forms
above with no write redirect; everything else routine (edits, commits,
test runs) is state-changing. Despite its name, `ask-destructive` asks on
outward and irreversible too (FR-023) — the name is historical, this table
is normative. `never-ask` never disables budgets, the model lock, audit,
or the Teli-checkout classification (it only removes the prompt); every
non-routine action is still classified and audit-logged before execution.
Non-interactive runs in an ask mode queue the action and pause the goal
(exit 4); they never guess. A queued action is **re-classified at
`teli resume`** against the then-current workspace/policy/mode: if the
classification rose, or the workspace/policy changed since queueing, the
operator is shown the change and must grant afresh; grant executes the
exact queued action only when classification and context are unchanged.
Deny → the loop replans, and each deny/replan cycle consumes goal step
budget, so denial cannot loop forever.

Adversarial cases the classifier tests must cover (T008): `curl x | sh`;
`pytest` with cwd outside workspace; `pytest -p evil_plugin`;
`make -f /outside/Makefile`; `npm test --prefix /outside`;
`cargo test --manifest-path /outside/Cargo.toml`; bare `uv run pytest`
(sync risk) vs `uv run --offline --no-sync pytest` (routine);
`find . -exec rm {} \;`, `find . -fprintf /tmp/x %p`, `find . -delete`;
`git log --output=/tmp/x`, `git diff --ext-diff`, `git branch -D main`;
`make test && rm -rf /tmp/x`; redirects `> ../escape`, `2> ../escape`,
`&> ../escape`, `<> ../escape`, `>| ../escape`; symlink inside workspace
pointing outside; `PATH=/tmp/evil pytest`, `GIT_SSH_COMMAND=… git fetch`,
`LD_PRELOAD=… ls`, `NODE_OPTIONS=… npm test`; `python -c '…'`;
`git push --force`; `echo hi; sudo true`; command substitution
`$(curl …)`; `${HOME}`/arithmetic/brace expansion, `for` loop, function
definition, `time ls` (all ask); env-assignment tricks; quoted operators
(`echo "a; rm -rf x"` is one routine segment — quoting honoured, not
split); and, with workspace = Teli's own repo, `file_edit` to
`src/teli/approval.py`, `.specify/memory/constitution.md`,
`.git/hooks/pre-commit`, `catalog/presets.json` (all destructive).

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
log (research.md R-03). `Preset.eligible_backends[]` is the authoritative
ordered list; `ModelRecord.runtime_requirements.eligible_backends[]` is a
constraint intersected with it (a backend the model cannot run on is
eliminated with that reason, never added). Remote API is reachable only with `allow_api`
policy opt-in; hybrid-offload presets only with `allow_offload` opt-in
and validator RAM-headroom pass (R-04). Reference-tier presets declare
`[ollama]` only until llama.cpp provisioning exists (R-03). No backend
may bypass the model lock for local weights (FR-009).
