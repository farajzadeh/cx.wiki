# Pitfalls

Everything here bit somebody.

## The trust prompt eats unattended sessions

First run in any directory, Claude asks whether you trust the folder, with
"No, exit" selected, and waits. Detached, nothing answers and no transcript
is ever written. `cx peek` shows `starting` (or `fresh`, for a session started
with `--no-hooks`) for as long as you let it. Answer it once with
`cx open <target>`, or pre-trust the path — see
[Autonomous Builds](Autonomous-Builds#1-a-project-and-one-step-everybody-misses).
`--dangerously-skip-permissions` does **not** cover it, and every new worktree
is a new path that asks again.

## `cx nudge --force` on a `starting` session ends it

cx refuses to nudge a `starting` session for a reason: the Enter that submits
your prompt answers the trust prompt, and the selected answer is "No, exit".
`--force` overrides the refusal and does exactly that. Answer the prompt by
attaching instead.

## A permission mode is mandatory, and the loud one is not the default answer

Without one, the session stops before its first write. With
`bypassPermissions`, it can run anything on that machine with no prompt.
`acceptEdits` removes the blocker and keeps a brake on commands — start there.

## Two sessions in one directory can overwrite each other

`@label` shares the directory, which is what makes builder/reviewer work and
also what makes it risky. The reviewer's read-only role is a *prompt-level*
guarantee, not a mechanical one — and it has been crossed, by a shell slip
(`S="$SCRATCH" && cat > file` with no `cd`, so a relative redirect landed in
the project).

If the work matters, give the reviewer a worktree. And set a tripwire the
driver checks each pass:

> Stop and report if the reviewer writes inside the project, or runs
> `git commit`/`checkout`/`reset` there.

Fix the *class* when it fires, not the instance. "Always `cd "$SCRATCH" &&`,
never a bare relative redirect" stopped it recurring; deleting the file would
not have.

## A nudge can report success without submitting

Fixed, but worth knowing the shape. cx pastes into the pane then sends Enter;
a TUI draining a large paste can absorb that Enter into the paste. The prompt
sits there complete and unsent while cx says `sent`.

**A driver that trusts "sent" waits forever on a session it never asked
anything.** If you write your own automation on top of `cx nudge`, confirm the
state moved rather than trusting the return.

## `cx ask <target>@<label>` on a live session is refused

Two `claude` processes resuming one conversation means two writers on one
append-only transcript, and the loser's turns vanish. cx exits 4 and points at
`cx nudge`. This was a real bug before it was a guard.

## A worktree needs a commit

`cx new` without `--repo` leaves an empty repository, and a worktree branches
from a commit. cx says so plainly rather than passing git's `invalid reference`
through — but the sequence `cx new` then `cx wt add` does not work as written.

## Uncommitted work is untested work

The `cx_claude_opt` subshell bug — every Claude option silently discarded —
had been broken since the day it was written, with five tests failing the
whole time, because the code sat uncommitted in a working tree and never ran
through CI.

## Judgement is not verification

A session announcing it is finished is not the definition of done being met.
If the DoD says the tests pass, something must have run them. When two sessions
agree, check whether their *evidence* is independent or merely their reasoning
— the jalali build had a fixture agreeing perfectly with an implementation
while 23 of 37 values were wrong, because both descended from the same source.

## What this is bad at

Exploratory work, anything where being wrong is expensive, and anything that
needs taste more than correctness. A reviewer can verify keyboard navigation;
it cannot verify that a layout is beautiful.

Related: [Session States](Session-States) · [Autonomous Builds](Autonomous-Builds) ·
[TROUBLESHOOTING](https://github.com/farajzadeh/cx/blob/main/docs/TROUBLESHOOTING.md)
