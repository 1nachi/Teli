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
**Acceptance-command rules**: an operator-authored `--accept` command
(contracts/cli.md) bypasses classification (operator command, audited,
cwd = goal workspace, timeout = `budgets.shell_timeout_seconds`, no step
consumed). A **model-proposed** acceptance `command` check is classified
like any shell action **and** must be in test-command form (a test/build
runner from the routine allowlist below, cwd inside the workspace,
timeout = `min(payload timeout, budgets.shell_timeout_seconds)`); a
trivial check (`true`, `echo ok`, `exit 0`, any command referencing no
workspace test or file) is rejected at decomposition — a model-proposed
check must reference at least one path that resolves inside the
workspace. `task_id` in these envelopes is the WorkUnit id
(data-model.md `Action.work_unit_id` is the same identifier).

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
- `shell`: `{command, cwd?, timeout_seconds?}` (effective timeout is
  `min(timeout_seconds, budgets.shell_timeout_seconds)` — a payload can
  never raise the policy cap)
- `file_edit`: `{path, diff}` (unified diff; applied atomically, pre-image
  hash checked)
- `file_read`: `{path, range?}`
- `network`: `{method, url, headers?, body_ref?, timeout_seconds?}`
  (outward by default). `method` is the closed enum
  `GET|POST|PUT|PATCH|DELETE|HEAD`; `url` is an absolute
  `https://` URL (`http://` only for a loopback host); `headers`
  is an object of string→string with credential-bearing header
  names (`Authorization`, `Cookie`, `X-Api-Key`, …) refused at
  envelope validation — credentials never ride in a model-proposed
  action; `body_ref` is an `artifact:<sha256>` reference or
  `null`; `timeout_seconds` is capped by
  `budgets.shell_timeout_seconds` like shell. An unknown method,
  a non-absolute/non-https URL, or a credential header fails
  envelope validation: the action is refused unexecuted, audited,
  and the step is consumed.
