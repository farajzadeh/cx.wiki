# How Sessions Survive

`cx open` starts Claude inside a `tmux` session on the server, named after the
target (`cx-api`, `cx-api@review`, ...). The process belongs to the server,
not to your SSH connection, so:

| what happens | what survives |
|---|---|
| **your connection drops** | Claude keeps working. Reattach with `cx open`. |
| **you close your laptop** | the same |
| **you switch machines** | the same — run `cx open web1:api` from anywhere with cx and SSH access |
| **the server reboots** | the process dies, but Claude Code's conversation history is on disk, and `cx open` resumes it |
| **Claude exits** | the pane drops back to a shell; `cx peek` shows `dead`, and `cx open -d` starts Claude again in the same conversation |

Detach without stopping anything: **`Ctrl-b d`**. `cx stop` ends a session —
Claude stops, and the conversation history is kept, so the next `cx open`
resumes where it left off.

## Reattaching never doubles up

Re-running `cx open` on a live session **reattaches** — it does not start a
second Claude on top of the first. The session name is the key: every tmux
command cx sends uses tmux's exact-match form, because a bare name is a
*prefix* match, and `cx-api` would otherwise find `cx-api@review`.

Options that shape the Claude process — permission mode, model, effort —
apply only when the session is created, and cx says so if you pass them to one
that is already running. See
[Skipping Permission Checks](Skipping-Permission-Checks#it-applies-when-the-session-is-created).

## Coming back to the right conversation

Each session is pinned to its own Claude conversation, so `cx open web1:api`
and `cx open web1:api@review` always come back to the thread you left in that
one — they never collide, however many you run at once, and a reboot does not
change which conversation a name resumes. How the pinning works, and why
Claude's own `--continue` could not do this, is on
[Parallel Work](Parallel-Work#why-two-sessions-never-hijack-each-other).

To pick an older conversation in the same directory, `cx resume <target>`
opens Claude's own picker. That choice is not remembered; the next `cx open`
goes back to the session's pinned conversation.

## Being attached from two places

On a server with tmux 3.1 or later (and agent 0.4.0), two terminals can have
the same session attached — a tab and a terminal, say — and the window
follows whichever you used last. On an older tmux, attaching detaches
whoever was there. [Status Bar and Tabs](Status-Bar-and-Tabs#cx-tabs) has the
details.

`cx nudge` will not type into a session you have attached, and `cx bar`
leaves it out: you are already looking at it.

## What does not survive

- **A session's tmux layout** after a reboot: `cx open` makes a fresh tmux
  session and resumes the conversation in it.
- **A turn in progress** when the process dies. The transcript has what was
  written before it stopped; resume and ask Claude to carry on.
- **A permission prompt** Claude was showing. It is asked again, if at all,
  when the work is retried.

Related: [Creating and Opening](Creating-and-Opening) ·
[Session States](Session-States)
