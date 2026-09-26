# Creating and Opening

Making a project or a worktree and starting a session in it is one step, not
two.

![cx new and cx wt add, each opening a session in what it made](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/create-open.gif)

## cx new

```sh
cx new web1:api --repo git@github.com:acme/api.git   # clone a repository
cx new web1:docs                                     # an empty git repository
cx new docs                                          # on CX_DEFAULT_HOST
```

The project is created **on the server** and recorded in that server's
registry. Nothing is downloaded to your machine.

An empty repository has no commit yet, and a worktree branches from a commit —
so `cx new` without `--repo` followed directly by `cx wt add` fails, and cx
says so plainly rather than passing git's `invalid reference` through. Commit
something first.

### ...and open a session in it

```sh
cx new web1:api --repo <url> --open        # create, then attach
cx new web1:api --repo <url> -d            # create, then start a session detached
cx new web1:api --label build -d           # ...as web1:api@build
cx new web1:api --permission-mode acceptEdits -d
```

| option | |
|---|---|
| `--open` | attach a Claude session once it exists, exactly as `cx open` does |
| `-d`, `--detach` | start that session without attaching |
| `--label L` | open it as `<target>@L` |
| `--dangerously-skip-permissions`, `--permission-mode M`, `--model M`, `--effort E`, `--no-hooks` | for the session, as `cx open` takes them |
| `--no-open` | do not open one, and do not ask |

**Every option that describes the session implies `--open`.** Asking for a
detached session with no permission checks and then not getting one would be
a strange way to read the request. `--open` with `--no-open`, or a session
option with `--no-open`, is refused before anything is created (exit 3).

Opening is `cx open` itself, called with the words you typed — not a second
copy of it. Everything `cx open` does (version checks, the sign-in warning,
recording the permission mode, tagging your tmux tab) happens identically.

### Asked at a terminal

With no target at a terminal, `cx new` asks for each part in turn:

1. **which server** — a menu, and only when more than one is configured
2. **the project's name** on it
3. **a repository to clone** — empty for a new git repository (skipped when
   `--repo` was given)
4. **whether to open a session in it now** — per `CX_OPEN_AFTER_CREATE`,
   below

A name the server would reject is caught and asked again before any round
trip. Without a terminal, a missing target is a usage error, exit 3.

## cx wt add

```sh
cx wt add web1:api/authfix                 # new branch 'authfix' off HEAD
cx wt add web1:api/authfix --open          # ...and attach a session in it
cx wt add web1:api/ratelimit -d            # ...or start one detached
cx wt add web1:api/fix --branch hotfix/login --from v2.3
```

It takes the same session options as `cx new` (`--open`, `-d`, `--label`,
`--no-open`, and the Claude options), with the same rule that any of them
implies `--open`. Plus:

| option | |
|---|---|
| `--branch B` | branch name, if it should differ from the worktree name. An existing branch is checked out rather than recreated |
| `--from REF` | what to branch from (default `HEAD`) |

At a terminal, `cx wt add` with no target picks the project from a menu, then
asks the worktree's name and its branch (defaulting to the name). With a
project but no `/name` — `cx wt add web1:api` — it asks for just the name.

Worktree names, like session labels, cannot contain a dot: tmux rewrites `.`
to `_` in session names, and cx keeps its own namespaces free of that
ambiguity.

## CX_OPEN_AFTER_CREATE

When neither `--open` nor `--no-open` (nor any session option) is given, this
setting decides:

| value | |
|---|---|
| `ask` (default) | ask at a terminal, `Open a session in it now? [Y/n]`; never otherwise |
| `always` | open one whenever there is a terminal to attach |
| `never` | do not |

A script, `--json` and `-y` are never asked, and **never get a session they
did not ask for**. Anything else in the variable is a configuration error,
exit 78.

```sh
# ~/.config/cx/config
CX_OPEN_AFTER_CREATE=always
```

With `--json`, only a detached session can be reported (an attached one hands
the terminal to Claude and has no JSON to give), so `--json --open` needs
`-d`. The result is one object: what was created, with the session under
`.session`.

## cx open

```sh
cx open web1:api                      # the project's default session
cx open web1:api@review               # a second, independent conversation
cx open web1:api/authfix              # a worktree's default session
cx open -d web1:api/authfix@tests     # start it, do not attach
cx open                               # choose from a menu
```

It creates a tmux session on the server and starts Claude Code in it,
resuming that session's own conversation. If the session is already running,
it reattaches rather than starting a second Claude on top of the first.

**`-d` returns as soon as Claude is launched, which is not the same as
ready.** The first run in any directory stops at Claude's "do you trust this
folder?" prompt, and `cx peek` shows the session as `starting` until someone
answers it. Answer it once with `cx open <target>`, then detach with
`Ctrl-b d`; see [Session States](Session-States).

Options that shape the session:

| option | |
|---|---|
| `--permission-mode M` | `acceptEdits`, `plan`, `auto`, `manual`, `dontAsk`, `bypassPermissions` |
| `--dangerously-skip-permissions` | the loud spelling of `bypassPermissions` — see [Skipping Permission Checks](Skipping-Permission-Checks) |
| `--model M` | `opus`, `sonnet`, `haiku`, or a full model id |
| `--effort E` | `low`, `medium`, `high`, `xhigh`, `max` |
| `--no-hooks` | without the hooks that let the session report its own state |
| `-- <args...>` | everything after `--` goes to Claude Code verbatim |

All of these apply when the session is **created**, not when you reattach. A
live session cannot be reconfigured, so to change one, `cx stop` it and open
it again.

Its relatives:

- `cx resume <target>` — attach, but start Claude's own conversation picker to
  choose an older conversation in that directory. The choice is not
  remembered; to keep a second thread you can return to by name, use a label.
- `cx shell <target>` — the same persistent tmux session, with a plain shell
  and no Claude.
- `cx code <target>` — open the project or worktree in VS Code over
  Remote-SSH.
- `cx ask <target> "..."` — a one-shot question, printed to stdout, no session
  and no terminal needed. Works in pipes, cron and git hooks.

Related: [Parallel Work](Parallel-Work) ·
[How Sessions Survive](How-Sessions-Survive) ·
[Interactive Picking](Interactive-Picking)