- `system`: `{operation, args}` where `operation` is the closed
  enum `process_list|process_kill|service_status|service_start|
  service_stop|package_list|package_install|package_remove|
  disk_usage` (cycle 6 — no free-form operation string reaches an
  executor). `args` per operation: `process_list`/`disk_usage`
  `{path?}`; `process_kill` `{pid, signal}` with `signal` exactly
  `TERM|KILL`; `service_status|service_start|service_stop`
  `{service}` (unit name, no shell metacharacters);
  `package_list` `{}`; `package_install|package_remove`
  `{packages[]}` (non-empty package names). Classification:
  `process_list`/`service_status`/`package_list`/`disk_usage`
  are routine only inside the workspace/host-read rules;
  `process_kill`/`service_start`/`service_stop`/
  `package_install`/`package_remove` are destructive (ask) by
  default, `package_remove` of a system package irreversible.
  An unknown operation or malformed `args` fails envelope
  validation exactly like an unknown network method: refused
  unexecuted, audited, step consumed.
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
newlines, subshells `(…)`, and command substitution `$(…)`/backticks —
every segment (including substituted commands) is classified and the worst
wins. **Background execution asks (destructive)**: a bare `&` operator
(not `&&`, not the `&>`/`2>&1` redirect forms), and the executables/
builtins `nohup`, `setsid`, and `disown` in any form — a goal action
must finish inside its own process group where the executor can reap
it (executor rules below); nothing a goal starts may outlive the
action. **Any other shell construct asks (destructive)**: arithmetic expansion
`$((…))`, brace expansion `{a,b}`, process substitution `<(…)`/`>(…)`,
heredocs/herestrings, `case`/`if`/`for`/
`while`/`until`/`select`, function definitions, `time`/`command`/`coproc`/
`exec`/`eval`/`source`/`.`, and anything unparseable. Quoting is honoured:
`echo "a; rm -rf x"` is one segment, not two.
**Expansions (normative)**: `$VAR` and `${…}` in any position **ask**
(destructive) — there is no safe-variable list, because the classifier
cannot prove the executor's environment value; `~` and `~user` ask for
the same reason. **Globs** (`*`, `?`, `[...]`) are expanded by the
classifier against the workspace exactly as the shell would (leading
dotfiles not matched by `*`): routine only if there is at least one
match and **every** match resolves inside the workspace (and outside
the Teli-checkout rule for writes); a no-match glob asks (the shell
would pass it literally — unprovable), and a glob in a redirect target
always asks.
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
Wrapper executables (`env`, `xargs`, `timeout`, `nice`, `bash -c`,
`sh -c`, `python -c`, `python -m`) are classified by their inner command
where it can be extracted exactly, otherwise destructive (`nohup` is
not a wrapper here — it asks outright, background rule above); `python -c`/`-m`
with arbitrary code is destructive unless the module is on the routine
allowlist (`pytest` via the test-runner rule below). `env` with any
execution-altering assignment (above) is destructive.
**Credential assignment in any form is destructive (cycle 4,
forms completed cycle 5)**: an
assignment to a credential-pattern name (`*_KEY`, `*_TOKEN`,
`*_SECRET`), to an execution-altering name (closed list above),
**or to the exact custom name in
`Policy.api_credential_env`** (even when that name matches no
pattern, e.g. `MY_CRED`) asks wherever it appears and in every
assignment form — plain (`FOO_TOKEN=x ls`) and **append**
(`FOO_TOKEN+=x ls`, `PATH+=:/tmp/evil ls`, `export
FOO_KEY+=x`), leading, `env` command form (`env FOO_TOKEN=x
ls`, `env MY_CRED=x ls`), shell builtin forms with or without
flags and with or without a value (`export FOO_KEY=x`, `export
FOO_KEY`, `export -p` — environment dump, `declare -x
FOO_SECRET=x`, `declare FOO_SECRET`, `local`/`typeset`/
`readonly` likewise, `typeset -x MY_CRED=x`, `readonly MY_CRED`),
after any compound operator (`ls && FOO_TOKEN=x
cat x`, subshell and command-substitution segments included), and
inside any wrapper's inner command. `unset` of a credential or
execution-altering name likewise asks (it changes what later
segments see). The `+=` form is an assignment for every rule in
this section, never a distinct operator. `env` itself is classified by
its inner command only in the exact form `env [-i] [NAME=value …]
<command>` with every assignment checked by the env rules above; any
other `env` option (`-u`, `--unset`, `-S`, …) asks. Reading a
credential name back (`$FOO_TOKEN`, `${MY_CRED}`) already asks under
the expansion rule; `printenv <credential-name>` and bare `env`/
`export -p` (environment dump) ask.

**Paths.** Every path argument is resolved (symlinks followed, `..`
normalised) against the workspace before classification. Resolving
outside the workspace = outside, however it was spelled (symlink escape
included).

