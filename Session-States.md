# Session States

`cx peek` reads each session's own conversation and says what it is doing.

```console
$ cx peek
HOST   SESSION            STATE    WHO  QUIET
web1   api/authfix@impl   working  —    4s
web1   api/authfix@tests  idle     —    6m
web1   api@review         blocked  —    22m
web2   web                dead     —    —
```

| state | means | what to do |
|---|---|---|
| `fresh` | up, this conversation has not started | send the opening prompt |
| `working` | the transcript is still moving | nothing. Leave it |
| `idle` | last turn finished | judge, then nudge or finish |
| `blocked` | mid-turn, quiet past `CX_IDLE_GRACE` (120s) | a human — usually a permission prompt |
| `dead` | Claude exited; the pane is back at a shell | `cx open -d` to revive |
| `unknown` | nothing readable | report; do not guess |

## Two orderings that are deliberate

**`idle` is tested before `working`.** A turn that ended two seconds ago is
idle, not busy — the transcript is fresh precisely *because* Claude stopped.
Testing freshness first would make every just-finished session look busy for
the whole grace period, which is exactly when a driver most wants to act.

**`fresh` never expires.** Claude writes no transcript until its first
exchange, so "just started" and "nobody has given it anything to do" are the
same fact. Whether that has gone on too long depends on what the caller has
already sent, which only the caller knows. cx reports the fact and how long it
has been true; the driver decides.

## Where the states come from

The agent's `observe` verb reports raw facts — tmux liveness, whether the
pane's foreground process is a shell, the transcript's mtime and its last
main-thread message. `lib/activity.sh` turns those into a state, on the
client, because the threshold is your setting and because a pure function is
the only part of this a unit test can pin.

Reading the transcript is most of the work, and the format is harsher than it
looks. Measured on a real store: twelve `.type` values of which only two are
messages — so **the last line of a transcript is usually not a message at
all** — and sidechain entries outnumbering main-thread ones two to one.

## nudge

```sh
cx nudge web1:api@impl "the retry test is still failing — fix that first"
cx nudge web1:api@impl <<'EOF'
...multi-line, via stdin...
EOF
```

It declines, without erroring, when the session is `working`, `blocked`,
`dead`, or open in front of you. **Exit 0 with `sent: false` and a reason** —
a driver in a loop has to tell "busy, come back" apart from "this is broken".

`--force` overrides. Right for "stop what you are doing"; wrong in a loop.

## Tuning

| variable | default | |
|---|---|---|
| `CX_IDLE_GRACE` | 120 | seconds quiet mid-turn before `blocked` |
| `CX_PEEK_TAIL` | 6 | messages in `cx peek --json` |

Raise the grace if your work legitimately involves long tool calls.
