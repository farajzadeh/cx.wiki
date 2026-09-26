# Autonomous Builds

Start to finish: two sessions building one project unattended, with a driver
moving them towards a written definition of done. The concepts are on
[Driving Sessions](Driving-Sessions); this is the order to do things in.

## 1. A project, and one step everybody misses

```sh
cx new web1:api
```

**Answer the trust prompt, or your unattended session will never start.**

The first time Claude Code runs anywhere new it asks *"Do you trust the files
in this folder?"* — with "No, exit" selected — and waits. Detached, nobody
answers. `cx peek` shows the session as `starting`, and `cx nudge` refuses to
type into it, because the Enter that submits a prompt would pick "No, exit"
and end the session.

The simplest fix is to answer it once, by hand, before you walk away:

```sh
cx open web1:api          # answer "Yes, proceed", then Ctrl-b d
```

The answer is remembered per absolute path, so every later session in that
directory — `@build`, `@review`, any other label — starts straight away. A
worktree is a different path and asks again.

To do it without attaching, pre-trust the path **on the server** (where
Claude runs) in `~/.claude.json`:

```sh
python3 - <<'EOF'
import json, os, tempfile, shutil
p = os.path.expanduser("~/.claude.json")
d = json.load(open(p))
key = "/home/YOU/projects/api"                 # absolute, no ~
d.setdefault("projects", {}).setdefault(key, {})["hasTrustDialogAccepted"] = True
fd, tmp = tempfile.mkstemp(dir=os.path.dirname(p))
with os.fdopen(fd, "w") as f: json.dump(d, f)
shutil.move(tmp, p)                            # atomic; never edit in place
EOF
```

`--dangerously-skip-permissions` does *not* cover this — the trust prompt is
separate from the permission system and is only skipped automatically in `-p`
mode, which is not what cx launches.

This is an observed layout rather than a documented API. If it breaks, the
symptom is a session stuck on `starting` — visible, not silent. (A session
started with `--no-hooks` cannot be told apart from one that is waiting, and
shows `fresh` instead.)

## 2. Write the definition of done

This is the whole input. Everything downstream is mechanical.

```sh
cx goal --host web1 new ship --member api@build --member api@review <<'EOF'
...prose...
EOF
```

`--host` names the server that holds the goal; bare members like `api@build`
are on that server. With a single server, or `CX_DEFAULT_HOST` or
`CX_GOAL_HOST` set, it can be left out.

On **stdin**, never as an argument: a definition of done is prose with
backticks, quotes and `$(...)` in it, and this way nothing on either side of
the SSH connection can mangle it.

What makes one work:

- **Name the finish line in terms someone else can check.** "the API answers
  correctly on a manual curl, `npm test` and `npm run build` both pass, and the
  README's instructions work when followed" — every clause executable.
- **Name the traps.** Domain knowledge the sessions cannot infer. *"Use the
  `Asia/Tehran` IANA zone, never a fixed +03:30 — Iran abolished DST in 2022"*
  is the difference between correct and an hour wrong for half the year.
- **Point at real code for house style** rather than describing conventions.
- **Leave the implementation alone.** That is the part they are good at.
- **Leave verification out.** How to check is the reviewer's problem, and it
  will invent better checks than you will.

Changing your mind is expected and non-destructive — `cx goal dod ship` keeps
the old text in `revisions`, so what a session was actually asked for at the
time stays recoverable.

## 3. Start the sessions

```sh
cx open -d --permission-mode acceptEdits web1:api@build
cx open -d --permission-mode acceptEdits web1:api@review
```

`-d` starts and returns instead of taking your terminal. Returned is not
ready: `cx peek` should show both as `fresh` within a few seconds. `starting`
means the trust prompt from step 1 is still waiting.

**A permission mode is not optional here.** A session in default mode stops
before its first file write, and detached that means it hangs invisibly.

| mode | what it does |
|---|---|
| `acceptEdits` | applies edits, still asks before running commands — **start here** |
| `plan` | plans, changes nothing |
| `auto`, `manual`, `dontAsk` | passed to Claude Code as they are |
| `bypassPermissions` | asks nothing (`--dangerously-skip-permissions` is the loud spelling) |

`acceptEdits` removes the actual blocker. Reach for `bypassPermissions` only
on a machine you can afford to have broken — it means that session can run
anything, and cx says so at launch, louder when detached.

The mode is fixed when the pane's Claude starts and is invisible from inside
it, which is why `cx status` has a MODE column. It is the only place you can
find out.

## 4. Builder and reviewer

Two `@labels` on one project — **the same directory, same files**, each with
its own conversation. A reviewer looking at a different checkout is reviewing
different code.

The cost is real: both *can* write. The roles are enforced in the opening
prompts, not mechanically:

> You READ, RUN and REPORT. You must never create, edit or delete a file in
> that project, and never `git commit`. You share a directory with the builder,
> so any write from you can silently destroy their work.

If the history matters more than the convenience, give the reviewer a worktree
(`cx wt add api/review`) so it is *incapable* of touching the builder's files.

One line in the builder's opening prompt does more work than it looks:

> Work in reasonably sized chunks and finish each turn at a natural stopping
> point so your progress is visible.

A session that works for forty minutes without finishing a turn is one the
driver cannot help — `cx peek` shows `working` the whole time and a nudge would
interleave with work in progress.

## 5. Drive it

```sh
cx driver > ~/.claude/agents/cx-driver.md
```

Then ask Claude Code to drive your cx goals, or `/loop 5m drive my cx goals`.

Each pass: re-read the goal (**every** pass — it can change under you), read
`cx peek --goal ship --json --tail 8`, judge against the definition of done,
nudge whichever member is ready, record it with `cx goal log`. Sleep ~120s
between passes; these sessions do real work that takes minutes.

**A pass where both are `working` and nothing is sent is a complete,
successful pass.**

Never `--force`. A declined nudge is the system saying the session is not
ready. Never answer a permission prompt — a `blocked` session is waiting on a
decision that is yours.

### Or let the goal drive itself

Instead of a driver loop on your machine, the server can run one driver pass
whenever a member finishes a turn:

```sh
cx goal on-stop ship --max 6
```

Each pass is a `claude -p` run on the server, so it spends tokens — capped at
`--max` an hour, one at a time, stopped by `cx goal pause`. It needs
`cx provision` to have copied the driver to the server and members started
with cx's hooks (the default). See
[Driving Sessions](Driving-Sessions#goals-that-drive-themselves).

## 6. Verify it yourself

Not by asking the sessions whether they finished. Run the tests, curl the API,
load the UI, follow the README's own instructions. If the definition of done
says something is verified against an external source, go and read that source.

Then:

```sh
cx goal done ship
```

## Steering while it runs

```sh
cx goal pause ship       # the driver stops; nothing is killed
cx goal dod ship < new-dod.md   # change the target; the old text is kept
cx nudge web1:api@build "stop what you are doing and ..." --force
cx goal show ship --json | jq -r '.log[] | "\(.at) \(.event) \(.text)"'
```

Next: [Session States](Session-States) · [Driving Sessions](Driving-Sessions) · [Pitfalls](Pitfalls)
