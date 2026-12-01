# boat-keep

When you fork a [boat.dev](https://boat.dev) sandbox, you get the files but not what was running. Your dev server, your tmux session, the agent halfway through a task: gone.

boat-keep fixes that. It saves the running processes with [CRIU](https://criu.org) and puts them back on the fork, memory included. Same PIDs, same state, they just keep going. It also works for stop/resume, reboot and resize.

```sh
boat-keep setup bx_123              # once per sandbox
boat ssh bx_123                     # work inside tmux like you normally do
fork=$(boat-keep fork bx_123)       # about 20 seconds, even with GBs of memory
boat ssh -t "$fork" tmux attach     # everything is still running
```

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/pcstyleorg/boat-keep/main/install.sh | bash
```

Or `npm i -g boat-keep`, or `bunx boat-keep <command>`.

You need bash, python3 and the [boat CLI](https://boat.dev) (logged in) on your laptop. The sandbox should be on boat's default Ubuntu image.

Then run `boat-keep setup <sandbox-id>` once. It installs CRIU and a small service on that sandbox. Forks and snapshots of it inherit both, so you don't run setup again.

## Commands

| Command | What it does |
| --- | --- |
| `boat-keep setup <id>` | Install boat-keep on a sandbox |
| `boat-keep fork <id>` | Fork with everything running. Add `-- --type large` to fork to another size |
| `boat-keep fork <id> --live` | Same, but the source never stops. Takes up to a minute longer |
| `boat-keep stop <id>` / `resume <id>` | Stop and resume without losing anything |
| `boat-keep resize <id> <size>` | Change size in place |
| `boat-keep save <id> <name>` | Save a snapshot for `boat new --from <name>` |
| `boat-keep checkpoint <id>` | Save the processes right now |
| `boat-keep status <id>` | Show what's kept and how the last boot went |

## From code

The same commands are a library, on top of boat's API ([`@boatdev/sdk`](https://docs.boat.dev/sdks/overview)). It needs a `BOAT_API_KEY` from the boat dashboard instead of the `boat` CLI.

```ts
import { createBoatKeep } from "boat-keep";

const keep = createBoatKeep({ log: console.log });   // reads BOAT_API_KEY
await keep.setup("bx_123");
const fork = await keep.fork("bx_123", { type: "large" });   // or ({}, { live: true })
console.log(fork.id, fork.status.fork);
```

It has `setup`, `fork`, `stop`, `resume`, `resize`, `save`, `checkpoint` and `status`, and throws `BoatKeepError` when something fails.

## What gets kept

Your tmux session and everything running inside it. Start the things you care about in tmux, after setup. Anything outside tmux isn't kept.

Besides shells, node and the like, that covers Postgres, a JVM (a Minecraft server), headless Chrome (started with `--no-sandbox`) and GUI programs on their own X display (Xvfb), each tested across several stops and resumes on a new machine. They need a tmux server started after setup.

It also works when you don't use boat-keep's commands:

- Plain `boat stop`, auto-stop, `sudo reboot`: saved right before, restored on the next boot. The processes are paused from that save on, so the disk boat snapshots matches their memory. If the stop doesn't happen, or you resume within boat's 10 minutes on the same machine, they continue where they were.
- Kernel crash or `boat stop --force`: you get the last automatic save, which happens every 5 minutes.
- Plain `boat fork` on a running sandbox: same, the last automatic save.

In the last two cases, and with `fork --live`, the memory that comes back is older than the disk: the processes kept writing after the save. Most programs don't mind. One that trusts both, like a database, can: set `STALE=refuse` in `/etc/boat-keep.conf` and those saves are never restored (`boat-keep status` says so), your processes just start fresh.

Every scenario was tested on real sandboxes. Results are in [test/RESULTS.md](test/RESULTS.md).

## Limits

- `boat-keep fork` pauses the source sandbox for about 10 seconds. `--live` doesn't, but waits for boat's next background snapshot (up to a minute).
- Setup turns off io_uring, which CRIU can't save. Some I/O gets a bit slower.
- Docker containers, GPU, anything holding `/dev/kvm` (the Android emulator) and apps on the sandbox's own desktop aren't supported. GUI programs work on a display started inside tmux (Xvfb).
- Chrome needs `--no-sandbox` (CRIU can't save its nested PID namespaces), and can only be saved once per run for now: the save after a restore fails.
- Inside tmux there is no D-Bus, audio server or dconf, and the server starts with a minimal environment: a few fixed variables and your `PATH`. What your shell's startup files set is there in each pane; what you exported by hand before you ran `tmux` isn't. Only the default tmux server is kept, not one on another socket (`-L`, `-S`). See `spawn` in the agent.
- Open network connections come back closed.
- On a new machine the whole save is read before anything comes back. Up to a few hundred MB that takes seconds. A multi-GB save can take minutes, longer than starting the program again would, and it makes the stop slower too.

## How it works

On your laptop, `boat-keep` is a bash script that runs `boat` commands. For a fork it saves the processes, stops the source (a stop snapshots the disk in seconds), forks, and resumes the source.

On the sandbox, a systemd service restores the last save at every boot. Nothing else waits for that, except `tmux` itself, which waits for its server to be back. It saves at shutdown, every 5 minutes, and when boat stops the sandbox (through boat's `~/.boat/pre-stop` hook).

A few things took real debugging to get right:

- **io_uring.** Node 24 uses it even with `UV_USE_IO_URING=0`, so setup disables it system-wide.
- **Attached tmux clients.** CRIU can't save tmux while you're attached, so clients detach for under a second and reattach.
- **Missing folders.** `/tmp/tmux-1000` doesn't exist after a boot, so restore recreates socket folders first.
- **Lazy disk on forks.** A fork or a new machine serves its disk over FUSE while it's copied in, then swaps in the real one. Processes restored before the swap hold their files through the FUSE view, and their next save recorded paths no later machine has, so the restore after that failed. Each save now records the real paths.
- **Shared memory.** CRIU refuses System V shared memory of the host's IPC namespace, which is Postgres. The tmux server starts in its own.
- **Files in /tmp.** A new machine has an empty `/tmp`, `/run` and `/dev/shm`, and a JVM or Chrome won't restore without its files there. They travel in the save.
- **Sockets to the outside.** GUI programs connect to D-Bus, audio and dconf when they can, and CRIU can't save a socket whose other end isn't in the tree. Inside tmux those are turned off.
- **Memory older than disk.** A process that keeps writing after its save comes back with old memory on a newer disk. Before a stop the tree is paused instead (`criu dump --leave-stopped`).
- **PID clashes.** A fresh boot can take a PID a saved process needs, so new PIDs start at 1,000,000.
- **Big memory.** A fork copies the save onto its disk before restore can read it, at about 120 MB/s. So saves are zstd-compressed (a 2 GB node heap becomes about 210 MB), and after the first full save each one only writes the memory that changed since the last (CRIU `--track-mem`, usually under a few MB in 0.2 s). A 2 GB process went from a 63 s fork to 23 s. Saves are also cut in 32 MB pieces and read in parallel before a restore, which is about 3x faster while the disk is still being copied in.

Settings live in `/etc/boat-keep.conf` on the sandbox: `KEEP_USER`, `ROOT` (the process tree to keep, default `tmux: server`) `INTERVAL` (seconds between saves, default 300), `MAX_CHAIN` (incremental saves before the next full one, default 8), `STALE` (`restore` or `refuse`, see above), `STOP_WAIT` (seconds paused processes wait for a stop that doesn't come, default 120) and `PREFETCH` (parallel readers of a save before a restore, default 32). `/var/lib/boat-keep/history` on the sandbox has what every boot did.

## Contributing

Issues and PRs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