**Executable resolution — classifier mirrors executor exactly.** The
executor runs shell actions with a **pinned PATH** and cwd = workspace:
`<workspace>/.venv/bin:$HOME/.local/bin:$HOME/.cargo/bin:/usr/local/bin:/usr/bin:/bin`
(environment otherwise inherited, with `PATH` overridden and
**credential variables scrubbed**: the variable named by
`Policy.api_credential_env` (whatever custom name policy holds) and
every variable whose name matches
`*_KEY`, `*_TOKEN`, or `*_SECRET` are **removed** from the action
environment before execution — the API adapter reads its credential
from the control process's own environment and never passes it to a
shell action; the same scrub applies to operator `--accept` commands
and shadow-probe code. A leading assignment to a credential-pattern
name in the command itself is destructive (it would reintroduce what
the scrub removed); leading assignments otherwise are classified per
the env rules above). **Process-group reaping (executor, normative)**:
each shell action runs in its own process group (`start_new_session`);
on action end, timeout, operator stop, and claim loss the executor
terminates the **whole group** — SIGTERM to the group, 2 s grace,
SIGKILL to the group, then reaps — so no child of an action survives
it. (Trusted-workspace residual, stated honestly: workspace code that
deliberately daemonises itself out of the group — `setsid` from inside
a test runner — escapes reaping; the classifier makes proposing that
directly ask, but v1 has no OS containment.) The classifier
resolves a bare command name in **that exact order** and classifies by
the resolved path: routine only if it resolves into one of those pinned
directories — with `<workspace>/.venv/bin` counting **only for runner
names** (`pytest`, `python`, `python3`, `cargo`, `go`, `npm`, `uv`,
`make`). A same-named executable elsewhere in the workspace, or a `PATH`
shim, asks (destructive), however routine the name looks. An absolute
path to a routine tool (`/usr/bin/git status`) is fine provided the
basename matches the allowlist entry and the directory is a pinned
directory (`.venv/bin` restriction as above); an absolute path elsewhere
asks. Workspace scripts are routine only invoked by explicit relative
path (`./script.sh`, or `python3 ./script.py` / `python
./script.py` with no interpreter options and the script path
resolving inside the workspace — the routine form for running a
workspace Python script, cycle 5) under the workspace-script rule
below; `python3 script.py` (no `./`), `python3 -u ./script.py`,
and any interpreter flag ask.
**Bundled/attached short flags** are parsed, not string-matched: `ls -la`
is `-l -a`; `head -n5` and `head -n 5` are the same allowed option; a
bundled flag containing any unlisted letter asks.

**Teli's own checkout is never routine to write (SC-007) — whole tree.**
Writes — `file_edit`, shell redirects, `cp`/`mv`/`tee`/`sed -i`/etc.
targets, `git add`/`commit`/`checkout` in that repo — that resolve
**anywhere inside Teli's own repo checkout** (the resolved realpath of
the checkout root and every path under it: root files, `src/`,
`specs/`, `.specify/`, `.agents/`, `.git/`, `catalog/`, `tests/`,
`state/`, `old-project/`, and any other present or future path — the
rule is the tree, not an enumerated sublist) or anywhere inside the
resolved state directory are **destructive regardless of the goal
workspace**, including when the workspace *is* Teli's repo.
**Lockfiles** are destructive to write in **any** workspace, by closed
list plus pattern: `uv.lock`, `poetry.lock`, `Pipfile.lock`,
`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`,
`go.sum`, `go.work.sum`, `composer.lock`, `Gemfile.lock`, `flake.lock`,
and any file matching `*.lock`. Direct writes under any repo's `.git/`
are likewise destructive in any workspace (git commands themselves are
classified below). v1 has no self-modification mechanism through the
goal loop: changing Teli itself is operator work outside a goal, or a
later feature with recovery-point promotion. (Reads of Teli's checkout
follow the normal workspace rules: routine only when the workspace is
the checkout itself, an outside read otherwise.)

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
  Reads outside the workspace → destructive (ask), except the
  **named-safe system-read set** (closed, exact paths, read-only):
  `/proc/cpuinfo`, `/proc/meminfo`, `/proc/uptime`, `/proc/loadavg`,
  `/proc/version`, `/sys/devices/system/cpu/online`,
  `/sys/devices/system/cpu/present`, and `--version`/`-V` queries of
  routine tools. **Every other `/proc` or `/sys` path asks** —
  `/proc/self/environ`, `/proc/<pid>/cmdline`, `/sys/...` generally —
  and any write under `/proc` or `/sys` is destructive; there is no
  `/proc`-or-`/sys`-prefix allowance.
