# cx

**Run Claude Code on your servers. Manage it from your laptop.**

![cx listing projects across two servers and opening a session](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/hero.gif)

Claude Code often has to run somewhere other than your laptop: the
credentials live on a server, the code lives on a server, or the work is long
and should not die with your SSH connection. Once that is true of more than
one machine, you are retyping `ssh` commands and remembering which box has
which project. cx makes a set of servers behave like one workspace.

```sh
cx ls                          # every project, on every server
cx open web1:api               # a persistent Claude session, resumed where you left it
cx wt add web1:api/authfix -d  # a second branch and directory, with a session in it
cx peek                        # what each session is doing
```

Installation and the one-screen tour are in the
[README](https://github.com/farajzadeh/cx#readme). These pages are the depth
behind it.

## The one constraint

> **The client holds no credentials and never runs Claude Code locally.**

Claude runs on your servers, signed in there once, interactively. cx only
knows how to reach them over SSH and ask questions. Nothing about your Claude
sign-in ever passes through the machine you are typing on. Every other design
decision follows from that: the servers own their project registries and
goals, the client is stateless and disposable, and its cache can be deleted at
any moment without changing anything but speed.

The second idea worth knowing early: **cx classifies structure, never
meaning.** It will tell you a session's last turn ended, or that it has gone
quiet mid-tool-call. It will not tell you whether the work is *done* — that
judgement belongs to you or to the [driver agent](Driving-Sessions). Which is
also why cx has no loop: every command runs once and returns.

## Pages

**Everyday use**

- [Creating and Opening](Creating-and-Opening) — `cx new`, `cx wt add`, opening a session in what you just made
- [Interactive Picking](Interactive-Picking) — leave the target out at a terminal and choose from a menu
- [Filtering and Search](Filtering-and-Search) — `cx find`, and narrowing `cx ls`, `cx host ls`, `cx wt ls`
- [Shell Completion](Shell-Completion) — bash, zsh, oh-my-zsh and fish; what completes and from where
- [Parallel Work](Parallel-Work) — `@label` versus `/worktree`, and why sessions never hijack each other
- [Status Bar and Tabs](Status-Bar-and-Tabs) — `cx bar`, `cx tabs`, `cx jump`, the server's own bar, notifications

**Letting sessions run**

- [Driving Sessions](Driving-Sessions) — `cx peek`, `cx nudge`, goals and the cx-driver subagent
- [Session States](Session-States) — what each state means and what to do about it
- [Autonomous Builds](Autonomous-Builds) — the playbook, start to finish
- [Worked Example](Worked-Example) — a real project built this way
- [Pitfalls](Pitfalls) — the things that will bite you

**How it behaves**

- [How Sessions Survive](How-Sessions-Survive) — tmux, disconnection, reboots
- [Skipping Permission Checks](Skipping-Permission-Checks) — `--dangerously-skip-permissions` and permission modes
- [Speed and Caching](Speed-and-Caching) — why `cx ls` is instant and never wrong about your own changes
- [What It Touches](What-It-Touches) — every file cx changes, on your machine and on servers

Reference lives in the repository:
[SERVERS](https://github.com/farajzadeh/cx/blob/main/docs/SERVERS.md) ·
[CONFIGURATION](https://github.com/farajzadeh/cx/blob/main/docs/CONFIGURATION.md) ·
[TROUBLESHOOTING](https://github.com/farajzadeh/cx/blob/main/docs/TROUBLESHOOTING.md) ·
[ARCHITECTURE](https://github.com/farajzadeh/cx/blob/main/docs/ARCHITECTURE.md)

## Targets, in one paragraph

Almost every command takes a target: `host:project[/worktree][@session]`.
`web1:api` is a project, `web1:api@review` a second conversation on the same
files, `web1:api/authfix` a worktree with its own branch and directory, and
`web1:api/authfix@tests` a named session inside that worktree. A bare `api`
resolves against `CX_DEFAULT_HOST`, or across every server when the name is
unique; when it is not, cx says so (exit 5) rather than guessing. At a
terminal, most commands let you leave the target out and
[pick it from a menu](Interactive-Picking).

## Exit codes

Stable, so scripts can branch on them.

| code | means |
|---|---|
| `0` | success — including a `cx nudge` that declined (`sent: false`) |
| `1` | general error |
| `2` | not found |
| `3` | usage — including a missing target when nobody is at a terminal |
| `4` | conflict — for example `cx ask` on a live `@label` session |
| `5` | ambiguous target |
| `78` | configuration error |
| `130` | you backed out of a menu or a prompt |
