# Filtering and Search

Two ways to find something once there are a few servers' worth of it: **choose
it from a menu** with `cx find`, or **narrow a listing** with `cx ls` and its
filters.

## cx find

![cx find: choose a target, then what to do with it](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/find.gif)

```sh
cx find                 # every project, worktree and live session
cx find api             # ...with "api" already typed into the filter
cx find --print [q]     # print the chosen target and do nothing else
cx pick                 # the same command
```

After you choose a target, a second menu asks what to do with it:

| action | runs |
|---|---|
| open | `cx open <target>` |
| shell | `cx shell <target>` |
| code | `cx code <project or worktree>` |
| peek | `cx peek <target>` |
| nudge | asks for the text, then `cx nudge <target>` |
| stop | `cx stop <target>` |
| new session | asks for a name, then `cx open <project or worktree>@<name>` |
| print | prints the target |

Each is the ordinary command, run exactly as if you had typed it — `cx find`
adds no behaviour of its own that could drift from theirs. It is only a way of
arriving at a target.

### --print, for `$(...)`

`--print` skips the second menu and writes only the target to stdout (the
menu itself is drawn on stderr), so it composes with anything that takes a
target, including commands with no picker of their own:

```sh
cx ask "$(cx find --print api)" "what changed today?"
cx goal member add release "$(cx find --print)"
cx peek --json "$(cx find --print authfix)" | jq .
```

If you cancel, the substitution is empty and `cx find` exits 130, so
`set -e` scripts stop rather than running the outer command on nothing.

`cx find` needs a terminal. With none, or under `--json` or `-y`, it exits 3.
Everything about the menu itself — fzf or built-in, the cache-only preview,
`CX_PICKER` — is on [Interactive Picking](Interactive-Picking).

## cx ls

![cx ls narrowed by pattern and filters](https://raw.githubusercontent.com/farajzadeh/cx/main/docs/media/ls-filter.gif)

```sh
cx ls                       # every project on every server
cx ls web1                  # one server
cx ls auth                  # anything containing "auth"
cx ls web1 'api*'           # on web1, names starting with api
```

### Patterns

Case-insensitive. Plain text matches **anywhere** in a field (`auth` finds
`authfix`); text with a `*` is a **glob over the whole field** (`api*`,
`*-fix`). The fields are the host, project, worktree, branch and repo — and
the target forms `web1:api` and `api/authfix` count as fields too, so
`'web1:*'` works. Quote globs so your shell does not expand them.

**A single word is a host if a host by that name is configured, and a pattern
otherwise.** `cx ls web1` lists web1; `cx ls api` searches. To search for text
that happens to be a host's name, say so with `-f`:

```sh
cx ls -f web1               # anything whose repo, branch or name contains "web1"
```

The reverse surprise — a mistyped host silently becoming a pattern — is
caught too: when that gives an empty listing, cx says the word was not a
configured host and was taken as a pattern.

### Filters

They combine — a row must pass every one — and `--json` honours all of them
in its usual shape.

| flag | keeps |
|---|---|
| `-f`, `--filter PATTERN` | rows matching the pattern (see above) |
| `--host H[,H...]` | only these servers; repeatable. **The others are never contacted** |
| `--live` | a session is running in it now |
| `--active DUR` | touched within `DUR` — `30m`, `2h`, `7d`, `2w` |
| `--idle DUR` | not touched for `DUR`; never touched counts as idle |
| `--dirty` | uncommitted changes. Implies `--git`, so it is never served from cache |
| `--no-worktrees` | projects only |

```sh
cx ls --live                # what is running
cx ls --active 2h           # what you touched this afternoon
cx ls --idle 30d            # untouched for a month: candidates for cx rm
cx ls --dirty --host web2   # uncommitted work on web2
```

**How worktrees are kept.** A project that matches keeps all its worktrees. A
project that does not match, but has a worktree that does, is shown as the
heading for just that worktree — so `cx ls authfix` shows `api` with
`api/authfix` under it and nothing else of `api`. The same rule applies to
`--live`, `--active`, `--idle` and `--dirty`.

### Layout

```sh
cx ls --group host          # a heading per server instead of a HOST column
cx ls --sort active         # most recently touched first
```

| `--sort` | order |
|---|---|
| `name` | alphabetical |
| `active` | most recent first |
| `sessions` | most conversations first |
| `host` | by server |
| `none` | the servers' own order (the default) |

`--sort active` and `--sort sessions` count a project's worktrees as part of
it: a project whose worktree you used a minute ago is recent.

To make a layout your default, set it in `~/.config/cx/config`:

```sh
CX_LS_GROUP=host
CX_LS_SORT=active
```

`--group none` or `--sort none` overrides the default for one call. `--json`
honours `--sort` and ignores `--group`: grouping is a way of drawing a table,
not a different answer.

## cx host ls

```sh
cx host ls                  # every configured server
cx host ls web              # alias, address, kind or root containing "web"
cx host ls --reachable      # those that answered last time
cx host ls --down           # those that did not
```

The same pattern rules as `cx ls` (also as `-f PATTERN`), over the alias, the
address (`user@hostname`), the kind and the project root.

The PROJECTS and STATE columns come from the cache and never cost a
connection. STATE is the last attempt — `up`, `down`, or `—` if there has been
none since the cache was cleared — not a fresh probe. `cx ls -r` asks again;
`cx host test <alias>` diagnoses one.

## cx wt ls

```sh
cx wt ls                    # every worktree everywhere
cx wt ls web1:api           # one project's
cx wt ls -f fix             # worktrees whose name, branch, project or host matches
```

`-f` means what it means in `cx ls`: plain text anywhere, or a glob with `*`.

Related: [Interactive Picking](Interactive-Picking) ·
[Shell Completion](Shell-Completion) · [Speed and Caching](Speed-and-Caching)
