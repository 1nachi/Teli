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
  "kind": "shell | file_edit | file_read | network | system | policy_revise",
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
- `policy_revise`: `{key, value, justification}` — AI-proposed policy
  revision (Principle I); classification below, never routine.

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
`2>/dev/null` and `>/dev/null` are routine. Pure fd-duplication redirects
with no path target (`2>&1`, `1>&2`) are routine — they move no data
anywhere new.
Leading environment assignments (`FOO=bar cmd`) are stripped for
classification but recorded. Assignments to execution-altering variables
make the segment destructive; the list is **closed** by name and prefix:
`PATH`, `HOME`, `SHELL`, `ENV`, `BASH_ENV`, `ZDOTDIR`, `IFS`, `CDPATH`,
`MAKEFLAGS`, `CC`, `CXX`, `LD`, `AR`, `DOCKER_HOST`, `SSH_AUTH_SOCK`,
`OPENSSL_CONF`, `PERL5LIB`, `RUBYLIB`, `GEM_HOME`, and any name starting
`LD_`, `DYLD_`, `GIT_`, `PYTHON`, `NODE_`, `UV_`,
`PIP_`, `NPM_CONFIG_`, `npm_config_`, `CARGO_`, `RUSTFLAGS`, `GOFLAGS`,
`JAVA_TOOL_`, `_JAVA_OPTIONS`, `RUBYOPT`, `PERL5OPT`, `LUA_PATH`,
`LUA_CPATH` (prefix match is case-sensitive as written; `npm_config_*` is
the lowercase form npm itself reads). Any other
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