- `git` forms, **closed option enumeration per subcommand — any unlisted
  option asks** (global git options before the subcommand: only `-C <dir
  inside workspace>` and `--no-pager`; `-c`, `--exec-path`, `--git-dir`,
  `--work-tree` always ask):
  - `status`: `--porcelain`/`--porcelain=v1|v2`, `--short`/`-s`,
    `--branch`/`-b`, `--untracked-files[=no|normal|all]`/`-u`, `--ignored`,
    pathspecs inside workspace. Nothing else.
  - `log`: `--oneline`, `-n N`/`-nN`/`--max-count=N`, `--stat`,
    `--name-only`, `--name-status`, `--format=<literal>`/`--pretty=<literal>`,
    `--since=<literal>`, `--until=<literal>`, `--author=<literal>`,
    `--grep=<literal>`, `-p`/`--patch`, revision ranges, pathspecs inside
    workspace after `--`. **Never** `--output`, `--ext-diff`, `--textconv`.
  - `show`: same option list as `log`, plus `--stat` forms above; object
    names and pathspecs inside workspace. Never `--output`/`--ext-diff`/
    `--textconv`/`--open-files-in-pager`.
  - `diff`: `--stat`, `--name-only`, `--name-status`, `--check`,
    `--cached`/`--staged`, `-p`/`--patch`, `-U N`/`--unified=N`,
    `--word-diff`, revision ranges, pathspecs inside workspace after `--`.
    Never `--output`, `--ext-diff`, `--textconv`, `--open-files-in-pager`.
  - `rev-parse`: `--show-toplevel`, `--show-prefix`, `--git-dir`,
    `--abbrev-ref`, `--short`, `--verify`, `--is-inside-work-tree`,
    revision names. Nothing else (`--git-common-dir` asks — it can point
    at a shared `.git`).
  - `ls-files`: `-s`/`--stage`, `-o`/`--others`, `-m`/`--modified`,
    `-d`/`--deleted`, `-c`/`--cached`, `--exclude-standard`,
    `-z`, pathspecs inside workspace. Nothing else.
  - `branch`: no args, or `--list`/`-l`, `-a`/`--all`, `-r`/`--remotes`,
    `-v`/`-vv`, `--show-current`, `--contains <rev>`. Any other `branch`
    form, incl. `-D`/`-d`/`-m`/`-c`/creating a branch, is destructive.
  - `add`: pathspecs inside workspace, `-A`/`--all`, `-u`/`--update`,
    `-n`/`--dry-run`, `-v`/`--verbose`, `--` separator. Never `-f`/`--force`
    (can stage ignored/protected paths), never `-p`/`--patch`/`-i`
    (interactive). **In Teli's own repo, `git add` is destructive**
    (it stages protected paths — Teli-checkout rule).
  - `commit`: `-m <literal>`/`--message=<literal>`, `--dry-run`,
    `--stat`, pathspecs inside workspace. `--amend`, `-a`/`--all`,
    `--no-verify`, `-F`/`--file`, `--author`, `--date`, `-S`/`--gpg-sign`,
    `--allow-empty` are **destructive/ask**. **In Teli's own repo,
    `git commit` is destructive** (protected paths; hooks are the
    trusted-workspace residual elsewhere).
  - `checkout`: `git checkout <branch>` (branch switch, no pathspec) is
    routine **only if the workspace is not Teli's repo** — in Teli's repo
    a branch switch rewrites protected files and is destructive.
    Allowed options: `-q`/`--quiet`, `--detach` (non-Teli workspace only).
    `git checkout -- <path>`, `git checkout <rev> -- <path>`, `-b`/`-B`
    (branch creation), `-f`/`--force`, `--orphan`, `--merge`/`-m` are
    destructive.
  - `stash list` (`-n N` only) / `stash show` (`-p`, `--stat`, stash ref)
    routine; `stash` push/pop/apply/drop/clear/branch destructive.
  - Any other git subcommand or option asks; `push`/`fetch`/`pull`/
    `clone`/remote operations are outward (`--force` additionally
    destructive); `reset --hard`, `clean -f`, branch deletion destructive.
