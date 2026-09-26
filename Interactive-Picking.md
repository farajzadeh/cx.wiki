# Interactive Picking

At a terminal, a missing target is a question rather than an error. Leave it
out and cx offers a menu of what fits the command.

![cx open with no target, choosing from a menu](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/picker.gif)

```sh
cx open          # choose a project, worktree or session — or start a new one
cx stop          # choose a running session
cx wt rm         # choose a worktree
```

## What each command offers

| command | offers |
|---|---|
| `cx open`, `cx resume`, `cx shell` | projects, worktrees and live sessions, plus **`+ new session…`** |
| `cx code` | projects and worktrees (a session has no directory of its own) |
| `cx stop` | live sessions; with `--all`, projects and worktrees |
| `cx nudge` | live sessions, then asks for the text to send |
| `cx forget` | sessions last seen finished, then every project and worktree |
| `cx rm` | projects |
| `cx wt rm` | worktrees; with `--merged`, projects |
| `cx wt add` | a project, then asks for the worktree name and branch |
| `cx new` | a server (when there is more than one), then asks for the name and repository |

`+ new session…` asks which project or worktree it is for, then a name for the
session (letters, digits, `_` and `-`), and opens it as `<target>@<name>`. A
bad name is refused before anything reaches a server.

Rows carry the facts you would want to choose by: a project's branch, and a
session's last known state (`idle`, `working`, ...) from the state cache when
there is one.

To choose a target for a command that has no picker of its own, use
[`cx find --print`](Filtering-and-Search#cx-find):

```sh
cx ask "$(cx find --print api)" "what changed today?"
```

## When there is only one candidate

It is chosen without asking — there is no question to ask. Two exceptions,
because their next step acts without confirming: **`cx stop` always shows the
menu**, so the menu is the confirmation ("there was only one, so I stopped
it" is not an acceptable surprise), and so does the action menu of `cx find`.
`cx rm` and `cx forget` still ask their usual confirmation after the menu.

## fzf, or the built-in menu

With [fzf](https://github.com/junegunn/fzf) installed, the menu is fzf, with a
preview of the highlighted target beside it. Without it, cx draws a numbered
menu of its own, because a picker that exists only on laptops with fzf would
make "no target given" behave differently from one machine to the next.

In the built-in menu:

| you type | it does |
|---|---|
| a number | chooses that row |
| words | narrows the list to rows containing every word, case-insensitively; if exactly one is left, it is chosen |
| an empty line | clears the filter |
| `q` | cancels |

It shows twenty rows at a time and says how many more there are; type to
narrow.

`CX_PICKER` chooses:

| value | |
|---|---|
| `auto` (default) | fzf when installed, the built-in menu otherwise |
| `fzf` / `builtin` | always that one |
| `none` | never ask — a missing target is exit 3, as in a script |

## The preview never waits on a server

fzf runs the preview for every row the cursor lands on, so a preview that
waited on the network would freeze the cursor. It reads only cache files — the
last listing and the session-state cache — at whatever age they are, and says
how old they are:

```
web1:api/authfix
  sessions   web1:api/authfix         idle
  (states seen 3m ago — cx peek refreshes)

  branch     authfix  (uncommitted changes)
  tmux       1 live
  history    3 conversation(s)
  active     1m ago
  path       /home/deploy/projects/.worktrees/api/authfix
```

A cold cache gives a short preview, never a slow one. `cx ls` fills the
listing; `cx peek` and `cx bar` fill the states.

Building the menu itself goes through the same cache as `cx ls`, so a warm
picker costs what a warm `cx ls` does. The one exception is live sessions: a
`@label` exists only in tmux, so offering sessions asks each server for its
tmux sessions (one quick call per server, skipping any the cache remembers as
down).

## When it never asks

A picker is a prompt, and follows the rule every prompt in cx follows: only
when a human is there to answer. It never appears when:

- stdin or stderr is not a terminal — a script, a pipe, cron, CI
- `--json` is given (or `CX_JSON=1`)
- `-y` / `--yes` is given (or `CX_ASSUME_YES=1`)
- `CX_PICKER=none`

In each of those, a missing target is exactly the error it always was: the
usage hint, and **exit 3**. Scripts written before the picker existed see no
change.

## Cancelling

Esc or Ctrl-C in fzf, `q` or Ctrl-D in the built-in menu, or an empty answer
to a question: cx prints `cancelled` and exits **130**, the status a shell
reports for Ctrl-C. A cancel is not a usage error, and a script wrapping cx
can tell the two apart.

Related: [Filtering and Search](Filtering-and-Search) ·
[Creating and Opening](Creating-and-Opening)
