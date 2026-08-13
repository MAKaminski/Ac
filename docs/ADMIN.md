# Running the shard

Day-to-day administration once the server is up.

## The console

ACE has an interactive console on the server process.

```bash
./bin/ace console        # attach
                         # Ctrl-P Ctrl-Q to detach
                         # Ctrl-C would SHUT THE SERVER DOWN — don't
```

For a single command without attaching:

```bash
./bin/ace cmd "accountcreate alice hunter2 0"
./bin/ace logs           # the reply shows up here
```

Console commands are typed without a leading `@`. In-game, the same admin commands
take an `@` prefix (`@teleport`, `@ban`). `acecommands` lists everything available,
optionally filtered by access level or search term.

## Accounts

```bash
./bin/ace account <username> <password> [level]
```

Access levels: `0` Player, `1` Advocate, `2` Sentinel, `3` Envoy, `4` Developer,
`5` Admin. `bin/ace account` defaults to 5.

The first account created on a fresh authentication database is promoted to Admin
automatically, regardless of the level asked for — ACE does this whenever no admin
account exists.

Useful console commands:

| | |
| --- | --- |
| `accountcreate <user> <pass> [level]` | Create an account |
| `accountget <user>` | Look one up |
| `set-accountaccess <user> <level>` | Change access level |
| `set-accountpassword <user> <pass>` | Reset a password |
| `ban <user> <duration>` / `unban <user>` | Moderation |
| `banlist` | Who is banned |

### Open registration

`Config/Config.js` → `Server.Accounts.AllowAutoAccountCreation` is `true` by default:
logging in with an unknown name creates that account on the spot. Fine for a private
LAN shard, not fine for anything reachable from the internet. Set it to `false` and
restart before you forward ports.

## Server lifecycle

```bash
./bin/ace status
./bin/ace logs -f
./bin/ace restart
./bin/ace stop           # waits up to 120s for a clean shard flush
```

Always prefer `./bin/ace stop` over killing the container. ACE writes dirty biotas out
on shutdown; cutting it short can lose recent character progress.

From the console, `shutdown` broadcasts a warning and stops after
`Server.ShutdownInterval` seconds (60 by default) — the courteous way to do it with
players online.

## Updating

```bash
./bin/ace update
```

Pulls the latest `acemulator/ace:latest` and recreates the container. ACE applies any
new database migrations itself on startup, and with `AutoUpdateWorldDatabase` on it
also picks up new world database releases.

`latest` is rebuilt from upstream master nightly, so this tracks master rather than
tagged releases. Take a backup first if the shard matters to you.

To pin to a specific build, put a digest in `.env`:

```
ACE_IMAGE=acemulator/ace@sha256:<digest>
```

## World content

`Content/` is mounted into the server and every `.sql` file under it is applied on
startup, recursively, in path sort order — that is
`Offline.AutoApplyWorldCustomizations` in `Config/Config.js`.

This is how you layer custom weenies, landblock instances or quest edits on top of the
stock world database without hand-editing it: drop the SQL in `Content/`, restart, and
it is re-applied after every world database update.

## Mods

`Mods/` is the Harmony mod directory. One subdirectory per mod. See the
[ACE wiki](https://github.com/ACEmulator/ACE/wiki) for what the mod loader expects.

## The databases

```bash
./bin/ace sql                       # root MySQL shell
./bin/ace sql ace_shard             # straight into a database
```

| Database | Holds | Replaceable? |
| --- | --- | --- |
| `ace_auth` | Accounts and passwords | No — back it up |
| `ace_shard` | Characters, items, houses, allegiances | **No — this is the one that matters** |
| `ace_world` | Static world content | Yes, re-downloadable |

Passwords are bcrypt hashes; there is no way to read one back. Reset with
`set-accountpassword` from the console instead.

From a GUI client (TablePlus, Sequel Ace) connect to `127.0.0.1:3306` as
`acedockeruser` with `MYSQL_PASSWORD` from `.env`. Root is restricted to the
container's own socket.

## Backups

```bash
./bin/ace backup                 # ace_auth + ace_shard → backups/
./bin/ace backup --with-world    # include ace_world
./bin/ace restore backups/ace-20260813-040000.sql.gz
```

Dumps are `--single-transaction`, so they are consistent and do not block play.

## Performance

Two settings in `Config/Config.js` are worth revisiting once you know your player count:

- `Server.WorldDatabasePrecaching` — `false` by default. Set `true` to load the world
  database into memory at startup: adds a minute or two to boot and about 1.7 GB of
  RAM, in exchange for a noticeably more responsive world. Worth it if Docker has the
  memory.
- `Server.ServerPerformanceMonitorAutoStart` — `true` enables the `/serverperformance`
  command, which is what to look at when the world feels sluggish.

For the database, raise `ACE_DB_BUFFER_POOL` in `.env` (1G or 2G) if you have given
Docker plenty of memory.
