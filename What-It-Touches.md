# What It Touches

cx is deliberately conservative about files it does not own. This is
everything it changes, on your machine and on your servers.

## On your machine

- **One line** added to `~/.ssh/config`:
  `Include ~/.config/cx/ssh.d/*.conf`. Backed up first, shown before it
  happens, and removed by `./install.sh --uninstall`.
- **Servers live in their own files** under `~/.config/cx/ssh.d/`, one
  `<alias>.conf` each. They are ordinary SSH hosts — `ssh web1`, `scp`,
  `rsync` and `git` all work with them, with or without cx.
- **Connection tuning** (connection sharing, timeouts) is passed as `ssh -o`
  options at call time, so your other SSH sessions behave exactly as before.
- **Shell rc files are printed, not changed**, unless you pass
  `--shell-setup`, which shows a diff first.
- **Shell completion** is linked where your shell already looks for it:
  `~/.local/share/bash-completion/completions/cx`, and
  `$ZSH_CUSTOM/plugins/cx` when oh-my-zsh is installed (you still add it to
  `plugins=(...)` yourself). See [Shell Completion](Shell-Completion).
- **Your local tmux**, only if you ask: `cx bar --setup` prints lines for you
  to append. `cx open` run inside tmux sets a `@cx_target` option on that
  window, which is invisible unless those lines use it (`CX_TMUX_TAG=0` turns
  it off). It renames the window only with `CX_TMUX_TITLE=1`.

cx's own files:

| path | what |
|---|---|
| `~/.local/share/cx/` | the installed tree |
| `~/.local/bin/cx` | the shim on your `PATH` (`--prefix` moves it) |
| `~/.config/cx/config` | your settings; kept by upgrades and by `--uninstall` |
| `~/.config/cx/ssh.d/` | one file per server |
| `~/.cache/cx/` | the cache — disposable, see [Speed and Caching](Speed-and-Caching) |

`./install.sh --check` reports what it would change without writing
anything. `--uninstall` removes the tree, the shim and the SSH `Include`, and
leaves your config, cache and server definitions alone.

**Nothing about Claude ever touches this machine.** cx does not install
Claude Code locally, run it locally, or copy credentials anywhere.

## On a server

`cx provision` is idempotent and conservative:

- It installs **only what is missing** — `tmux`, `git`, `jq`, `curl`, bash
  where there is none, and Claude Code — using the server's package manager,
  and **does not invoke `sudo` at all when there is nothing to install**.
- It **never overwrites** an existing `~/.tmux.conf` or project registry.
- It copies the agent to `~/.local/bin/cx-agent` and the driver instructions
  to `~/.local/share/cx/cx-driver.agent.md`.

What the agent keeps, all under `~/.local/share/cx/`:

| file | what | if deleted |
|---|---|---|
| `projects.json` | the registry: name, path, repo, created — only what cannot be derived | projects must be re-added (their files are untouched) |
| `sessions.json` | which conversation each session name is pinned to, and its permission mode | sessions start fresh conversations |
| `goals.json` | goals, their members and logs | goals are gone — the one thing here that is not derivable |
| `state/` | what hooks and status lines last reported | cx reads the conversations instead |
| `driving/<goal>.log` | output of self-driving passes | nothing |

Branches, dirty state, worktrees and live sessions are never written down —
they are computed from git and tmux on every listing, so a worktree made by
hand shows up and one deleted by hand disappears.

**Claude Code's own settings are never modified.** The hooks that let a
session report its state, and the status line behind the server's tmux bar,
are passed to each `claude` launch with `--settings`, not written into
`~/.claude/settings.json`. A session started without them (`--no-hooks`,
`CX_SERVER_BAR=0`) simply has neither.

**The server's tmux is changed per session, never globally.** The bar
`cx open` draws is set on that one tmux session, and whatever your bar showed
on the right is kept after it.

cx **reads** Claude Code's own files — the conversation transcripts under
`~/.claude/projects/`, its per-process status files, and the usage-limit copy
in `~/.claude.json` — to report state. That is an observed layout rather than
a documented API, and every reader degrades rather than failing: if a Claude
Code update moves something, a column goes blank or a state reads `unknown`;
nothing breaks.

Sign-in happens once per server with `cx login <host>`, interactively, and the
credentials stay in that server's `~/.claude/`.

`cx rm <target>` only unregisters a project; `cx rm --purge` deletes its
directory, and says so. `cx wt rm` never deletes a branch.

Related: [Speed and Caching](Speed-and-Caching) ·
[SERVERS](https://github.com/farajzadeh/cx/blob/main/docs/SERVERS.md) ·
[ARCHITECTURE](https://github.com/farajzadeh/cx/blob/main/docs/ARCHITECTURE.md)
