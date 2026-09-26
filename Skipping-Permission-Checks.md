# Skipping Permission Checks

`--dangerously-skip-permissions` starts Claude with every permission check
bypassed: it edits files and runs commands without asking. Claude Code
recommends this only for sandboxes with no internet access — which is exactly
what a throwaway dev server can be.

```sh
cx open web1:api --dangerously-skip-permissions
cx open web1:api@yolo --dangerously-skip-permissions   # scope it to one session
cx ask  web1:api --dangerously-skip-permissions "fix the failing test"
```

cx warns before handing over the terminal, and louder when the session is
detached: nobody is watching that pane, so nothing will stop it either.

## Permission modes: the quieter options

`--dangerously-skip-permissions` is the loud spelling of
`--permission-mode bypassPermissions`. Most of the time you want something
between that and the default:

| mode | what it does |
|---|---|
| *(default)* | asks before edits and commands |
| `acceptEdits` | applies edits, still asks before running commands |
| `plan` | plans only, changes nothing |
| `auto`, `manual`, `dontAsk` | passed to Claude Code as they are |
| `bypassPermissions` | asks for nothing at all |

```sh
cx open -d web1:api@build --permission-mode acceptEdits
```

For an unattended session, a mode is not optional: in the default mode the
session stops before its first file write, and detached, nobody sees it ask.
`acceptEdits` removes that blocker and keeps a brake on commands — start
there. See [Autonomous Builds](Autonomous-Builds#3-start-the-sessions).

`cx new`, `cx wt add` and `cx ask` take the same options.

## It applies when the session is created

A live session's permission mode cannot be changed. The mode is passed to the
`claude` process the pane launches; reattaching cannot touch it. So:

- To turn it off, `cx stop` the session and `cx open` it again.
- Passing a mode to a session that is already running **says so** — "cannot
  be applied to a live session" — rather than pretending it took effect.
  Reattaching to a session that bypasses every check repeats that warning.

The same goes for `--model`, `--effort` and anything after `--`.

## cx remembers which sessions were started that way

From inside an attached session there is no way to tell which mode it is in.
So the server records each session's mode when it is created, and
`cx status` shows it:

```console
$ cx status
HOST   PROJECT       SESSION   MODE         STATE      UPTIME
web1   api           —                      attached   12m
web1   api           yolo      no-perms     detached   3m
web1   api/authfix   impl      acceptEdits  detached   40m
```

Blank means Claude's default; `bypassPermissions` shows as `no-perms`. A new
session under a name that previously bypassed checks has the old record
cleared, so `cx status` never claims a guarded session is unguarded — or the
reverse, which would be worse.

## Keep it away from work you care about

Scoping it to a `@label` keeps the unguarded session to its own conversation;
scoping it to a [worktree](Parallel-Work) keeps it to its own files and
branch, which is better. The worst case then costs a directory you can delete
with `cx wt rm --force`.

Related: [Creating and Opening](Creating-and-Opening#cx-open) ·
[Pitfalls](Pitfalls)
