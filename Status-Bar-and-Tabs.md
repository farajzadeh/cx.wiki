# Status Bar and Tabs

[`cx peek`](Driving-Sessions#cx-peek) answers "which session needs me" when
you ask. These keep the answer in front of you: a line in your local tmux
status bar, a tab per session with its state as an icon, a key that jumps to
the one that needs you, a bar on the server's side once you are attached, and
a hook that tells you when you are not looking at all.

![cx tabs: a tab per session, its state in the title, and prefix j to the blocked one](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/tabs.gif)

## cx bar

```sh
cx bar --setup >> ~/.tmux.conf   # or copy the lines it prints
tmux source-file ~/.tmux.conf
```

```
                                       cx 2: api@review web2:blog    14:32
```

Blocked first, then idle, and **nothing at all** when nothing is waiting — the
bar collapses rather than holding space for a message about there being no
message. A session you have attached is left out, since you are already
looking at it. A server that did not answer is named `!web2` rather than
passed over: an empty bar has to mean "nothing needs you", not "cx could not
tell".

```sh
cx bar --max 5              # name more of them before "+N" (default 3; 0 counts only)
cx bar --states blocked     # only the ones that need an answer from you
cx bar --attached           # include sessions you have open
cx bar --label ''           # no "cx" prefix
cx bar --plain              # no tmux styling, for a shell prompt or another bar
```

tmux is the loop — and it is the only loop, because cx has none. `cx bar` runs
once and returns; `status-interval` decides how often that happens, the same
way a person or a driver decides how often to run `cx peek`. Each redraw is
one SSH round trip per server, well under a second even with a couple of
dozen sessions, so `--setup` uses 10 seconds. Raise it if you have many
servers or a slow link.

`--setup` writes absolute paths on purpose: tmux runs status commands with
the environment its server started with, which usually has no `~/.local/bin`.
If your SSH key needs an agent, add `SSH_AUTH_SOCK` to tmux's
`update-environment`, or run any cx command from a terminal first — the shared
connection it opens is reused for a while.

## cx tabs

```sh
cx tabs              # a tab per live session in a local "cx" session, then attach
cx tabs -n           # just show what it would open
cx tabs -s work      # use a session named "work"
cx tabs --no-attach  # build it, leave you where you are
```

```
  + web1:api                        idle
  ! web1:api@review                 blocked   open elsewhere — this tab takes it
  + web1:api/authfix                working
```

Each tab runs `cx open` for its session. Re-run it whenever you start new
sessions: one that already has a tab is skipped, and tabs are never closed for
you.

Tabs you open by hand work too, because `cx open` records its target on the
local tmux window it was launched in:

```sh
# C-b c
cx open web1:api@review    # this tab is now  ▲ api@review
```

```
 ● api   ○ blog   ▲ api@review   ◐ api/authfix           cx 2: api@review blog   14:32
```

| default | `CX_BAR_ICONS=nerd` | state |
|---|---|---|
| `●` | check-circle | idle — the turn finished, it is waiting for you |
| `◐` | spinner | working |
| `▲` | warning triangle | blocked — it needs an answer only you can give |
| `○` | empty circle | fresh — up, nothing asked of it yet |
| `◌` | hourglass | starting — Claude has not finished starting; often a new folder's trust prompt |
| `✗` | times-circle | dead |

Icons are drawn in your status bar's own colours: the shape carries the
state, and your theme already owns colour. The Nerd Font set needs a Nerd Font
in the terminal (MesloLGS NF, for instance) and draws empty boxes without one.
`CX_BAR_COLOR=1` colours the states if you want that.

```sh
# ~/.config/cx/config
CX_BAR_ICONS=nerd
CX_BAR_COLOR=1
```

The per-tab lookups do **no** network work — nine tabs redrawing every
interval would be nine round trips otherwise. They read a state cache that the
one `cx bar` job on the right refreshes, the same arrangement
[shell completion](Shell-Completion) uses. Drop the `status-right` line and
the tabs lose their icons, because nothing is refreshing that cache any more.
A state older than `CX_STATE_TTL` (180 seconds) gets no icon rather than a
stale one.

Worth knowing before you build this layout:

- **A tab and a terminal can share a session** on a server with tmux 3.1 or
  later (and agent 0.4.0): both stay attached, and the window follows whichever
  you used last. On an older tmux, opening a session detaches whoever has it,
  so `cx tabs` skips sessions held elsewhere and says so; `--take` opens them
  anyway.
- **The tag outlives the session.** cx execs ssh, so there is no "afterwards"
  in which to clean up. A tab keeps its target until something else claims
  it; what it shows then is that session's real state, `✗` included.
- `CX_TMUX_TAG=0` stops `cx open` tagging windows at all. `CX_TMUX_TITLE=1`
  also renames the window to the target — off by default, because tmux turns
  off `automatic-rename` for any window given an explicit name.

## cx jump

```sh
cx jump                    # the first blocked session with a tab, else the first idle one
cx jump -r                 # refresh states from the servers first
cx jump --states blocked   # only blocked ones
```

`cx bar --setup` binds it to **`prefix + j`**. Press it again for the next
one, cycling. It only goes to sessions that already have a tab, and reads the
same state the icons show, so it is instant and never waits on a server.

## On the server's own bar

Once you are attached, the bar at the bottom is the **server's** tmux, and
`cx open` puts that session's facts in it:

```
[cx-api] 0:claude*   ● idle · Opus 5 · ctx 8% 79k/1M · 5h 18% ↻21:50 · 7d 57% ↻Thu 00:00 · 7d Fable 21% · $1.23 · +12 -3 · ⎇ main · ▲ web@tests
```

State, model, how full the context is, your plan's usage limits — the
five-hour and weekly windows with when each resets, and any single model's
weekly limit — what the session has cost, lines changed, the branch, and any
other cx session on that server showing a permission prompt.

The numbers are Claude's own. Context and cost come from a status line cx has
Claude run after every turn, so a session started before this shows the model
and a token count until it is restarted. The usage limits are your account's
rather than any one session's, so every session shows them, from whichever
reading is newer: the last status line any session ran, or the copy of its
usage screen Claude keeps in `~/.claude.json`. Claude refreshes that copy
rarely, so a reading older than fifteen minutes says so: `(1h ago)`.

It is set on that one tmux session, never on your server's tmux as a whole,
and whatever your bar showed on the right stays after it. It follows
`CX_BAR_ICONS`, and needs agent 0.5.0.

A status line of your own in Claude's settings keeps working: cx runs it, and
Claude shows what it prints. Without one, Claude still keeps a row under its
prompt box for the status line cx gave it, so a session cx starts shows one
empty row there. `CX_SERVER_BAR=0` turns the whole thing off and gives that
row back; like every launch option, it takes effect when the session is next
started (`cx stop`, then `cx open`).

## Notifications

To be told when a session starts needing you, put an executable at
`~/.config/cx/notify` **on the server**. It runs whenever a session turns
`blocked` or `idle` — on a change, not on every check — with the session, its
state and a message, and `CX_NOTIFY_HOST` set to the server:

```sh
#!/bin/sh
# ~/.config/cx/notify — $1 target, $2 blocked|idle, $3 message
[ "$2" = blocked ] || exit 0          # only permission prompts, say
curl -s -d "$CX_NOTIFY_HOST $1: ${3:-needs you}" ntfy.sh/your-topic >/dev/null
```

It runs on the server, so it has to reach you from there: ntfy, Pushover, a
chat webhook. It is run in the background and never waited for. It fires from
Claude's hooks, so only sessions started with them (not `--no-hooks`) notify.
`CX_NOTIFY` in the server's environment names a different file.

Related: [Driving Sessions](Driving-Sessions) ·
[Session States](Session-States) ·
[CONFIGURATION](https://github.com/farajzadeh/cx/blob/main/docs/CONFIGURATION.md)
