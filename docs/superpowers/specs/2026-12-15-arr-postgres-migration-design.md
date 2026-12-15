# Arr apps: move the NFS SQLite databases to Postgres on TrueNAS

## Intent

Sonarr, Radarr, Lidarr and Prowlarr keep their databases as SQLite files under
`/mnt/nas/<app>-config` (NFS). Under write bursts SQLite locking over NFS
stalls: API calls take seconds to minutes and fail with "database is locked",
so the UI spins. Move all four databases to Postgres on TrueNAS, following the
pattern already used by the other cluster apps in `truenas-databases/`, and
keep the existing data.

## Goals

- Four Postgres instances on TrueNAS (one per app), in
  `truenas-databases/`, with the same shape as the existing ones.
- All four apps use Postgres through environment variables in
  `stacks/media/docker-compose.yml`.
- Existing data is preserved: series, movies, artists, albums, tracks,
  indexers, applications, download clients, quality profiles, custom
  formats, import lists, history, blocklist, tags, users, scheduled tasks,
  API keys and other configuration.
- The SQLite-to-Postgres copy is rehearsed on copies before the live
  window.
- All four cut over in one short maintenance window.
- The repository is the source of truth; doco-cd deploys the final state
  and does not double-roll after verification.

## Non-goals

- Moving `/config` files other than the SQLite databases off NFS.
  `config.xml`, `MediaCover` and logs stay in `/mnt/nas/<app>-config`.
- Migrating log database contents (`<app>-log` keeps only new entries).
- Replacing `truenas-databases` with one shared Postgres server.
- A new backup system for Postgres beyond the existing NAS backup regime.

## Anti-goals

- Losing data or changing API keys that Ombi, Swiparr and other callers use.
- Starting the cutover without a verified backup and a tested rollback.
- Letting doco-cd deploy the Postgres env vars before the data is loaded,
  so an app starts against empty databases.
- Cutting over an app whose rehearsal did not pass.

## Constraints

- TrueNAS changes are manual: datasets and the custom app YAML are applied
  from the TrueNAS UI (no docker or sudo access on `10.10.10.60` from our
  tooling). Exact values and commands must be listed for Dan to run.
- Live-system safety per `AGENTS.md`: find the running task and container
  before acting, take backups before writes, and ask before destructive
  operations on the live system.
- Image versions stay as they are: `postgres:18.7` per the existing
  `truenas-databases` file; Sonarr 4.0.20, Radarr 7.0.3, Lidarr 3.1.6,
  Prowlarr 3.1.0. All four versions support Postgres through
  `<APP>__POSTGRES__*` env vars (confirmed in their sources).
- Each app needs two databases, `<app>-main` and `<app>-log`. The apps do
  not create databases. They create the schemas themselves.
- The apps have no SQLite-to-Postgres migration; upstream marks it
  unsupported. On Postgres 15 to 18, default rows inserted by the app
  conflict with a direct data load, so the schema-restore method is used:
  let the app create the schema, dump the schema, drop and recreate the
  database, restore the empty schema, load data only.

## Decided

### Postgres instances

Add to `truenas-databases/docker-compose.yml` and its README port table:

| Service | Port | Dataset | User / password | Databases |
| --- | --- | --- | --- | --- |
| `sonarr-postgres` | `10.10.10.60:5437` | `/mnt/SSD/local/cluster-db/sonarr` | `sonarr` / `sonarr` | `sonarr-main`, `sonarr-log` |
| `radarr-postgres` | `10.10.10.60:5438` | `/mnt/SSD/local/cluster-db/radarr` | `radarr` / `radarr` | `radarr-main`, `radarr-log` |
| `lidarr-postgres` | `10.10.10.60:5439` | `/mnt/SSD/local/cluster-db/lidarr` | `lidarr` / `lidarr` | `lidarr-main`, `lidarr-log` |
| `prowlarr-postgres` | `10.10.10.60:5440` | `/mnt/SSD/local/cluster-db/prowlarr` | `prowlarr` / `prowlarr` | `prowlarr-main`, `prowlarr-log` |

- `POSTGRES_DB` creates `<app>-main`. Create `<app>-log` once with
  `createdb` inside the container.
- Passwords are literal and match the existing repo pattern
  (`ombi/ombi` and so on). Replace nothing else in the file.
- Datasets are created with owner `999:999`, as the README describes.

### App configuration

Add to the four services in `stacks/media/docker-compose.yml`:

```
- SONARR__POSTGRES__HOST=10.10.10.60
- SONARR__POSTGRES__PORT=5437
- SONARR__POSTGRES__USER=sonarr
- SONARR__POSTGRES__PASSWORD=sonarr
- SONARR__POSTGRES__MAINDB=sonarr-main
- SONARR__POSTGRES__LOGDB=sonarr-log
```

Same pattern for `RADARR__*` (5438), `LIDARR__*` (5439) and
`PROWLARR__*` (5440). Keep the existing volumes, healthchecks and labels.

### Rehearsal (no live impact)

For each app, against rehearsal databases in its own Postgres instance:

1. Create `<app>-rehearsal` and `<app>-rehearsal-log`.
2. Take a consistent copy of the live SQLite database with the SQLite
   online backup API (for example Python `sqlite3.Connection.backup`), so
   the rehearsal does not need the app to stop. Open the copy once with
   sqlite3 and run `PRAGMA wal_checkpoint(TRUNCATE);` so pgloader sees all
   frames in the `.db` file.