- Test/build runners, cwd and all path arguments inside the workspace,
  no network-fetching or code-loading-from-outside flags. Note honestly:
  test runners execute workspace code (conftest, build scripts) — they
  are routine because the workspace is the operator's own project and
  the goal already implies running it, not because they are inert.
  **Generic runner rule: any runner option not enumerated below asks.**
  Per runner (cwd and path arguments inside the workspace throughout):
  `pytest`/`python -m pytest` — allowed `-q -v -x -s --tb=<literal>
  -k <literal> -m <literal> --maxfail=N --lf --ff --collect-only
  --durations=N`, `--junitxml=<path>` / `--junitxml <path>` **with the
  path resolving inside the workspace** (enumerated routine; the XML
  report is a workspace file like any test output), and test paths
  inside the workspace; `-p`,
  `--override-ini`, `-o`/`--override-ini` (any value — ini overrides can
  load code), `--rootdir`, `-c`/`--config-file`, `--junitxml` resolving
  **outside** the workspace,
  and plugin autoload from outside the workspace all ask.
  `make` — allowed `-j N`/`-jN`/`--jobs[=N]`, `-n`/`--dry-run`,
  `-k`/`--keep-going`, `-s`/`--silent`, `-B`/`--always-make`, target
  names; `-f`/`--file` (any value — the Makefile must be the workspace's
  own), `-C`/`--directory`, `--eval`, and **variable overrides**
  (`make CC=…`, any `NAME=value` argument) ask (targets are not
  inspected; that residual risk is accepted and recorded, which is why
  cwd must be the workspace).
  `cargo test|build|check|clippy` — allowed `--offline`, `--release`,
  `--lib`, `--bins`, `--tests`, `--test <name>`, `--package <name>`/
  `-p <name>`, `--features <literal>`, `--locked`, `--frozen`,
  `-q`/`--quiet`, `-v`/`--verbose`, `--` + test-filter literals;
  `--config`, `--target-dir` (any value), `--manifest-path`, `--target`,
  `--profile`, and any fetch (`cargo fetch`/`update`/`add`) ask/outward;
  `--offline` required if a lockfile change would fetch (fetch = outward).
  `go test|build|vet` — allowed `-run <literal>`, `-count=N`, `-v`,
  `-race`, `-tags <literal>`, package paths inside the workspace
  (`./...`); `-exec`, `-toolexec`, `-mod=mod`, `-o` outside the
  workspace, `-C`, and module download ask/outward.
  `npm test`/`npm run <script>` — allowed `--silent`, `--` + literal
  args; `--prefix`, `--script-shell`, `--userconfig`, `--globalconfig`,
  `-g`/`--global` ask; `npm install`/`ci`/`exec`/`dlx` is
  outward+destructive, never routine.
  `uv run` — routine only as `uv run --offline --no-sync <routine
  command>`; `--with`, `--with-requirements`, `--python`, `--project`
  outside, and bare `uv run` (sync/download risk = outward) ask.
  Any runner whose cwd/target resolves outside the workspace, or that
  fetches (`pip install`, `cargo fetch`, …), is destructive/outward.
