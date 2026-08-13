# ACEmulator on macOS

Everything needed to host an [ACEmulator](https://github.com/ACEmulator/ACE) Asheron's Call
server on a Mac — Docker Compose stack, a control script, and setup docs.

The server itself is upstream's, unmodified: this repo runs the official
`acemulator/ace` image, which is published for `linux/arm64` as well as `linux/amd64`,
so it runs natively on Apple Silicon with no emulation and no .NET SDK on your Mac.

## Quick start

```bash
git clone <this repo> && cd Ac

./bin/ace init                          # .env + generated DB passwords + runtime dirs
./bin/ace dats "/path/to/Asheron's Call"  # copy the client dat files in
./bin/ace doctor                        # Docker, memory, disk, dats, ports
./bin/ace start                         # go
./bin/ace logs -f                       # watch first boot
```

First boot takes **15–40 minutes**: ACE creates three databases, downloads the latest
world database release (~1 GB compressed) and imports it. The log goes quiet during
the import — that is normal, not a hang.

Once it is up, the first account created becomes an Admin automatically:

```bash
./bin/ace account myname mypassword     # or: ./bin/ace console → accountcreate myname mypassword 5
```

Point the AC client at `<your-mac's-LAN-ip>:9000` (`./bin/ace status` prints it).

## What you have to supply

The **client dat files**. They come out of an Asheron's Call client installation and
are not ours to redistribute, so nothing here downloads them.

| File | Required | Approx. size |
| --- | --- | --- |
| `client_cell_1.dat` | yes | ~800 MB |
| `client_portal.dat` | yes | ~700 MB |
| `client_local_English.dat` | yes | ~2 MB |
| `client_highres.dat` | no | ~1.1 GB |

Drop them in `Dats/`, or point `./bin/ace dats` at a client install and it will find
and copy them.

## Requirements

- macOS 12 or newer, Intel or Apple Silicon
- Docker Desktop (OrbStack and Colima work too), with **≥ 6 GiB** given to the VM
- ~25 GiB free disk

## Commands

| | |
| --- | --- |
| `ace init` | Create `.env` with generated passwords, and the runtime directories |
| `ace dats <path>` | Import client dat files from an AC install |
| `ace doctor` | Preflight: Docker, VM memory, disk, dat files, ports |
| `ace start` / `stop` / `restart` | Run the stack (`stop` flushes the shard cleanly) |
| `ace status` | Container state plus the address clients should use |
| `ace logs [-f]` | Server log |
| `ace console` | Attach to the ACE console (detach with **Ctrl-P Ctrl-Q**) |
| `ace cmd "<command>"` | Send one console command without attaching |
| `ace account <user> <pass> [level]` | Create an account (level 0–5, default 5 = Admin) |
| `ace sql` | MySQL shell |
| `ace backup [--with-world]` | Dump `ace_auth` + `ace_shard` to `backups/` |
| `ace restore <file>` | Restore such a dump |
| `ace update` | Pull the latest ACE image and recreate |
| `ace source` / `ace build` | Clone upstream ACE / build the image locally from it |
| `ace destroy` | Remove containers and wipe the database volume |

## Layout

```
docker-compose.yml   ACE server + MySQL, tuned for macOS
.env.example         Every setting, commented; `ace init` copies it to .env
bin/ace              The control script
Config/              Config.js, written by the server on first boot
Dats/                Client dat files (you provide; gitignored)
Content/             World customisation .sql, auto-applied on startup
Mods/                Harmony mods
Logs/                Server logs
backups/             `ace backup` output
launchd/             Optional agent to start the server at login
docs/                Setup, admin and troubleshooting guides
```

## Docs

- [docs/MAC-SETUP.md](docs/MAC-SETUP.md) — full walkthrough, networking, connecting a client, auto-start
- [docs/ADMIN.md](docs/ADMIN.md) — accounts, console commands, backups, updates, content
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — when it does not come up

## Notes on what this stack changes

Upstream's compose file is aimed at Linux hosts. The differences here are all
macOS-motivated and documented inline in `docker-compose.yml`:

- MySQL data lives in a **named volume** rather than a bind mount — bind-mounted
  InnoDB files go through Docker Desktop's file-sharing layer, which is both much
  slower and a corruption risk on unclean shutdown.
- MySQL runs with the binary log off, a larger `max_allowed_packet` for the world
  import, and a tunable buffer pool.
- The MySQL port is published on loopback only.
- `Dats/` is mounted read-only, since ACE opens those files read-only.

## Upstream and licence

- Server: <https://github.com/ACEmulator/ACE> (AGPL-3.0)
- World database: <https://github.com/ACEmulator/ACE-World-16PY-Patches>
- Docs: <https://github.com/ACEmulator/ACE/wiki>

ACEmulator is an educational, non-commercial project and is not affiliated with
Turbine or WB Games. Use of the game client is for interoperability with the
emulated server.