3. Start a throwaway container of the same app image with a temporary
   `/config` and the Postgres env vars pointing at the rehearsal
   databases. Wait for startup to finish, then stop and remove it. This
   creates both schemas and proves the app accepts the credentials and
   schema creation.
4. Dump the rehearsal main schema (`pg_dump --schema-only`). Save it for
   the cutover.
5. Drop and recreate `<app>-rehearsal`; restore the schema only (empty
   tables).
6. Run pgloader with `--with "quote identifiers" --with "data only"` from
   the copied SQLite main database into `<app>-rehearsal`. Record the
   pgloader image version/digest used.
7. Reset all sequences for tables with an `Id` column using
   `pg_get_serial_sequence`.
8. Compare row counts for all tables between the SQLite copy and
   `<app>-rehearsal`. Compare key counts with the live app API (base
   numbers at scoping time: Sonarr 74 series; Radarr 237 movies; Lidarr
   15 artists; Prowlarr 5 indexers and 3 applications).
9. Drop the rehearsal databases.

### Cutover (one maintenance window, all four apps)

Preparation already done: TrueNAS datasets and Postgres containers running,
both databases per app exist, schema SQL saved for each app's main
database, rehearsal passed for all four.

If one app fails its rehearsal, cut over only the apps that passed and
postpone the failed app. The other three do not wait.

Dan runs the TrueNAS UI steps (datasets, custom app YAML, and confirming
destructive live steps per `AGENTS.md`). The migration steps themselves
(`createdb`, SQLite backup, schema restore, pgloader, sequence reset) run
from cl03 over SSH and Docker, with `stacks/deploy-local.sh media` from the
laptop. Working files live in a temporary directory on cl03.

1. Stop all four apps:
   `docker --context swarm service scale media_sonarr=0` (and the other
   three). Confirm no tasks are running.
2. Backup each `/mnt/nas/<app>-config` database files (`<app>.db*`,
   `logs.db*`) and `config.xml` to
   `/mnt/nas/arr-migration-backups/<date>/<app>/`. Record the task and
   container that were stopped.
3. For each app: copy SQLite files to the working directory, checkpoint
   the copy, then drop and recreate `<app>-main`, restore the saved schema,
   run pgloader data-only, and reset sequences. Leave `<app>-log` empty.
4. Start all four on Postgres: update the four env blocks in
   `stacks/media/docker-compose.yml` in the working tree and run
   `stacks/deploy-local.sh media` (config object naming matches doco-cd).
5. Verify each app:
   - `/api/*/system/status` shows `databaseType: postgreSQL` and the same
     `migrationVersion` as before.
   - Counts match: Sonarr 74 series, Radarr 237 movies, Lidarr 15 artists,
     Prowlarr 5 indexers and 3 applications (re-check against live values
     before stopping).
   - API responses are fast and the UI loads.
   - Logs contain no "database is locked" or Npgsql errors.
   - Wait through at least one RSS sync / scheduled task and a UI change
     (for example, monitor toggle) to confirm writes work.
6. Commit and merge the repo changes. doco-cd will see the same config
   object names and content from the local deploy and must not double-roll.
   Check doco-cd after the next poll.

### Rollback

For one app or all: scale the app(s) to 0, remove the Postgres env vars from
the working tree, deploy. The SQLite files in `/mnt/nas/<app>-config` are
not changed by Sonarr when Postgres is used, so the app returns to its
previous SQLite database. Restore `config.xml` from the backup if needed.
Postgres containers stay running and can be removed from TrueNAS later.

Rollback is a safety net for the cutover and verification window only. Any
write made on Postgres after cutover is lost by a rollback. The backup
files stay on the NAS as an archive after verification; rolling back days
later would discard later writes.

## Builder's calls (made after the design review, not discussed with Dan)

- Passwords: literal `<app>`/`<app>`, matching the existing
  `truenas-databases` file; no 1Password variable.
- One Postgres instance per app, matching the existing one-per-app layout.
- Log database history is not migrated; only the empty log database is
  created.
- Saved schema SQL from the rehearsal is restored at cutover instead of
  running the app during the window, to keep downtime down.
- Media stack deployed with `stacks/deploy-local.sh media` at cutover;
  commit and merge after verification.
- Safety backups go to `/mnt/nas/arr-migration-backups/<date>/<app>/` on the
  NAS.
- Rehearsal takes a consistent copy with the SQLite online backup API, with
  no app pause. Cutover copies the files after the app stops.
- If a rehearsal fails, only apps that passed cut over in the window.
- Rollback covers the cutover and verification window only; the backup
  files stay as an archive later.
- The agent runs all migration steps from cl03 over SSH and Docker and the
  media stack deploy from the laptop; Dan runs the TrueNAS UI steps.

## Left to the builder

- Exact pgloader options/casts needed for each app (verify in rehearsal;
  for example boolean, timestamp and sequence handling).
- The sequence reset query that covers every table with an `Id` column.
- Whether to commit a helper migration script (for example under
  `truenas-databases/`) or keep the scripts temporary.
- Exact TrueNAS UI steps and commands for Dan: create the four datasets,
  apply the updated custom app YAML, create the four `<app>-log`
  databases.
- What to do if one app fails mid-window: roll back all four to SQLite
  first, then investigate from the backups and rehearsal notes.
