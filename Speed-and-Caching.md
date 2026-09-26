# Speed and Caching

`cx ls` reads through a cache, so a repeat call does no network work at all.
Uncached, every listing is an SSH round trip per server, and one unreachable
server would stall the whole fan-out — so the cache is as much about
correctness under failure as about speed.

Three properties make it safe to rely on:

- **Your own changes are never stale.** `cx new`, `cx rm`, `cx wt add`,
  `cx open`, `cx stop` and the rest invalidate their server's entry before
  returning, so the next `cx ls` is right without `-r`. A cache that is wrong
  exactly when you just changed something is worse than no cache.
- **A stale entry never makes you wait.** It prints immediately and one
  background refresh is forked — five rapid calls fork one refresh, not five.
- **A dead server costs one timeout, not one per command.** An unreachable
  host is remembered for a minute. Its projects still show from cache, dimmed,
  with a warning that the view is partial.

```sh
cx ls -r          # force a fetch (--refresh)
cx ls --no-cache  # bypass the cache without updating it
cx ls --stale     # accept any age: an offline mode
cx cache status   # what is cached, how old, which hosts are down
cx cache clear [host]
cx cache refresh <host>
```

These flags are global, so they work on any command and in any position.

| setting | default | |
|---|---|---|
| `CX_CACHE_TTL` | `30` | seconds before a listing is stale; `0` disables caching |
| `CX_UNREACHABLE_TTL` | `60` | seconds an unreachable server is remembered |
| `CX_STALE_OK` | `0` | `1` accepts any age and fetches only on `-r` |
| `CX_CONNECT_TIMEOUT` | `5` | seconds before a host is declared unreachable |
| `CX_CONTROL_PERSIST` | `10m` | how long an idle shared SSH connection stays open |

## What is never cached

Some questions are only worth asking live:

- **`cx status` and `cx peek`** always ask the servers. A cached answer to "is
  it running" or "is it stuck" would defeat the point.
- **`cx ls --git` and `--dirty`** compute working-tree state, which is never
  cached.

## What is cached besides listings

Several things read local files so that they can be instant and never touch
the network:

| file | written by | read by |
|---|---|---|
| `~/.cache/cx/list/<host>.json` | any listing | `cx ls`, pickers, previews |
| `~/.cache/cx/targets` | any listing | [shell completion](Shell-Completion) |
| `~/.cache/cx/state` | `cx peek`, `cx bar` | tab icons, `cx jump`, completion, picker rows |
| `~/.cache/cx/goals` | `cx goal ls` | completion |

## The cache is disposable

`rm -rf ~/.cache/cx` changes speed, never correctness: every command falls
back to asking the servers. Nothing is stored there that cannot be fetched
again. Completion and tab icons go blank until something lists again; that is
all.

The other half of the speed is SSH connection sharing: cx multiplexes
connections (`ControlMaster`, kept for `CX_CONTROL_PERSIST`), passed as
`ssh -o` options at call time so your own SSH sessions are unaffected. A
second command within ten minutes skips the handshake entirely.

Related: [What It Touches](What-It-Touches) ·
[CONFIGURATION](https://github.com/farajzadeh/cx/blob/main/docs/CONFIGURATION.md)
