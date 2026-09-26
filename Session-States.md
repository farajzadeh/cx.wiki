# Session States

`cx peek` says what each session is doing. `cx bar`, the tab icons and the
driver all use the same states.

```console
$ cx peek
HOST   SESSION            STATE     WHO  QUIET
web1   api/authfix@impl   working   —    4s
web1   api/authfix@tests  idle      —    6m
web1   api@review         blocked   you  22m
web2   blog               starting  —    3m

2 finished — list them with: cx peek --all
```

| state | means | what to do | `cx nudge` |
|---|---|---|---|
| `idle` | the last turn finished; it is waiting for input | judge, then nudge or finish | sends |
| `fresh` | up, but this conversation has not started | send the opening prompt | sends |
| `working` | busy right now | nothing. Leave it | declines |
| `blocked` | stopped on a permission prompt — exact when Claude reported it, a guess after long silence otherwise | a human: answer it with `cx open` | declines |
| `starting` | Claude has not finished starting — usually a new directory's trust prompt | answer it once with `cx open <target>`; **never nudge** | declines |
| `dead` | Claude exited; the pane is back at a shell, or there is no tmux session | `cx open -d` to revive, or `cx forget` if you are done | declines |
| `unknown` | nothing readable: no pinned conversation, or a store cx cannot parse | report it; do not guess | declines |

`--force` makes `cx nudge` send regardless. Right for "stop what you are doing
and do this instead"; wrong in a loop, and on a `starting` session it will end
Claude (see below).

**WHO** is `you` when you have the session attached — `cx nudge` declines
those too, and `cx bar` leaves them out. **QUIET** is how long the
conversation has been silent; for `fresh` and `starting`, which have no
conversation yet, it is how long the session has been up.

**Finished sessions are counted, not listed.** cx keeps reporting a session
whose Claude has exited for as long as its conversation exists — that is how a
driver knows there is work to revive — and after a few weeks that is most of
the list. `cx peek --all` shows them, `cx peek --json` always includes them,
naming a target shows everything about it, and `cx forget <target>` drops one
you are done with.

## `starting`, and why cx will not type into it

The first time Claude runs in a directory it asks **"Do you trust the files in
this folder?"** — with **"No, exit" selected**. Until someone answers, it
writes nothing. The Enter that submits a nudge would pick "No, exit" and end
the session, which is exactly how this was found.

So a session cx started with its hooks, that is running, and from which
Claude has said nothing at all — no status file, no hook, no transcript — is
`starting`, and `cx nudge` refuses it. Answer the prompt once and the session
behaves normally from then on:

```sh
cx open web2:blog      # answer "Yes, proceed", then Ctrl-b d
```

The answer is remembered per directory, so it is asked once per project or
worktree. For unattended builds you can pre-trust the directory instead; see
[Autonomous Builds](Autonomous-Builds#1-a-project-and-one-step-everybody-misses).

A session started before hooks existed, or with `--no-hooks`, cannot be told
apart from one that is simply waiting, and shows `fresh` on the trust prompt.

## `fresh` never expires

Claude writes no transcript until its first exchange, so "just started" and
"nobody has given it anything to do" are the same fact. Whether that has gone
on too long depends on what the caller has already sent, which only the
caller knows. cx reports the fact and how long it has been true; the driver
decides. `cx nudge` sends to `fresh`, because the normal flow is
`cx open -d` followed immediately by the task.

## `idle` is tested before `working`

A turn that ended two seconds ago is idle, not busy — the transcript is fresh
precisely *because* Claude stopped. Testing freshness first would make every
just-finished session look busy for the whole grace period, which is exactly
when a driver most wants to act.

## Where the states come from

The server's agent reports raw facts; the client turns them into a state
(`lib/activity.sh`), because the threshold is your setting and because a pure
function is the only part of this a unit test can pin. The facts, most
trusted first:

1. **Claude Code's own status file**, per process: idle, busy, or waiting on
   a permission prompt. `blocked` from here means a prompt is on screen *now*.
2. **What cx's hooks last reported** — only sessions `cx open` started with
   its hooks have them. This is also how notifications fire.
3. **The conversation transcript**: whether its last main-thread message is
   an assistant turn that ended (`stop_reason: end_turn`), and how long since
   the file last changed. A turn that never finished and has been quiet
   longer than `CX_IDLE_GRACE` is called `blocked`.

The status file outranks the hooks for a reason found the hard way: pressing
Escape at a permission prompt fires no hook at all, so a hook's `blocked`
outlives the prompt it described, while the status file goes back to idle the
moment it is dismissed.

Reading the transcript is the fallback, and the format is harsher than it
looks. Measured on a real store: twelve `.type` values of which only two are
messages — so **the last line of a transcript is usually not a message at
all** — and subagent (sidechain) entries outnumbering main-thread ones two to
one. None of these sources is a documented API; each degrades to the next,
and the last degrades to `unknown`, never to an error.

## Tuning

| variable | default | |
|---|---|---|
| `CX_IDLE_GRACE` | `120` | seconds quiet mid-turn before the transcript reading calls it `blocked` |
| `CX_PEEK_TAIL` | `6` | messages per session in `cx peek --json` (`--tail N` overrides) |
| `CX_STATE_TTL` | `180` | how old the local state cache may be before tab icons and `cx jump` stop trusting it |

Raise the grace period if your work legitimately involves long tool calls:
a false `blocked` costs a pointless escalation, a false `working` costs a
driver that waits forever. It matters less for sessions with hooks, whose
`blocked` is reported rather than inferred.

Related: [Driving Sessions](Driving-Sessions) ·
[Status Bar and Tabs](Status-Bar-and-Tabs) · [Pitfalls](Pitfalls)