**Executable resolution.** A bare command name is routine only if it
resolves (via the operator's `PATH`, not a workspace-modified one) to a
system path — `/usr/bin`, `/bin`, or `/usr/local/bin`. A `PATH` shim or
same-named executable inside the workspace asks (destructive), however
routine the name looks. An absolute path to a routine tool
(`/usr/bin/git status`) is fine provided the basename matches the
allowlist entry and the path is a system path as above; an absolute path
elsewhere asks. Workspace scripts are routine only invoked by explicit
relative path (`./script.sh`) under the workspace-script rule below.
**Bundled/attached short flags** are parsed, not string-matched: `ls -la`
is `-l -a`; `head -n5` and `head -n 5` are the same allowed option; a
bundled flag containing any unlisted letter asks.

**Teli's own checkout is never routine to write (SC-007).** Writes —
`file_edit`, shell redirects, `cp`/`mv`/`tee`/`sed -i`/etc. targets — that
resolve inside Teli's own repo checkout under `src/`, `specs/`, `.specify/`, `.agents/`, `.git/`, `catalog/`, `tests/`, `state/`, `pyproject.toml`, `uv.lock` and other lockfiles,
or anywhere inside the resolved state directory, are **destructive
regardless of the goal workspace** — including when the workspace *is*
Teli's repo. v1 has no self-modification mechanism through the goal loop:
changing Teli itself is operator work outside a goal, or a
later feature with recovery-point promotion. (Reads of Teli's checkout
follow the normal workspace rules.)

**Trusted-workspace threat model (explicit).** This gate is a guardrail
against *direct* destructive/outward actions proposed as typed actions;
it is **not containment**. Routine execution of workspace code — test
runners, goal-created scripts, project hooks — runs as the operator's OS
user and can do anything that user can, including network access and
writes outside the workspace. v1 has no OS sandbox; the operator must
only run goals in workspaces they trust. Sandboxing (bubblewrap,
no-network, workspace-only writes) is deferred future hardening. SC-007
is therefore asserted for direct actions, not claimed "by construction"
against workspace code.

**Routine allowlist** (only these, only with the listed options; any other
option asks):
- `file_read` inside the workspace; `file_edit` inside the workspace
  (subject to the Teli-checkout rule above).
- Read-only inspection inside the workspace, allowed options only:
  `ls` (`-l -a -h -R -t -S -1 --color=never`), `cat` (`-n`), `head`/`tail`
  (`-n N`/`-nN`, `-c N`; `tail -f` asks — unbounded), `wc`
  (`-l -w -c -m -L` only), `stat` (`-c`/`--format` with a literal format
  string only, no other options), `file` (`-b -i -L` only — `-L` follows
  symlinks, so its target must still resolve inside the workspace),
  `diff` (plain two-file form; allowed `-u -r -q -N --brief --unified`;
  never `-O`/`--open-files-in-pager` or any pager/exec option — plain
  `diff` has no output-file flag, so none is permitted by omission),
  `grep`/`rg` (allowed: `-r -R -n -i -l -L -c -v -w -x -F -E -A/-B/-C N`,
  `--include`/`--exclude` globs, `rg --hidden --no-ignore -g GLOB`;
  **never** `--follow`/`-L` symlink-following that escapes the workspace
  (`rg -L`/`grep -R` targets must resolve inside), never `--pre`/
  `--pre-glob` (executes a preprocessor), never `-f`/`--file` patterns
  from outside the workspace), `find` (predicates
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
- Everyday workspace file operations → routine when every endpoint
  resolves inside the workspace (and outside the Teli-checkout rule):
  `cd` to a directory inside the workspace, `mkdir`/`touch` inside,
  `cp`/`mv` with both endpoints inside (note: `mv` overwriting a tracked
  file inside the workspace stays routine — it is an ordinary edit the
  goal could make with `file_edit`; git history is the undo), `echo`/
  `printf` (output governed by the redirect rules). Any endpoint outside
  → destructive per the destructive list.
- `git add`/`git commit` of paths inside the workspace, `git stash
  list`/`git stash show`, and `git checkout <branch>` (branch switch, no
  pathspec) inside the workspace → routine (a commit executing a hook is
  the trusted-workspace residual: hooks are the operator's own; direct
  `.git/` writes remain destructive per the Teli-checkout rule).
  `git checkout -- <path>` (discards worktree changes), `git stash`
  push/pop/apply/drop/clear (moves or discards work), `git reset --hard`,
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
**`policy_revise` actions** (AI policy revision, Principle I) classify
**destructive**: they ask in `ask-always` and `ask-destructive`; in
`never-ask` they execute with audit + a recovery point created first.
One hard rule in **every** mode, `never-ask` included: the AI may not
change `autonomy_mode` to a less-asking mode without operator approval
(Principle I mission boundary — the operator's mission governs how much
the AI may stop asking). Tightening (more asking) follows the normal
destructive rule. Keys/values are validated against the enumerated
policy surface (data-model.md Policy); invalid revisions are refused,
audited, and never partially applied.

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
split);
`MAKEFLAGS=… make`, `CC=/tmp/evil make`, `DOCKER_HOST=… docker ps`,
`SSH_AUTH_SOCK=… git fetch`, `npm_config_prefix=/tmp/x npm test` (env
additions, all ask); a workspace `PATH` shim named `git`/`pytest` (asks)
vs `/usr/bin/git status` (routine); `git checkout -- src/x.py`,
`git stash`, `git stash pop` (destructive) vs `git stash list`/`show`
(routine); `rg --pre 'rm -rf' x`, `rg -L /outside`, `grep -R x /outside`,
`diff -O x a b` (all ask); and, with workspace = Teli's own repo, `file_edit` to
`src/teli/approval.py`, `.specify/memory/constitution.md`,
`.git/hooks/pre-commit`, `catalog/presets.json`, `specs/001-self-evolving-agent-system/spec.md`,
`.agents/skills/x/SKILL.md`, `tests/unit/test_approval.py`, `uv.lock`
(all destructive). Friction cases that must stay routine: `ls -la`,
`head -n5`, `cd sub && mkdir -p out && touch out/.keep`,
`cp a.txt b.txt`, `mv old.txt new.txt`, `echo done 2>&1`,
`printf '%s\n' ok 1>&2`, `wc -l file`, `git stash list`.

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
log (research.md R-03). A backend's provided features and supported
version range are catalog data (`catalog/backends.json`,
manifest-checksummed, data-model.md `BackendRecord`), not adapter
hard-coding. Ollama: if the binary is present and the daemon is down, the
adapter may start `ollama serve` (audited) and stops only a daemon it
started. `Preset.eligible_backends[]` is the authoritative
ordered list; `ModelRecord.runtime_requirements.eligible_backends[]` is a
constraint intersected with it (a backend the model cannot run on is
eliminated with that reason, never added). Remote API is reachable only with `allow_api`
policy opt-in; hybrid-offload presets only with `allow_offload` opt-in
and validator RAM-headroom pass (R-04). Reference-tier presets declare
`[ollama]` only until llama.cpp provisioning exists (R-03). No backend
may bypass the model lock for local weights (FR-009).
