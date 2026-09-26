# Shell Completion

Tab completes commands, flags, servers and whole targets, one step at a time,
with sessions described by what they are doing where the shell can show it.

![Tab completing a target from host to session](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/completion.gif)

## Setting it up

`install.sh` sets it up where it can, and with `--shell-setup` writes the rc
lines for you after showing a diff. By hand:

### bash

`install.sh` links the script into
`~/.local/share/bash-completion/completions/cx`, which the bash-completion
package loads by itself. Without that package, add to `~/.bashrc`:

```sh
eval "$(cx completion bash)"
```

It works with bash 3.2 (macOS's default), with or without bash-completion.

### zsh

In `~/.zshrc`, **after** `compinit`:

```sh
source <(cx completion zsh)
```

Or install it as a file on your `$fpath`, which loads faster:

```sh
mkdir -p ~/.zfunc
cx completion zsh > ~/.zfunc/_cx
# in ~/.zshrc, before compinit:
fpath=(~/.zfunc $fpath)
```

### oh-my-zsh

cx ships an oh-my-zsh plugin. `install.sh` links it into
`$ZSH_CUSTOM/plugins/cx` when it finds oh-my-zsh; by hand:

```sh
ln -s ~/.local/share/cx/completions/omz/cx \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/cx"
```

Then add `cx` to `plugins=(...)` in `~/.zshrc` and open a new shell.

The plugin also defines four aliases:

| alias | runs |
|---|---|
| `cxl` | `cx ls` |
| `cxo` | `cx open` |
| `cxp` | `cx peek` |
| `cxs` | `cx status` |

To turn them off, put this in `~/.zshrc` **before** oh-my-zsh is sourced:

```sh
zstyle ':omz:plugins:cx' aliases no
```

### fish

```sh
cx completion fish > ~/.config/fish/completions/cx.fish
```

### Keeping it current

`cx completion <shell>` prints the script for the cx you have installed, so
the `eval` and `source` forms always match it. The file forms (`~/.zfunc/_cx`,
the fish file) are a copy: regenerate them after upgrading cx to pick up new
commands and flags. The bash link and the oh-my-zsh plugin point into the
installed tree and follow upgrades by themselves.

## What completes

Commands and their subcommands (`cx host <TAB>`, `cx goal <TAB>`), each
command's own flags, global flags anywhere, and flag values with a fixed set:
`--permission-mode`, `--model`, `--effort`, `--sort`, `--group`, `--icons`,
`--states`, `--output-format`, `--host`, `--goal`, `cx completion <TAB>`.

### Targets, one level at a time

A target is a small tree, and offering every leaf at once buries the
projects. So each level appears only once its parent is typed in full:

```
cx open <TAB>              web1:api  web1:web  web1:docs  web2:blog  web2:infra
cx open web1:<TAB>         web1:api  web1:web  web1:docs
cx open web1:api<TAB>      web1:api  web1:api/authfix  web1:api/ratelimit  web1:api@review
cx open web1:api/authfix<TAB>
                           web1:api/authfix  web1:api/authfix@tests
```

The first Tab lists projects rather than every worktree and session under
them; typing a project in full adds its worktrees and `@labels`. A candidate
with children gets no trailing space, so a second Tab descends into it. (bash
shows candidates without the `web1:` it has already completed, because it
splits words at the colon; what is inserted is the whole target.)

What is offered depends on what the command takes:

| command | completes |
|---|---|
| `open`, `resume`, `shell`, `ask`, `peek`, `find` | anything: projects, worktrees, sessions |
| `code`, `wt rm` | projects and worktrees |
| `rm` | projects |
| `new` | `host:` |
| `wt add` | `host:project/`, ready for a new name |
| `wt ls` | hosts and `host:project` |
| `stop`, `nudge` | running sessions |
| `forget` | any session cx has seen, finished ones included |
| `ls`, `provision`, `login`, `doctor`, `host test/edit/rm` | hosts |
| `host import` | hosts from your own `~/.ssh/config` |
| `goal show/dod/pause/...` | goal names |

In zsh and fish, sessions come with their state beside them — `idle`,
`working`, `blocked` — so `cx nudge <TAB>` shows you which one is ready.

## No network, ever

Completion never connects to a server — not even a background refresh. Tab
must never hang on an unreachable host, and a slightly stale list is a far
better failure than a frozen shell. It reads files cx keeps as a side effect
of commands you ran anyway:

| completes | from | written by |
|---|---|---|
| hosts | `~/.config/cx/ssh.d/*.conf` | `cx host add`, `cx host import` |
| projects and worktrees | `~/.cache/cx/targets` | any listing: `cx ls`, a picker |
| `@labels` and their state | `~/.cache/cx/state` | `cx peek`, `cx bar` |
| goal names | `~/.cache/cx/goals` | `cx goal ls` |

What that means in practice:

- **A new project appears after the next listing.** `cx new` invalidates the
  cache; the next `cx ls` puts it into completion.
- **A new `@label` appears after the next `cx peek`** — or on its own within
  seconds if [`cx bar`](Status-Bar-and-Tabs) is in your tmux status line,
  since it refreshes the state cache every redraw.
- **Something removed by hand over SSH** lingers until the next listing.
- `rm -rf ~/.cache/cx` empties completion until you list again. It changes
  nothing else.

## Troubleshooting

**Tab does nothing for targets.** Nothing has been listed yet. Run `cx ls`
once. Until `cx peek` has run, `cx stop` and `cx nudge` offer projects rather
than running sessions.

**Tab does nothing at all.** Check completion is loaded: `complete -p cx` in
bash, `echo $_comps[cx]` in zsh — both should name `_cx`. If not, add the line
for your shell above and open a new shell.

**oh-my-zsh ignores the plugin.** `cx` must be in `plugins=(...)` and
`$ZSH_CUSTOM/plugins/cx` must exist. oh-my-zsh caches its completion index,
so after adding the plugin once:

```sh
rm -f ~/.zcompdump* && exec zsh
```

**bash turns `web1:api` into `web1:web1:api`.** Something replaced cx's
completion function with one that ignores `COMP_WORDBREAKS`. `complete -p cx`
should print `complete -o nospace -F _cx cx`; re-run
`eval "$(cx completion bash)"` if it does not.

More in
[TROUBLESHOOTING](https://github.com/farajzadeh/cx/blob/main/docs/TROUBLESHOOTING.md#shell-completion).
