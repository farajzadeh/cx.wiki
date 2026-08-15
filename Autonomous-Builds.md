# Autonomous Builds

Start to finish. Every command here is one that runs; `test/doc-audit.sh` in
the repo executes them against a real server on every docs change.

## 1. A project, and one step everybody misses

```sh
cx new web1:api
```

**Pre-trust the directory, or your unattended session will hang forever.**

The first time Claude Code runs anywhere new it asks *"Do you trust the files
in this folder?"* and blocks. Detached, nobody answers, so it waits — silently,
without ever writing a transcript. `cx peek` will report `fresh` for as long as
you let it, which is true and useless.

The answer is recorded per absolute path in `~/.claude.json`:

```sh
python3 - <<'PY'
import json, os, tempfile, shutil
p = os.path.expanduser("~/.claude.json")
d = json.load(open(p))
key = "/home/YOU/projects/api"                 # absolute, no ~
d.setdefault("projects", {}).setdefault(key, {})["hasTrustDialogAccepted"] = True
fd, tmp = tempfile.mkstemp(dir=os.path.dirname(p))
with os.fdopen(fd, "w") as f: json.dump(d, f)
shutil.move(tmp, p)                            # atomic; never edit in place
PY
```

Run it **on the server**, since that is where Claude runs. `--dangerously-skip-permissions`
does *not* cover this — the trust prompt is separate from the permission
system and is only skipped automatically in `-p` mode, which is not what cx
launches.

This is an observed layout rather than a documented API. If it breaks, the
symptom is a session stuck on `fresh` — visible, not silent.

## 2. Write the definition of done

This is the whole input. Everything downstream is mechanical.

```sh
cx goal new ship --member api@build --member api@review <<'EOF'
...prose...
EOF
```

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

`-d` starts and returns instead of taking your terminal.

**A permission mode is not optional here.** A session in default mode stops
before its first file write, and detached that means it hangs invisibly.

| mode | what it does |
|---|---|
| `acceptEdits` | writes freely, still asks for risky commands — **start here** |
| `plan` | plans, changes nothing |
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
`cx peek --json --tail 8`, judge against the definition of done, nudge whichever
member is ready, record it with `cx goal log`. Sleep ~120s between passes;
these sessions do real work that takes minutes.

**A pass where both are `working` and nothing is sent is a complete,
successful pass.**

Never `--force`. A declined nudge is the system saying the session is not
ready. Never answer a permission prompt — a `blocked` session is waiting on a
decision that is yours.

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
cx goal dod ship <<'EOF' # change the target; the old text is kept
cx nudge web1:api@build "stop what you are doing and ..." --force
cx goal show ship --json | jq -r '.log[] | "\(.at) \(.event) \(.text)"'
```

Next: [Session States](Session-States) · [Pitfalls](Pitfalls)
