# cx

**Run Claude Code on your servers. Manage it from your laptop.**

The repository's [README](https://github.com/farajzadeh/cx) covers what cx is
and how to install it, and [`docs/`](https://github.com/farajzadeh/cx/tree/main/docs)
is the reference. These pages are the thing neither of them is: a playbook for
the part people find hardest — **letting sessions work without you sitting
there**.

## The short version

```sh
cx new web1:api                                   # a project on a server
cx goal new ship "what finished looks like" \
    --member api@build --member api@review        # write down the target
cx open -d --permission-mode acceptEdits web1:api@build
cx open -d --permission-mode acceptEdits web1:api@review
cx driver > ~/.claude/agents/cx-driver.md         # install the driver
```

Then ask Claude Code to drive your cx goals. It reads each goal, looks at what
every session is doing, sends the next prompt to whichever is ready, and stops
when a goal is paused or done.

## The one idea worth understanding

> **cx classifies structure; it never classifies meaning.**

cx will tell you a session's last turn ended with `stop_reason: end_turn`, or
that it has gone quiet mid-tool-call for four minutes. It will not tell you
whether the work is *done*. That judgement lives in the driver agent, and
keeping it there is what makes the whole thing debuggable — a wrong state is a
bug you can write a fixture for, a wrong judgement is a conversation.

The corollary is that **cx has no loop**. Every command is one-shot and
returns. No `--follow`, no daemon, nothing that polls. Which is why
`cx goal pause` works instantly and cannot fail: there is no process to
signal, only a driver that re-reads the goal each pass.

## Pages

1. **[Autonomous Builds](Autonomous-Builds)** — the playbook, start to finish
2. **[Session States](Session-States)** — what `cx peek` tells you, and what to do about each
3. **[Worked Example](Worked-Example)** — a real project built this way
4. **[Pitfalls](Pitfalls)** — the things that will bite you

Reference lives in the repo:
[README](https://github.com/farajzadeh/cx#readme) ·
[ARCHITECTURE](https://github.com/farajzadeh/cx/blob/main/docs/ARCHITECTURE.md) ·
[SERVERS](https://github.com/farajzadeh/cx/blob/main/docs/SERVERS.md) ·
[CONFIGURATION](https://github.com/farajzadeh/cx/blob/main/docs/CONFIGURATION.md) ·
[TROUBLESHOOTING](https://github.com/farajzadeh/cx/blob/main/docs/TROUBLESHOOTING.md)

## Is this for you?

It suits work that is **well-specified, verifiable, and mechanical in the
middle** — where writing down what "done" means is the hard part and a lot of
the typing that follows is not.

It suits exploratory work badly. If you cannot write the definition of done,
a driver has nothing to drive towards, and you will get something confident
and wrong.
