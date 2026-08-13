# Hosting ACEmulator on a Mac

A full walkthrough. If you just want the commands, the README quick start is enough.

---

## 1. Install Docker

[Docker Desktop](https://www.docker.com/products/docker-desktop/) is the straightforward
choice. [OrbStack](https://orbstack.dev/) is a faster, lighter drop-in; [Colima](https://github.com/abiosoft/colima)
works too if you prefer the CLI.

Then give the VM enough memory — **Docker Desktop → Settings → Resources**:

| | |
| --- | --- |
| Memory | 6 GiB minimum, 8 GiB comfortable |
| Disk | 25 GiB free |
| CPUs | 4 or more |

Memory is the one that actually bites. The world database import is the peak, and
below roughly 4 GiB the MySQL process gets OOM-killed partway through, leaving a
half-imported world that fails in confusing ways later.

With Colima, size the VM when you create it:

```bash
colima start --cpu 4 --memory 8 --disk 60
```

`./bin/ace doctor` checks all of this and tells you what is short.

---

## 2. Get the client dat files

ACE reads the game's data files directly — landblocks, weenies, spell tables, the lot.
They come from an Asheron's Call client installation (the end-of-retail client). We
cannot ship them.

Required:

- `client_cell_1.dat` (~800 MB)
- `client_portal.dat` (~700 MB)
- `client_local_English.dat` (~2 MB)

Optional — the server logs a note and carries on without it:

- `client_highres.dat` (~1.1 GB)

If your client lives on a Windows machine, copy the folder over the network or a
USB drive, then:

```bash
./bin/ace dats "/Volumes/USB/Asheron's Call"
```

The script looks in the directory you give it and in a `Dats/` subdirectory, copies
what it finds, and verifies the required three landed. You can equally just drop the
files into `Dats/` yourself.

ACE checks each file's iteration on startup and warns if it is not the expected
end-of-retail version (cell 982, portal 2072, language 994, highres 497). A warning
here means an older or patched client — usually workable, occasionally the source of
odd content bugs.

---

## 3. Configure

```bash
./bin/ace init
```

This copies `.env.example` to `.env`, generates two 32-character database passwords,
locks the file to mode 600, and creates the runtime directories.

Worth knowing about `.env`:

- `MYSQL_DATABASE=ace%` is deliberate. The MySQL image grants `acedockeruser` full
  rights on every database matching that pattern, which is what allows ACE to create
  `ace_auth`, `ace_shard` and `ace_world` itself on first boot. ACE drops the literal
  `ace%` database during setup.
- `ACE_SQL_DOWNLOAD_LATEST_WORLD_RELEASE=true` is what fetches the world database.
- `ACE_NONINTERACTIVE_SETUP=true` answers ACE's first-run wizard from these variables.
  Leave it on — inside a container there is nobody to answer the prompts.
- The MySQL port is published on `127.0.0.1` only. Change `ACE_DB_BIND` if you
  genuinely want it exposed.

---

## 4. Preflight and start

```bash
./bin/ace doctor
./bin/ace start
./bin/ace logs -f
```

What happens on first boot, in order:

1. MySQL initialises its data directory and becomes healthy (a minute or so).
2. ACE writes `Config/Config.js` from the `.env` values.
3. ACE creates the three databases and imports the base schema.
4. ACE downloads the latest `ACE-World-16PY-Patches` release and imports it. **This
   is the long step** — 15 to 40 minutes depending on your Mac and disk. The log is
   quiet through most of it.
5. ACE applies database patches, loads the dat files, and starts the world.

You are up when the log shows the world booting and the listener on 9000. After that,
restarts take under a minute.

`Config/Config.js` persists on the host, so it is written once and reused. Edit it
directly for anything `.env` does not cover (session limits, preloaded landblocks,
world-database precaching), then `./bin/ace restart`.

---

## 5. Create your first account

The first account created on a fresh authentication database is **promoted to Admin
automatically** — ACE checks for an existing admin at startup and grants the next one.

```bash
./bin/ace account myname mypassword
```

Or interactively:

```bash
./bin/ace console
# accountcreate myname mypassword 5
# Ctrl-P Ctrl-Q to detach — Ctrl-C would shut the server down
```

Auto account creation is also on by default (`AllowAutoAccountCreation` in
`Config/Config.js`), so simply logging in with a new name and password creates the
account. Turn that off before letting anyone outside the house connect.

---

## 6. Connect a client

The Asheron's Call client is Windows-only. On a Mac you have three options: run it in
Parallels/VMware, run it under CrossOver or Whisky, or just play from a Windows PC on
the same network while the Mac hosts.

The server address is your Mac's LAN IP on port 9000 — `./bin/ace status` prints it.

**With [ThwargLauncher](https://github.com/Thwargle/ThwargLauncher)** (what most people
use): add a server with that address and port, add your account, launch.

**Straight from the client:**

```
acclient.exe -h 192.168.1.50:9000 -a myname -v mypassword -rodat off
```

`localhost` works from the hosting Mac itself if you are running the client there
under Parallels with shared networking.

### macOS firewall

If the application firewall is on (System Settings → Network → Firewall), the first
inbound connection prompts to allow `com.docker.backend` — allow it. If you dismissed
the prompt, Firewall → Options → add Docker and set it to allow incoming connections.

### Playing over the internet

Forward **UDP 9000 and 9001** to your Mac on your router, and hand out your public IP.
Both ports matter: the client talks to 9000, and the server replies from 9001.

Give your Mac a DHCP reservation or a static IP first, or the forward will point at
the wrong machine after a reboot.

Before opening it up, turn off `AllowAutoAccountCreation` in `Config/Config.js` and
create accounts yourself.

---

## 7. Keep it running

macOS sleeps. A sleeping Mac is an offline server.

The optional launchd agent starts the stack at login and holds a power assertion
(`caffeinate -s`) so the machine stays awake while it is plugged in:

```bash
mkdir -p ~/Library/LaunchAgents
sed "s|__ACE_ROOT__|$PWD|g" launchd/com.acemulator.server.plist.example \
  > ~/Library/LaunchAgents/com.acemulator.server.plist
launchctl load ~/Library/LaunchAgents/com.acemulator.server.plist
```

To stop it starting at login:

```bash
launchctl unload ~/Library/LaunchAgents/com.acemulator.server.plist
```

Two caveats:

- It is a **LaunchAgent**, so it runs at login, not at boot, and it needs Docker
  Desktop to be running. Turn on "Start Docker Desktop when you sign in" in Docker's
  settings, and enable automatic login on the Mac if it should recover from a power
  cut unattended.
- `caffeinate -s` prevents sleep on AC power only. On a laptop running on battery the
  Mac will still sleep. For a display-closed setup, either keep it plugged in or use
  System Settings → Battery/Lock Screen to prevent sleep.

The containers themselves use `restart: unless-stopped`, so they come back after a
Docker restart on their own.

---

## 8. Back up

The shard database holds every character, item and house. Back it up.

```bash
./bin/ace backup                 # ace_auth + ace_shard
./bin/ace backup --with-world    # include ace_world, if you have customised it
```

Dumps land in `backups/` as timestamped gzips. The world database is a reproducible
download, so it is excluded by default.

A weekly cron entry is enough for a home shard:

```bash
crontab -e
# 0 4 * * 0  cd /Users/you/Ac && ./bin/ace backup
```

Restore with `./bin/ace restore backups/ace-20260813-040000.sql.gz`, then restart.
