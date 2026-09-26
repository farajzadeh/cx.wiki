# Driving Sessions

Once you have four sessions going, the problem changes: not *starting* work
but knowing which one needs you, and moving it along without attaching to
each in turn.

![cx peek showing states, then cx nudge sending the next instruction](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/peek-nudge.gif)

Three commands, and one subagent:

- **`cx peek`** — what each session is doing
- **`cx nudge`** — send the next prompt to one that is ready
- **`cx goal`** — write down what a set of sessions is *for*
- **cx-driver** — a Claude Code subagent that does the judging and nudging

The split is deliberate. cx reports facts and moves text; whether a
definition of done has been *met* is a judgement, and judgement lives in the
driver, never in cx.

## cx peek

```console
$ cx peek
HOST   SESSION            STATE    WHO  QUIET
web1   api/authfix@impl   working  —    4s
web1   api/authfix@tests  idle     —    6m
web1   api@review         blocked  —    22m
web2   blog               fresh    —    40s

3 finished — list them with: cx peek --all
```

| state | means |
|---|---|
| `idle` | the last turn finished — it is waiting for you |
| `working` | busy right now |
| `blocked` | stopped on a permission prompt only you can answer |
| `fresh` | up, but nothing has been asked of it yet |
| `starting` | Claude has not finished starting — usually a new folder's trust prompt |
| `dead` | Claude exited |
| `unknown` | nothing readable |

What each means and what to do about it is on
**[Session States](Session-States)**.

WHO is `you` when you have the session attached. QUIET is how long the
conversation has been silent — or, for `fresh` and `starting`, how long the
session has been up.

```sh
cx peek web1:api            # one project's sessions
cx peek --all               # finished (dead) ones too; they are counted, not listed
cx peek --goal ship         # just that goal's members, wherever they are
cx peek --json --tail 8     # the driver's view: facts plus the last 8 messages
```

`cx peek` always asks the servers — a cached answer to "is it stuck" would
defeat the point — and reads a transcript per session, so it is slower than
`cx status`. Use `status` for "what is running", `peek` for "what needs me".

### Knowing without guessing

A session cx starts reports its own state. `cx open` hands Claude Code a set
of hooks (passed at launch, never written into your settings), and Claude Code
keeps a status file of its own, so `blocked` means Claude is showing a
permission prompt **now** — not "it has been quiet for two minutes, it might
be". Sessions started before this, and any started with
`cx open --no-hooks`, fall back to reading the conversation and the
`CX_IDLE_GRACE` threshold.

## cx nudge

```sh
cx nudge web1:api/authfix@tests "the retry test is still failing — fix it"
cx nudge web1:api/authfix@tests <<'EOF'
Multi-line, via stdin. Quotes, $(...) and backticks arrive intact.
EOF
cx nudge                    # at a terminal: choose a live session, then type
```

The text is typed into that session's Claude as if you had attached and
typed it. The reply appears in the session; `cx peek` tells you when the turn
has finished.

It **declines** — exit 0, `sent: false`, and a reason — when the session is
not ready:

| state | why not |
|---|---|
| `working` | it would interleave with the turn in progress |
| `blocked` | it needs a decision, not more text |
| `starting` | on the trust prompt, the Enter that submits would pick "No, exit" and end the session |
| `dead` | there is nothing to type into; `cx open -d` revives it |
| attached | you have it open; cx will not type over your shoulder |

Exit 0 because a non-event is not an error: a driver in a loop has to tell
"busy, come back" apart from "this is broken". And it declines rather than
queueing, because cx has nowhere to keep a queue that is not state it owns,
and draining one would need a daemon it does not have.

`--force` overrides all of those. It is the right call for "stop what you are
doing and do this instead"; it is the wrong call in a loop.

The prompt travels through a tmux paste buffer, never a command line, so
there is no quoting to get wrong and no length limit.

## cx goal

Write down what a set of sessions is for, and it stops being something you
hold in your head:

```sh
cx goal new auth "the auth tests pass and a PR is open" \
    --member web1:api/authfix@impl \
    --member web2:api@tests

cx goal ls                       # all of them, with state
cx goal show auth                # the definition, members, and log
cx goal dod auth "...new..."     # change your mind; the old text is kept
cx goal member add auth web1:api@review
cx goal log auth "asked impl to split the PR" --event note
cx goal pause auth               # stop the driver — nothing is killed
cx goal resume auth
cx goal done auth
```

A goal lives **on a server**, next to the work, so it outlives this terminal
and looks the same from any machine. It is the one thing in cx that cannot be
derived from anything else. With more than one server and no default, name
the one that holds it: `cx goal --host web1 ...`, or set `CX_GOAL_HOST`.

Members are stored as written. A bare `api/authfix@impl` means the goal's own
server; a qualified `web2:api@tests` means another, which is how one goal
spans hosts with no replication.

`cx goal dod` keeps the old text in the goal's `revisions`: changing your mind
halfway is normal, and afterwards the only way to know what a session was
actually asked for is to have kept it. Long definitions are best sent on
stdin (`cx goal new ship <<'EOF' ... EOF`), where nothing can mangle them.

**`cx goal pause` really stops the driver**, because there is nothing to
stop: no process is signalled and no session is touched. A driver re-reads
the goal on every pass and stops when it is not active.

cx never decides a goal is done. You or your driver says so, with
`cx goal done`.

## The driver

```sh
cx driver > ~/.claude/agents/cx-driver.md      # for every project
cx driver > .claude/agents/cx-driver.md        # for this one
```

Then ask Claude Code to drive your cx goals — once, or on an interval with
`/loop 3m drive my cx goals`. Each pass it re-reads every active goal, reads
`cx peek --goal <name> --json --tail 8`, judges what the sessions have
actually achieved against the definition of done, nudges whichever member is
ready, and records what it did with `cx goal log`. It stops when a goal is
paused or done.

It never answers a permission prompt for you and never forces a nudge — those
are yours. Read the file before installing it: it is meant to be edited to
suit how you work.

## Goals that drive themselves

A driver you run by hand sees the sessions when you run it. A goal can
instead be driven the moment a member finishes a turn:

```sh
cx goal on-stop ship --max 6        # at most six driver passes an hour (the default)
cx goal on-stop ship --model sonnet
cx goal on-stop ship --off
```

When a member's turn ends, its Stop hook runs one pass of the cx-driver agent
on the server, as a `claude -p` call — **so it spends tokens**. It is off
unless you turn it on, capped per hour, one pass per goal at a time, and it
stops the moment the goal is paused or done. Everything it did is in
`cx goal show ship`.

It needs `cx provision` to have copied the driver to the server, and members
started with cx's hooks (not `--no-hooks`). This is the one place cx starts
Claude by itself, and it is still not a loop: each pass is triggered by a
turn ending and runs once.

## Why there is no --follow

cx contains no loop: every command runs once and returns. No `--wait`, no
daemon, nothing that polls. A client daemon would contradict "the client is
stateless and disposable"; a server daemon would need a driver Claude with its
own conversation, which is a recursion into the problem being solved. The
interval comes from whatever calls cx — you, `/loop`, tmux's
`status-interval` for [`cx bar`](Status-Bar-and-Tabs), or a member's Stop hook.

Next: [Session States](Session-States) ·
[Autonomous Builds](Autonomous-Builds) ·
[Status Bar and Tabs](Status-Bar-and-Tabs)