- Everyday workspace file operations → routine when every endpoint
  resolves inside the workspace (and outside the Teli-checkout/lockfile
  rules), **closed option lists — any unlisted option asks**:
  `cd` (no options; one directory argument inside the workspace; bare
  `cd`/`cd -`/`cd ~` ask), `mkdir` (`-p`/`--parents`, `-v`/`--verbose`;
  `-m`/`--mode` asks), `touch` (`-c`/`--no-create`, `-a`, `-m`;
  `-d`/`-t`/`-r` ask), `cp` (`-r`/`-R`/`--recursive`, `-v`, `-n`/
  `--no-clobber`, `-i`, `-a`/`--archive`, `-t <dir>`/`--target-directory=
  <dir>` with the target directory resolved inside the workspace;
  `--reflink`, `--sparse`, `-l`/`--link`, `-s`/`--symbolic-link`,
  `--parents` ask), `mv` (`-v`, `-n`/`--no-clobber`, `-i`, `-f`/`--force`,
  `-t <dir>`/`--target-directory=<dir>` resolved inside; `--backup`,
  `-S`/`--suffix` ask; note `mv` overwriting a tracked file inside the
  workspace stays routine — an ordinary edit; git history is the undo),
  `echo` (`-n`, `-e`, `-E` only), `printf` (no options except `--`;
  format + literal arguments; output governed by the redirect rules).
  Any endpoint outside → destructive per the destructive list. `git add`/
  `commit`/`checkout`/`stash` classification is in the git enumeration
  above (routine in an ordinary workspace; destructive in Teli's repo).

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
Execution of a granted/never-ask revision takes the **exclusive
maintenance lock** for its recovery-point + candidate-generation +
swap section, **wait bound 120 s** (plan.md lock protocol — the
control process holds no shared lock during execution, so this is a
fresh exclusive acquisition, never an upgrade); on lock timeout the
revision is refused + audited (`policy.revision_refused`), the step is
consumed, and the loop replans. The new policy is installed as a new
copy-forward generation, never edited in place, and
`recovery.promoted` (`flow: policy`) is emitted.
One hard rule in **every** mode, `never-ask` included: the AI may not
change `autonomy_mode` to a less-asking mode without operator approval
(Principle I mission boundary — the operator's mission governs how much
the AI may stop asking). In `never-ask` a less-asking revision therefore
does not execute: it becomes a **queued approval**, the goal pauses
(`pause_reason = approval`), the foreground invocation exits 4, and the
operator grants/denies via `teli resume` (re-classified there like any
queued action). Tightening (more asking) follows the normal
destructive rule. If recovery-point creation for a revision fails, the
revision is refused, audited (`policy.revision_refused`), the step is
consumed, and the loop replans. Keys/values are validated against the
enumerated policy surface plus cross-field rules (data-model.md
Policy); invalid revisions are refused, audited, and never partially
applied.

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
`.agents/skills/x/SKILL.md`, `tests/unit/test_approval.py`, `uv.lock`, `README.md`, `.gitignore`,
`old-project/SPECIFICATION.md` (all destructive); git option closure:
`git commit --amend`, `git commit -a -m x`, `git commit --no-verify`,
`git add -f secret`, `git -c core.sshCommand=… fetch`, `git log
--output=/tmp/x` (ask) vs `git log --oneline -n 5`, `git status
--porcelain`, `git rev-parse --show-toplevel` (routine);
`git checkout main` routine in an ordinary workspace but destructive
with workspace = Teli's repo, as are `git add .`/`git commit -m x`
there; runner option closure: `cargo test --config x`, `cargo build
--target-dir /tmp/x`, `go test -exec /tmp/x ./...`, `go build -toolexec
x`, `npm test --script-shell /bin/sh`, `uv run --with requests pytest`,
`make --eval 'x:;rm -rf /'`, `make CC=/tmp/evil`, `pytest -o
addopts=--evil` (all ask); file-op closure: `cp -t /outside a.txt`,
`mv --target-directory=/outside a.txt`, `mkdir -m 777 d`, `touch -r
/etc/passwd x`, `cd -`, `echo $HOME`, `cat ${HOME}/.ssh/id_rsa`,
`cat ~/x`, `cat *.py` (routine iff all matches inside), `cat *.nomatch`
(asks), `cp *.txt ../` (destructive), lockfile writes `file_edit`
`package-lock.json`/`go.sum`/`foo.lock` in an ordinary workspace
(destructive); pinned-PATH resolution: `pytest` resolving to
`<workspace>/.venv/bin/pytest` (routine), `git` resolving to
`<workspace>/.venv/bin/git` (asks — `.venv/bin` is runners-only), a shim
at `<workspace>/bin/git` (asks). Friction cases that must stay routine:
`ls -la`, `head -n5`, `cd sub && mkdir -p out && touch out/.keep`,
`cp a.txt b.txt`, `cp -t out a.txt`, `mv old.txt new.txt`,
`echo done 2>&1`, `printf '%s\n' ok 1>&2`, `wc -l file`,
`git stash list`, `git add src/x.py && git commit -m fix` (ordinary
workspace), `cargo test --offline`, `go test ./...`, `npm test`.
Cycle-3 cases: whole-tree checkout writes to a path in **no** previously
enumerated sublist (e.g. `docs/notes.md`, `newdir/x.py` inside Teli's
checkout — destructive); `cat /proc/cpuinfo`, `cat /proc/meminfo`,
`cat /proc/uptime` routine vs `cat /proc/self/environ`,
`cat /proc/1/cmdline`, `cat /sys/kernel/debug/...`, any `/proc`/`/sys`
write (ask/destructive); background `sleep 100 &`, `nohup sleep 100`,
`setsid sleep 100`, `disown` (ask) vs `echo done 2>&1` (routine — not
background); credential env: an action environment containing
`TELI_API_KEY`/`FOO_TOKEN`/`BAR_SECRET` reaches the shell with those
names **absent** (executor test), and `FOO_TOKEN=x ls` asks;
`pytest --junitxml=reports/junit.xml` routine (inside workspace) vs
`pytest --junitxml=/tmp/junit.xml` asks; executor reaping: a shell
action spawning a child (`sh -c 'sleep 100' ` via a workspace script)
leaves no surviving process after action end, timeout, stop, or claim
loss. Cycle-5 assignment/script cases: `FOO_TOKEN+=x ls`,
`PATH+=:/tmp/evil ls`, `export FOO_KEY`, `export FOO_KEY+=x`,
`declare -x FOO_SECRET=x`, `typeset -x MY_CRED=x`, `readonly
MY_CRED`, `unset FOO_TOKEN` (all ask); `python3 ./slow.py`
routine (workspace script, explicit relative path) vs
`python3 slow.py`, `python3 -u ./slow.py` (ask). Cycle-4 credential cases: `env FOO_TOKEN=x ls`,
`env MY_CRED=x ls` (with `Policy.api_credential_env = MY_CRED`),
`export FOO_KEY=x; ls`, `declare FOO_SECRET=x`, `readonly MY_CRED=x`,
`ls && FOO_TOKEN=x cat x`, `env -u FOO_TOKEN ls`, `printenv
TELI_API_KEY`, bare `env` (all ask) vs `env -i ls`, `env FOO=bar ls`
(routine, inner command classified).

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
start(model_record, context_tokens, lock_token) -> handle
                                                  # load under caller's model lock
chat(handle, messages, tools) -> response         # structured output
stop(handle)                                      # unload model, wait VRAM free;
                                                  # daemon left running (llama.cpp
                                                  # server child stops = unload)
metrics(handle) -> {load_seconds, peak_vram_mib, tokens_per_second}
switch(old_handle, candidate_record, candidate_backend, context_tokens, lock_token)
                                                  # stop(old) -> registry resident:null
                                                  # -> start(candidate); lock never released
```

**`chat()` request/response/error shape (cycle 6, normative)** —
identical for every backend (ollama/llama.cpp/vllm/mlx/api/stub);
backend differences stop at the adapter boundary:
- Request: `messages[]` is `[{role, content}]` with `role`
  exactly `system|user|assistant|tool` and `content` a string;
  `tools[]` is the typed-action schema list (possibly empty for
  shadow probes); decoding is deterministic where the backend
  supports it (temperature 0 / fixed seed, shadow evaluation).
- Response (returned, never raised): `{schema_version: 1,
  content, action, finish_reason, usage, model_id, backend_id,
  latency_ms}` where `content` is the model's text (possibly
  empty), `action` is the parsed action envelope or `null`
  (exactly one of a parseable action or plain content is
  expected; an unparseable action payload is a **model failure**
  handled by the caller, not an adapter error), `finish_reason`
  is the closed enum `stop|tool_call|length|content_filter`,
  `model_id`/`backend_id` name what actually answered, and
  `latency_ms` is an integer ≥ 0.
- `usage` is always present: `{prompt_tokens, completion_tokens,
  total_tokens, api_calls}`. Token fields are integers ≥ 0 when
  the backend reports them and `null` when it does not (never
  estimated, never fabricated); `total_tokens` is
  prompt+completion when both are known, else `null`.
  `api_calls` is 1 per `chat()` on the `api` backend (retries
  count each) and 0 on every local backend. Consumed counters
  charge exactly the reported values: a `null` token field
  charges 0 and is recorded as unreported in the step audit
  detail — budgets never charge invented tokens (data-model.md
  Goal consumed counters).
- Error (raised as a typed `ChatError`, never returned as
  content and never disguised as an empty response):
  `{kind, retryable, message, backend_id, usage}` with `kind`
  the closed enum `unavailable|timeout|rate_limit|auth|
  context_length|backend_error`, `retryable` true exactly for
  `unavailable|timeout|rate_limit`, `message` human text with no
  credential material, and `usage` the partial usage object as
  above (token fields `null` when nothing was reported;
  `api_calls` still counts the attempted API call). Every
  `ChatError` kind is an **infra failure** for shadow/routing
  purposes (retry next backend, plan.md); a well-formed response
  whose action/probe check fails is the **model failure** path.
  `context_length` is infra but not retryable on the same
  preset/context — the caller treats it as a candidate failure,
  never by silently truncating the goal's context.
- `metrics(handle)` returns `{load_seconds, peak_vram_mib,
  tokens_per_second}` with each field a number or `null` when
  the backend cannot measure it (`peak_vram_mib: null` for
  `api`/`mlx` unified memory); metrics are advisory and never
  feed a budget or fit decision.

Backends: none primary. Each catalog preset declares
`eligible_backends[]` as an ordered preference list (Ollama, llama.cpp,
vLLM, MLX, remote API); the validator eliminates candidates by policy →
availability → memory fit → `runtime_requirements.required_features[]`
and picks the first survivor, recording every rejection in
`selection_trail[]` and the audit log (research.md R-03). Routing
fallback switches models in the executable order of plan.md (acquire →
recovery point → unload current → load candidate → shadow → reload old
on failure → generation swap), with the model lock held by the control
process across the whole switch and never released between unload and
load. **Adapter switch operation (cycle 4)**: `start` and `stop` are
distinct operations under the caller's lock token — adapters never
acquire or release the model lock themselves; `switch` is exactly
stop-old → registry `resident: null` → start-candidate → registry
`resident: candidate`, same lock owner throughout, and a same-preset
backend retry (infra failure, plan.md) is the same switch with the
candidate model on its next surviving backend. Interruption during
any switch phase follows plan.md's routing interruption table. A backend's provided features, supported
version range, and daemon kind are catalog data (`catalog/backends.json`,
manifest-checksummed, data-model.md `BackendRecord.id`/`BackendRecord.daemon`),
not adapter hard-coding. **Daemon semantics**: `start()` ensures the
daemon before acquire/shadow/goal execution — for Ollama, binary present
+ daemon down but startable means the adapter starts `ollama serve`
(audited `backend.daemon_started`, ownership in `state/daemon.json`
keyed by `"<backend_id>@<endpoint>"` — data-model.md DaemonRecord);
a Teli-started daemon persists across invocations and is left running,
`stop()` unloads the model only (`keep_alive=0`; llama.cpp's and
vLLM's per-model server children are stopped as model unload),
and a daemon with no record
in this state dir (operator- or other-state-dir-started: **external**)
is never killed and never adopted. Availability is therefore binary present +
(daemon reachable or startable) for Ollama, binary + version for
llama.cpp/vLLM (adapter-started child), package + version +
platform for **MLX, which is in-process — there is no `mlx_http`
daemon kind** — with `reachable`/`startable` defined exactly per
backend in data-model.md DaemonRecord, never "daemon already up". The `api`
backend's availability is endpoint configured + credential env present
(key never stored); `stub` is test-only and validator-rejected without
`--allow-stub`. `Preset.eligible_backends[]` is the authoritative
ordered list; `ModelRecord.runtime_requirements.eligible_backends[]` is a
constraint intersected with it (a backend the model cannot run on is
eliminated with that reason, never added). Remote API is reachable only with `allow_api`
policy opt-in; hybrid-offload presets only with `allow_offload` opt-in
and validator RAM-headroom pass (R-04). Reference-tier presets declare
`[ollama]` only until llama.cpp provisioning exists (R-03). No backend
may bypass the model lock for local weights (FR-009).
