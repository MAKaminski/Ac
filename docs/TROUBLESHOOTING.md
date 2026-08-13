# Troubleshooting

Start with `./bin/ace doctor` — it catches most of the setup-time problems below.
Then `./bin/ace logs -f`, since ACE is fairly loud about what went wrong.

---

## First boot seems stuck

**Symptom:** the log stops after the database setup messages and nothing happens for
a long time.

Usually it is not stuck. ACE is downloading and importing the world database — about
1 GB compressed, expanding to several GB of inserts — and it logs almost nothing while
that runs. Budget 15–40 minutes on a first boot.

Confirm it is alive:

```bash
docker stats ace-db ace-server      # ace-db should be burning CPU
./bin/ace sql -e "SELECT table_schema, COUNT(*) FROM information_schema.tables GROUP BY 1"
```

If `ace_world` is gaining tables, it is working.

## The database container keeps restarting

Almost always memory. The import is the peak, and MySQL gets OOM-killed under about
4 GiB.

```bash
docker compose logs ace-db | tail -50
docker info --format '{{.MemTotal}}'
```

Raise Docker Desktop → Settings → Resources → Memory to 8 GiB, then start over:
`./bin/ace destroy && ./bin/ace start`. A partial world import is worth throwing away.

If memory is already generous, lower `ACE_DB_BUFFER_POOL` in `.env` — the buffer pool
is allocated up front, so setting it above what the VM can spare fails at startup.

## `An exception occured while attempting to open ... .dat`

The dat files are missing, in the wrong place, or unreadable.

```bash
ls -lh Dats/
./bin/ace doctor
```

`client_cell_1.dat`, `client_portal.dat` and `client_local_English.dat` must all be in
`Dats/`. `client_highres.dat` is optional and its absence is only a warning.

If they are there and it still fails, check Docker Desktop → Settings → Resources →
File Sharing includes the path this repo lives in. Paths outside the shared list mount
as empty directories.

## `iteration does not match expected end-of-retail version`

A warning, not an error — your dat files are from a different client build than ACE
expects (cell 982, portal 2072, language 994, highres 497). The server runs. It is
worth chasing only if you hit content that behaves oddly.

## The client cannot connect

Work down this list:

1. **Is the server actually listening?** `./bin/ace status` should show `ace-server`
   up, and `Config/Config.js` should exist.
2. **Right address?** `./bin/ace status` prints the LAN IP. It changes on DHCP renewal
   unless you have reserved it.
3. **Both ports?** The client talks to UDP **9000**, the server replies from **9001**.
   Blocking 9001 gives a connection that appears to start and then times out.
4. **macOS firewall.** System Settings → Network → Firewall → Options: `com.docker.backend`
   must be allowed to receive incoming connections.
5. **Internet play:** forward UDP 9000 *and* 9001 on the router to the Mac, and give
   players the public IP. Most home routers will not hairpin, so people inside the
   house should use the LAN IP.
6. **VPN.** An active VPN client on the Mac will happily eat inbound UDP.

Check the port is published:

```bash
docker compose ps          # expect 0.0.0.0:9000-9001->9000-9001/udp
```

## Logged in once, now the account is wrong

`AllowAutoAccountCreation` is on by default, so a typo in the account name creates a
second account rather than rejecting the login. Check with `accountget`, and turn the
setting off in `Config/Config.js` once your accounts exist.

## I pressed Ctrl-C in the console and the server stopped

That is what Ctrl-C does when attached — it signals the server process. Detach with
**Ctrl-P Ctrl-Q** instead. `./bin/ace start` brings it back; nothing is lost, though
an abrupt stop can drop the last few seconds of shard writes.

Use `./bin/ace cmd "<command>"` when you only need to fire one command.

## Port 9000 already in use

```bash
lsof -nP -iUDP:9000
```

Kill whatever holds it, or change ACE's port — note that the port lives in
`Config/Config.js`, not `.env`, because ACE bakes it in during first-run setup:

1. Edit `Server.Network.Port` in `Config/Config.js`.
2. Change the published range in `docker-compose.yml` to match, keeping both ports
   (`N` and `N+1`).
3. `./bin/ace restart`.

## Docker daemon not responding

```
error: the Docker daemon is not responding. Start Docker Desktop and try again.
```

Open Docker Desktop and wait for the whale to settle. With Colima, `colima start`.
If Docker Desktop hangs on startup, its own Troubleshoot → Restart usually clears it.

## `image ... platform mismatch` or extremely slow performance

Both images publish `linux/arm64`, so an Apple Silicon Mac should never be emulating.
If you see a platform warning, something has pinned `linux/amd64` — check for a
`platform:` line in `docker-compose.yml` and for `DOCKER_DEFAULT_PLATFORM` in your
shell environment:

```bash
echo "$DOCKER_DEFAULT_PLATFORM"
docker image inspect acemulator/ace:latest --format '{{.Os}}/{{.Architecture}}'
```

## Everything is slow

- Give Docker more CPUs — ACE spreads landblock ticking across threads.
- Turn on `Server.WorldDatabasePrecaching` in `Config/Config.js` if you can spare
  ~1.7 GB of RAM. It trades a slower boot for a much more responsive world.
- Raise `ACE_DB_BUFFER_POOL` to `1G` or `2G` in `.env`.
- Docker Desktop → Settings → General → VirtioFS, if it is not already selected.
- Do not move the MySQL data back to a bind mount. The named volume is there because
  bind-mounted InnoDB files through the file-sharing layer are dramatically slower.

## The Mac goes to sleep and players drop

Expected. See "Keep it running" in [MAC-SETUP.md](MAC-SETUP.md) — the launchd agent
holds a `caffeinate` power assertion, which prevents sleep on AC power. On battery,
the Mac still sleeps.

## Start completely over

```bash
./bin/ace destroy      # containers + database volume; keeps Dats/ and .env
./bin/ace start
```

Take a backup first if there are characters worth keeping.

## Reading the actual ACE source

```bash
./bin/ace source       # clones ACEmulator/ACE into vendor/
./bin/ace build        # builds acemulator/ace:local from it
```

Then set `ACE_IMAGE=acemulator/ace:local` in `.env` and `./bin/ace restart`.
Building needs no local .NET SDK — it happens inside the build container.

## Still stuck

The ACE community is responsive:

- [Wiki](https://github.com/ACEmulator/ACE/wiki)
- [Discord](https://discord.gg/C2WzhP9)
- [Issues](https://github.com/ACEmulator/ACE/issues)

Bring the tail of `./bin/ace logs`, your macOS and Docker versions, and whether you
are on Apple Silicon.
