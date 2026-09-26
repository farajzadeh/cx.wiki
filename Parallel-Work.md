# Parallel Work

Two ways to have several things going on one project. They compose, and
picking the right one matters.

![A second conversation with @review, and a worktree with its own branch](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/parallel.gif)

| | `@label` | `/worktree` |
|---|---|---|
| what it is | another **conversation** | another **branch and directory** |
| files | the same files | its own checkout |
| branch | the same branch | its own branch |
| safe for two sessions that both write? | **no** | yes |
| costs | nothing | disk for a checkout; a merge later |
| example | `web1:api@review` | `web1:api/authfix` |

## @label — parallel conversations

Same directory, same branch, a separate Claude session with its own history.

```sh
cx open web1:api            # the main thread
cx open web1:api@review     # a second one, same files
cx stop web1:api@review     # end just that one; web1:api keeps running
```

Use it for a review thread running alongside the work, a question you do not
want in the main conversation's context, or a reader that watches what a
writer is doing. The reviewer must see the builder's actual files — a
reviewer on a different checkout is reviewing different code — which makes
`@label` the natural shape for builder and reviewer
([Autonomous Builds](Autonomous-Builds#4-builder-and-reviewer)).

The catch: both sessions *can* write. Nothing mechanical stops two Claudes in
one directory from overwriting each other's edits. If more than one of them
changes files, give each a worktree.

Labels are letters, digits, `_` and `-`.

## /worktree — parallel branches

A `git worktree` is a second checkout of the same repository, on its own
branch, in its own directory. Two sessions in two worktrees edit different
files and cannot overwrite each other.

```sh
cx wt add web1:api/authfix           # new branch 'authfix', new directory
cx wt add web1:api/ratelimit         # a second task, at the same time
cx open   web1:api/authfix           # work on one
cx open   web1:api/ratelimit         # and the other, in parallel
cx ls                                # both, indented under api, with branches
```

Or create and open in one step: `cx wt add web1:api/authfix --open` (or `-d`
to start the session detached) — see
[Creating and Opening](Creating-and-Opening#cx-wt-add).

Worktrees live in `.worktrees/<project>/<name>` beside the project on the
server, so `ls ~/projects` stays readable.

**cx records nothing about them.** `git worktree list` is the only source of
truth, read fresh on every listing. One you create by hand over SSH shows up
in `cx ls`; one you delete by hand disappears. A second copy of a fact git
already maintains would be a copy that drifts.

They nest with labels: `web1:api/authfix@tests` is a second conversation
inside a worktree — for instance a test-writer beside the implementer on the
same branch.

## Cleaning up

```sh
cx wt rm web1:api/authfix            # remove one; its branch is kept
cx wt rm web1:api/authfix --force    # ...even with uncommitted changes
cx wt rm web1:api --merged           # every worktree that is finished
```

Removing a worktree **never deletes its branch**, so nothing committed is
lost. Use git on the server if you want the branch gone too.

`--merged` removes every worktree of the project that is:

- **merged** — its branch has nothing that is not already in the project's
  branch,
- **clean** — no uncommitted changes, and
- **idle** — no running session.

Anything else is kept, with the reason for each ("has commits that are not in
main", "has uncommitted changes", "has a running session"). Nothing is removed
on a guess. At a terminal, `cx wt rm` with no target picks a worktree —
or, with `--merged`, a project.

## Why two sessions never hijack each other

Claude Code's `--continue` means "the newest conversation in this directory".
If cx used it, two sessions on one project would both resume the *same*
conversation, and the second would silently take over the first — which is
exactly why parallel sessions did not work before cx pinned them.

So every cx session is **pinned** to its own conversation id. The server's
agent records `session name → conversation id` in
`~/.local/share/cx/sessions.json`, starts Claude with `--session-id <id>` the
first time and `--resume <id>` after that. `cx open web1:api` and
`cx open web1:api@review` always come back to the thread you left in that
one, however many you run and in whatever order.

The file is a cache, not state cx owns: delete it and sessions simply start
fresh conversations. The first time a project's default session is opened, it
adopts the directory's newest existing conversation, so a project you used
with plain `claude` before cx picks up where it was.

A related rule, **one conversation, one writer**: `cx ask web1:api@review`
joins that session's conversation — but only when the session is not
running. Two `claude` processes appending to one transcript lose one side's
turns, so against a live session `cx ask` refuses with exit 4 and points at
[`cx nudge`](Driving-Sessions#cx-nudge), which types into the running session
instead.

`cx forget <target>` drops a finished session's pin, so its name's next
`cx open` starts a new conversation (the old one is untouched, and
`cx resume` can still reach it).

Related: [Creating and Opening](Creating-and-Opening) ·
[How Sessions Survive](How-Sessions-Survive) · [Pitfalls](Pitfalls)
