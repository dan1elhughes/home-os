# Runbook: move the arr app databases from NFS SQLite to Postgres

This is the single document for the work. It contains context, decisions and
every step to run, in order. A performer with no other context can follow it.

## Context

Sonarr, Radarr, Lidarr and Prowlarr keep their SQLite databases on NFS under
`/mnt/nas/<app>-config`. Under write bursts SQLite locking over NFS stalls:
API calls take seconds to minutes, fail with "database is locked", and the
UI spins. All four apps support Postgres natively (env vars
`<APP>__POSTGRES__HOST`, `__PORT`, `__USER`, `__PASSWORD`, `__MAINDB`,
`__LOGDB`). Each app needs two databases: `<app>-main` and `<app>-log`. The
apps do not create databases; they create tables themselves. Upstream has no
SQLite-to-Postgres migration and marks it unsupported. Use the proven
schema-restore method: let the app create the schema on Postgres 18, dump
the schema only, drop and recreate the database, restore the empty schema,
load data only with `pgloader`, then reset sequences.

Goal: move all four databases to Postgres on TrueNAS, keep the data, cut
over all four in one short window, and keep the SQLite files as rollback.

Do **not** commit or push the `stacks/media/docker-compose.yml` change
before the data is loaded. doco-cd polls `master` every 5 minutes and would
restart the apps on empty Postgres databases.

## Prowlarr decision (2026-12-15)

The Prowlarr source database `/mnt/nas/prowlarr-config/prowlarr.db` is
corrupt (`PRAGMA integrity_check` reports malformed trees/indexes on
`Commands`, `History` and `ScheduledTasks`; pgloader fails with 5 errors).
Dan chose a **fresh start** on Postgres for Prowlarr (low priority). So:

- Prowlarr does not use pgloader or the saved schema. Its `prowlarr-main`
  and `prowlarr-log` databases start empty; Prowlarr creates its schema and
  defaults on first start.
- Before cutover, export Prowlarr's indexers and applications via the API
  (Phase 5) and re-add them after start (Phase 7). The Prowlarr API key in
  `config.xml` does not change, so Sonarr, Radarr and Lidarr keep talking to
  it.
- Sonarr, Radarr and Lidarr still use the pgloader path and keep all data.

## Access and conventions

- Repo on the laptop: `/Users/dan/src/github.com/dan1elhughes/home-os`.
  `stacks/deploy-local.sh` uses the `op` CLI (1Password) and the `swarm`
  Docker context. `git` remote is `origin` (`dan1elhughes/home-os`), branch
  `master`.
- Swarm nodes: `cl01`=10.10.10.21 (manager), `cl02`=10.10.10.22,
  `cl03`=10.10.10.23. SSH user `core`, passwordless `sudo` on all three.
  Swarm commands from the laptop use `docker --context swarm ...`.
- TrueNAS: `10.10.10.60` (`meridian`), SSH as `dan`, **no sudo and no docker
  access**. NAS path `/mnt/SSD/local/cluster-db` is only visible on
  TrueNAS. Dan runs the TrueNAS UI steps; the performer does everything
  else.
- Every node sees the NAS cluster export at `/mnt/nas` (from TrueNAS
  `/mnt/SSD/local/cluster`). App configs are `/mnt/nas/<app>-config`, owned
  by 1000:1000.
- Run all phases from an SSH shell on `cl03` (`ssh 10.10.10.23`) unless the
  step says laptop or TrueNAS. `core` is in the `docker` group on cl03.
- Images `postgres:18.7`, `ghcr.io/roxedus/pgloader:latest` and
  `python:3.15-alpine` are pulled on cl03. Pull any missing app image on
  cl03 with `docker pull <image>`.
- Live-system rules from `AGENTS.md`: discover the actual task and
  container before acting, take backups before writes, ask Dan before
  destructive live steps (stopping the four apps and dropping/recreating
  databases in the window).

## App values

| app | image | config dir | sqlite main db | API base (inside container) | Postgres port | databases |
| --- | --- | --- | --- | --- | --- | --- |
| sonarr | `ghcr.io/linuxserver/sonarr:4.0.20` | `/mnt/nas/sonarr-config` | `sonarr.db` | `http://localhost:8989/api/v3` | 5437 | `sonarr-main`, `sonarr-log` |
| radarr | `ghcr.io/linuxserver/radarr:7.0.3` | `/mnt/nas/radarr-config` | `radarr.db` | `http://localhost:7878/api/v3` | 5438 | `radarr-main`, `radarr-log` |
| lidarr | `ghcr.io/linuxserver/lidarr:3.1.6` | `/mnt/nas/lidarr-config` | `lidarr.db` | `http://localhost:8686/api/v1` | 5439 | `lidarr-main`, `lidarr-log` |
| prowlarr | `ghcr.io/linuxserver/prowlarr:3.1.0` | `/mnt/nas/prowlarr-config` | `prowlarr.db` | `http://localhost:9696/api/v1` | 5440 | `prowlarr-main`, `prowlarr-log` |

Postgres host is `10.10.10.60` for all four. User and password equal the
app name (for example `sonarr`/`sonarr`), matching the existing
`truenas-databases` file. Each user is a Postgres superuser (created by
`POSTGRES_USER`), so it can create and drop databases.

Base counts at scoping time (record live values again in Phase 6):
Sonarr 74 series; Radarr 237 movies; Lidarr 15 artists; Prowlarr 5
indexers and 3 applications.

## Phase 1 — repo edits (working tree only; do not commit yet)

Edit these three files in `/Users/dan/src/github.com/dan1elhughes/home-os`.
Leave the changes uncommitted until Phase 9.

1. `truenas-databases/docker-compose.yml`
   - Update the port-map comment at the top to add:
     `sonarr-postgres 5437`, `radarr-postgres 5438`, `lidarr-postgres 5439`,
     `prowlarr-postgres 5440`.
   - Add four services after `ombi-postgres` (same shape as the others):

```yaml
  sonarr-postgres:
    image: postgres:18.7
    restart: unless-stopped
    environment:
      POSTGRES_USER: sonarr
      POSTGRES_PASSWORD: sonarr
      POSTGRES_DB: sonarr-main
    ports:
      - "10.10.10.60:5437:5432"
    volumes:
      - /mnt/SSD/local/cluster-db/sonarr:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonarr -d sonarr-main"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  radarr-postgres:
    image: postgres:18.7
    restart: unless-stopped
    environment:
      POSTGRES_USER: radarr
      POSTGRES_PASSWORD: radarr
      POSTGRES_DB: radarr-main
    ports:
      - "10.10.10.60:5438:5432"
    volumes:
      - /mnt/SSD/local/cluster-db/radarr:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U radarr -d radarr-main"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  lidarr-postgres:
    image: postgres:18.7
    restart: unless-stopped
    environment:
      POSTGRES_USER: lidarr
      POSTGRES_PASSWORD: lidarr
      POSTGRES_DB: lidarr-main
    ports:
      - "10.10.10.60:5439:5432"
    volumes:
      - /mnt/SSD/local/cluster-db/lidarr:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U lidarr -d lidarr-main"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  prowlarr-postgres:
    image: postgres:18.7
    restart: unless-stopped
    environment:
      POSTGRES_USER: prowlarr
      POSTGRES_PASSWORD: prowlarr
      POSTGRES_DB: prowlarr-main
    ports:
      - "10.10.10.60:5440:5432"
    volumes:
      - /mnt/SSD/local/cluster-db/prowlarr:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U prowlarr -d prowlarr-main"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
```

2. `truenas-databases/README.md`
   - Add rows to the images/data table:

```
| `sonarr-postgres` | `postgres:18.7` | `/mnt/SSD/local/cluster-db/sonarr` | 5437 |
| `radarr-postgres` | `postgres:18.7` | `/mnt/SSD/local/cluster-db/radarr` | 5438 |
| `lidarr-postgres` | `postgres:18.7` | `/mnt/SSD/local/cluster-db/lidarr` | 5439 |
| `prowlarr-postgres` | `postgres:18.7` | `/mnt/SSD/local/cluster-db/prowlarr` | 5440 |
```

   - Add a line: each of these needs a second database `<app>-log`
     (`createdb`), and that the four datasets are owner 999:999.

3. `stacks/media/docker-compose.yml`
   - Add these env lines to the `sonarr` service environment list:

```yaml
      - SONARR__POSTGRES__HOST=10.10.10.60
      - SONARR__POSTGRES__PORT=5437
      - SONARR__POSTGRES__USER=sonarr
      - SONARR__POSTGRES__PASSWORD=sonarr
      - SONARR__POSTGRES__MAINDB=sonarr-main
      - SONARR__POSTGRES__LOGDB=sonarr-log
```

   - Same for `radarr` with `RADARR__POSTGRES__*`, port 5438, DBs
     `radarr-main` / `radarr-log`; `lidarr` with `LIDARR__POSTGRES__*`,
     port 5439, `lidarr-main` / `lidarr-log`; `prowlarr` with
     `PROWLARR__POSTGRES__*`, port 5440, `prowlarr-main` / `prowlarr-log`.
   - Check YAML syntax: `docker compose -f stacks/media/docker-compose.yml config >/dev/null`
     may complain about missing `${PUID}` variables; use
     `PUID=1000 PGID=1000 TZ=Europe/London docker compose -f stacks/media/docker-compose.yml config >/dev/null`.
   - Same syntax check for `truenas-databases/docker-compose.yml` (its
     variables are literal; `docker compose -f truenas-databases/docker-compose.yml config >/dev/null`).

## Phase 2 — TrueNAS steps (Dan)

1. Create four leaf datasets under `/mnt/SSD/local/cluster-db`:
   `sonarr`, `radarr`, `lidarr`, `prowlarr`. For each, set the owner to UID
   999 and GID 999 (names `netdata`/`docker`), like the existing leaf
   datasets. Do not mount them anywhere else.
2. Update the databases custom app: TrueNAS UI > Apps > the
   `cluster-databases` custom app (project `ix-cluster-databases-*`) > Edit
   YAML > replace with the updated `truenas-databases/docker-compose.yml`
   from the working tree > Save. Wait until all containers (including the
   four new `*-postgres` ones) are healthy.

## Phase 3 — create databases and check access (performer, on cl03)

Verify all four Postgres are reachable:

```sh
for p in 5437 5438 5439 5440; do
  docker run --rm --network host postgres:18.7 \
    pg_isready -h 10.10.10.60 -p "$p"
done
```

Expected: `accepting connections` four times.

Create the four log databases (main databases were created by the image):

```sh
for spec in sonarr:5437 radarr:5438 lidarr:5439 prowlarr:5440; do
  app=${spec%%:*}; port=${spec##*:}
  docker run --rm --network host postgres:18.7 \
    psql "postgresql://$app:$app@10.10.10.60:$port/postgres" \
    -c "CREATE DATABASE \"$app-log\" OWNER $app;"
done
```

Check the databases exist for each app:

```sh
for spec in sonarr:5437 radarr:5438 lidarr:5439 prowlarr:5440; do
  app=${spec%%:*}; port=${spec##*:}
  docker run --rm --network host postgres:18.7 \
    psql "postgresql://$app:$app@10.10.10.60:$port/postgres" \
    -Atc "SELECT datname FROM pg_database WHERE datname LIKE '$app-%' ORDER BY 1"
done
```

Expected per app: `<app>-log` and `<app>-main`.

## Phase 4 — helper scripts and rehearsal (performer, on cl03)

Create the work and backup directories and helper files:

```sh
sudo mkdir -p /mnt/nas/arr-migration-work
sudo chown 1000:1000 /mnt/nas/arr-migration-work
sudo mkdir -p /mnt/nas/arr-migration-backups
```

Create `/mnt/nas/arr-migration-work/sqlite-backup.py`:

```python
import sqlite3
import sys

app, out = sys.argv[1], sys.argv[2]
src = sqlite3.connect(f"file:/src/{app}.db?mode=ro", uri=True, timeout=10)
dst = sqlite3.connect(f"/work/{out}")
src.backup(dst)
dst.execute("PRAGMA wal_checkpoint(TRUNCATE)")
tables = dst.execute(
    "SELECT count(*) FROM sqlite_master WHERE type='table'"
).fetchone()[0]
print(f"{out}: {tables} tables")
dst.close()
src.close()
```

Create `/mnt/nas/arr-migration-work/reset-sequences.sql`:

```sql
DO $$
DECLARE
  r record;
  seq text;
BEGIN
  FOR r IN
    SELECT table_schema, table_name
    FROM information_schema.columns
    WHERE table_schema = 'public' AND column_name = 'Id'
  LOOP
    seq := pg_get_serial_sequence(format('%I.%I', r.table_schema, r.table_name), 'Id');
    IF seq IS NOT NULL THEN
      EXECUTE format(
        'SELECT setval(%L, COALESCE((SELECT MAX("Id") FROM %I.%I), 0) + 1, false)',
        seq, r.table_schema, r.table_name
      );
    END IF;
  END LOOP;
END
$$;
```

Rehearse each app. The commands below show `sonarr`; repeat for `radarr`
and `lidarr` using the values table (replace the app name, image, config
dir, port, API port/prefix). **Skip Prowlarr**: its source is corrupt and it
starts fresh on Postgres (see "Prowlarr decision"). The rehearsal does not
touch the live apps.

1. Create the rehearsal databases:

```sh
docker run --rm --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/postgres" \
  -c 'CREATE DATABASE "sonarr-rehearsal" OWNER sonarr;' \
  -c 'CREATE DATABASE "sonarr-rehearsal-log" OWNER sonarr;'
```

2. Take a consistent SQLite copy with the online backup API (no app pause):

```sh
docker run --rm \
  -v /mnt/nas/sonarr-config:/src:ro \
  -v /mnt/nas/arr-migration-work:/work \
  python:3.15-alpine python /work/sqlite-backup.py sonarr sonarr-rehearsal.db
```

Expected: `sonarr-rehearsal.db: N tables`.

3. Start a throwaway container of the app image with a temporary `/config`
   and the rehearsal database env vars, wait for `/ping`, then remove it:

```sh
sudo rm -rf /tmp/sonarr-rehearsal-config
sudo mkdir -p /tmp/sonarr-rehearsal-config
docker run -d --name sonarr-rehearsal-init \
  -e PUID=1000 -e PGID=1000 -e TZ=Europe/London \
  -e SONARR__POSTGRES__HOST=10.10.10.60 \
  -e SONARR__POSTGRES__PORT=5437 \
  -e SONARR__POSTGRES__USER=sonarr \
  -e SONARR__POSTGRES__PASSWORD=sonarr \
  -e SONARR__POSTGRES__MAINDB=sonarr-rehearsal \
  -e SONARR__POSTGRES__LOGDB=sonarr-rehearsal-log \
  -v /tmp/sonarr-rehearsal-config:/config \
  ghcr.io/linuxserver/sonarr:4.0.20
for i in $(seq 1 60); do
  docker exec sonarr-rehearsal-init curl -sf -o /dev/null http://localhost:8989/ping && break
  sleep 2
done
docker logs --tail 40 sonarr-rehearsal-init
docker rm -f sonarr-rehearsal-init
sudo rm -rf /tmp/sonarr-rehearsal-config
```

Expected: log reaches normal startup (listening, migrations done). If the
container exits, read its log; the usual cause is wrong credentials or a
missing database.

4. Save the main schema and recreate the empty rehearsal database:

```sh
docker run --rm --network host postgres:18.7 \
  pg_dump --schema-only --no-owner --no-privileges \
  "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-rehearsal" \
  > /mnt/nas/arr-migration-work/sonarr-main-schema.sql

docker run --rm --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/postgres" \
  -c 'DROP DATABASE "sonarr-rehearsal" WITH (FORCE);' \
  -c 'CREATE DATABASE "sonarr-rehearsal" OWNER sonarr;'

docker run --rm -i --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-rehearsal" \
  -v ON_ERROR_STOP=1 \
  < /mnt/nas/arr-migration-work/sonarr-main-schema.sql
```

Expected: the restore prints only `SET` / `DO` / `CREATE` lines and no
error.

5. Load the data with pgloader. Record the image digest
   (`docker image inspect --format '{{index .RepoDigests 0}}' ghcr.io/roxedus/pgloader:latest`)
   in the work notes.

```sh
docker run --rm --network host \
  -v /mnt/nas/arr-migration-work:/work \
  ghcr.io/roxedus/pgloader:latest \
  --with "quote identifiers" --with "data only" \
  /work/sonarr-rehearsal.db \
  "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-rehearsal"
```

Expected: pgloader summary table with every table, rows loaded and no
errors. If any table errors, stop and fix the load options before
continuing (for example `--with "prefetch rows = 100" --with "batch size = 1MB"`,
or inspect the reported conversion).

6. Reset sequences:

```sh
docker run --rm -i --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-rehearsal" \
  -v ON_ERROR_STOP=1 \
  < /mnt/nas/arr-migration-work/reset-sequences.sql
```

Expected: `DO` and no error.

7. Compare every table's row count between the SQLite copy and Postgres:

```sh
docker run --rm --entrypoint python \
  -v /mnt/nas/arr-migration-work:/work python:3.15-alpine -c '
import sqlite3
c = sqlite3.connect("/work/sonarr-rehearsal.db")
rows = c.execute("select name from sqlite_master where type=\"table\" and name not like \"sqlite_%\" order by name").fetchall()
for (t,) in rows:
    print(t + "\t" + str(c.execute("select count(*) from \"" + t + "\"").fetchone()[0]))
' | sort > /mnt/nas/arr-migration-work/sonarr-rehearsal.sqlite-counts

docker run --rm --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-rehearsal" \
  -X -A -t -F "$(printf '\t')" \
  -c "SELECT table_name, (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int FROM information_schema.tables WHERE table_schema='public' ORDER BY table_name" \
  | sort > /mnt/nas/arr-migration-work/sonarr-rehearsal.pg-counts

diff /mnt/nas/arr-migration-work/sonarr-rehearsal.sqlite-counts \
     /mnt/nas/arr-migration-work/sonarr-rehearsal.pg-counts
```

Expected: empty diff. Any difference must be explained before cutover (for
example a table pgloader skipped).

8. Optional sanity check: confirm key row counts match the live app:

```sh
docker run --rm --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-rehearsal" \
  -c 'SELECT (SELECT count(*) FROM "Series") AS series, (SELECT count(*) FROM "Episodes") AS episodes'
```

Compare `Series` to the live Sonarr API series count recorded in Phase 5.

9. Drop the rehearsal databases:

```sh
docker run --rm --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/postgres" \
  -c 'DROP DATABASE "sonarr-rehearsal" WITH (FORCE);' \
  -c 'DROP DATABASE "sonarr-rehearsal-log" WITH (FORCE);'
```

Rehearsal pass criteria: schema created by the app, pgloader load with 0
errors, sequence reset works, table-count diff empty. Do not proceed for an
app that fails; the other apps can still cut over.

Keep `/mnt/nas/arr-migration-work/<app>-main-schema.sql` for the cutover.

## Phase 5 — record pre-cutover state (performer, laptop + node SSH)

Before stopping anything, record for each app: app version, database
type/version, migrationVersion, and the key counts. Save output under
`/mnt/nas/arr-migration-backups/<YYYY-MM-DD>/pre-cutover/`.

For each app, find its node and container:

```sh
docker --context swarm service ps media_sonarr --format '{{.Node}}' | head -1
```

SSH to that node (cl01=10.10.10.21, cl02=10.10.10.22, cl03=10.10.10.23),
then:

```sh
cid=$(docker ps --filter name=media_sonarr --format '{{.ID}}' | head -1)
key=$(grep -o '<ApiKey>[^<]*' /mnt/nas/sonarr-config/config.xml | cut -d'>' -f2)
docker exec "$cid" curl -s -H "X-Api-Key: $key" http://localhost:8989/api/v3/system/status \
  | jq '{version, databaseType, databaseVersion, migrationVersion}'
docker exec "$cid" curl -s -H "X-Api-Key: $key" http://localhost:8989/api/v3/series | jq length
```

Use the values table for the other apps and their count endpoints:
Radarr `/api/v3/movie`, Lidarr `/api/v1/artist`, Prowlarr
`/api/v1/indexer` and `/api/v1/applications`. Save the JSON output and
counts to the pre-cutover directory. Expect `databaseType: sqLite` now.

### Prowlarr export (fresh-start decision)

Before stopping Prowlarr, export its indexers and applications so they can
be re-added after the fresh start. On Prowlarr's node, with `cid` and `key`
as above:

```sh
sudo mkdir -p /mnt/nas/arr-migration-backups/$(date +%F)/prowlarr
docker exec "$cid" curl -s -H "X-Api-Key: $key" http://localhost:9696/api/v1/indexer \
  | sudo tee /mnt/nas/arr-migration-backups/$(date +%F)/prowlarr/indexers.json >/dev/null
docker exec "$cid" curl -s -H "X-Api-Key: $key" http://localhost:9696/api/v1/applications \
  | sudo tee /mnt/nas/arr-migration-backups/$(date +%F)/prowlarr/applications.json >/dev/null
```

Check both files are non-empty JSON arrays with 5 indexers and 3
applications. Do not copy the corrupt `prowlarr.db` into Postgres; the
`prowlarr-main` and `prowlarr-log` databases stay empty.

## Phase 6 — cutover window (performer; backup, load, start)

Prerequisites: Phase 2 done (TrueNAS), Phase 3 done (databases), Phase 4
passed for sonarr, radarr and lidarr (Prowlarr is fresh-start), Phase 5
counts and Prowlarr exports saved. Ask Dan for the go before the destructive
steps in this phase.

1. Stop the four apps from the laptop:

```sh
docker --context swarm service scale \
  media_sonarr=0 media_radarr=0 media_lidarr=0 media_prowlarr=0
```

Confirm no tasks are running:

```sh
for s in sonarr radarr lidarr prowlarr; do
  docker --context swarm service ps "media_$s" --format '{{.Name}} {{.CurrentState}}'
done
```

Record the tasks/containers that were stopped in the work notes.

2. Back up the SQLite files and `config.xml` for all four apps (from cl03):

```sh
DATE=$(date +%F)
for app in sonarr radarr lidarr prowlarr; do
  d="/mnt/nas/arr-migration-backups/$DATE/$app"
  sudo mkdir -p "$d"
  for f in "/mnt/nas/$app-config/$app.db" \
           "/mnt/nas/$app-config/$app.db-wal" \
           "/mnt/nas/$app-config/$app.db-shm" \
           "/mnt/nas/$app-config/logs.db" \
           "/mnt/nas/$app-config/logs.db-wal" \
           "/mnt/nas/$app-config/logs.db-shm" \
           "/mnt/nas/$app-config/config.xml"; do
    [ -e "$f" ] && sudo cp -a "$f" "$d/"
  done
done
```

Expected: each backup dir holds `<app>.db` and `config.xml` (plus any
`-wal`/`-shm`/`logs.db` files). This is the rollback state.

3. For sonarr, radarr and lidarr, make a fresh SQLite copy from the stopped
   files and load it into the real main database. Do the steps for those
   three apps before deploying. Commands for `sonarr`; repeat with the
   values table. **Skip Prowlarr**: leave `prowlarr-main` and `prowlarr-log`
   empty; the app creates its schema and defaults on first start.

```sh
docker run --rm \
  -v /mnt/nas/sonarr-config:/src:ro \
  -v /mnt/nas/arr-migration-work:/work \
  python:3.15-alpine python /work/sqlite-backup.py sonarr sonarr-cutover.db

docker run --rm --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/postgres" \
  -c 'DROP DATABASE IF EXISTS "sonarr-main" WITH (FORCE);' \
  -c 'CREATE DATABASE "sonarr-main" OWNER sonarr;'

docker run --rm -i --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-main" \
  -v ON_ERROR_STOP=1 \
  < /mnt/nas/arr-migration-work/sonarr-main-schema.sql

docker run --rm --network host \
  -v /mnt/nas/arr-migration-work:/work \
  ghcr.io/roxedus/pgloader:latest \
  --with "quote identifiers" --with "data only" \
  /work/sonarr-cutover.db \
  "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-main"

docker run --rm -i --network host postgres:18.7 \
  psql "postgresql://sonarr:sonarr@10.10.10.60:5437/sonarr-main" \
  -v ON_ERROR_STOP=1 \
  < /mnt/nas/arr-migration-work/reset-sequences.sql
```

Repeat for radarr (5438, `radarr-cutover.db`, `radarr-main`) and lidarr
(5439, `lidarr-cutover.db`, `lidarr-main`). For each, confirm pgloader
reports no errors and the diff check from Phase 4 step 7 against the
cutover copy is empty. Leave `<app>-log` empty; the app creates its schema
on start. Do not run this step for Prowlarr (fresh start).

4. Deploy the media stack from the laptop with the working tree (still
   uncommitted edits):

```sh
cd /Users/dan/src/github.com/dan1elhughes/home-os/stacks
./deploy-local.sh media
```

Confirm the four services update and start:

```sh
docker --context swarm service ps media_sonarr media_radarr media_lidarr media_prowlarr
```

Expected: `Running` (health checks pass after ~30 s).

## Phase 7 — verification (performer; plus a UI check by Dan)

For each app, on its node (as in Phase 5):

```sh
cid=$(docker ps --filter name=media_sonarr --format '{{.ID}}' | head -1)
key=$(grep -o '<ApiKey>[^<]*' /mnt/nas/sonarr-config/config.xml | cut -d'>' -f2)
docker exec "$cid" curl -sS -o /dev/null -w '%{time_total}\n' \
  -H "X-Api-Key: $key" http://localhost:8989/api/v3/series
docker exec "$cid" curl -s -H "X-Api-Key: $key" http://localhost:8989/api/v3/system/status \
  | jq '{version, databaseType, databaseVersion, migrationVersion}'
docker exec "$cid" curl -s -H "X-Api-Key: $key" http://localhost:8989/api/v3/series | jq length
```

Pass criteria for each app:
- `databaseType: postgreSQL`.
- `version` and `migrationVersion` equal the Phase 5 values.
- Key counts equal the Phase 5 values: Sonarr series, Radarr movies,
  Lidarr artists. Prowlarr starts fresh: verify `databaseType: postgreSQL`,
  same `version`/`migrationVersion` as Phase 5, fast API and no errors.
  Re-add Prowlarr's applications from the Phase 5 `applications.json`
  (remove `id`, set `id: 0`, POST each to `/api/v1/applications`; if a POST
  fails, add it in the Prowlarr UI from the JSON values), then confirm
  `/api/v1/applications` returns 3. Prowlarr indexers are added by Dan in
  Phase 11.
- A `/series`, `/movie`, `/artist` or `/indexer` request returns in under
  1 second (was 14 to 40 seconds before).
- Service logs since startup have no "database is locked" and no Npgsql
  errors:
  `docker --context swarm service logs --since 15m media_sonarr | grep -iE 'locked|npgsql|error'`
  (startup migration lines are expected and fine).
- A write works: trigger a harmless scheduled command or wait for the next
  scheduled task. From the UI (System > Tasks) or API
  `POST /api/v3/command` with `{"name":"RssSync"}` (check the command list
  first; use the app's own versioned path), then confirm it reaches
  `completed` with `result: successful`. Make a UI change and undo it (Dan
  or performer).
- Dan loads each UI at `https://sonarr.danhughes.dev`,
  `https://radarr.danhughes.dev`, `https://lidarr.danhughes.dev`,
  `https://prowlarr.danhughes.dev`; pages load fast and settings open.

Monitor for 10 to 15 minutes and re-check logs and one API timing. Only
then continue.

## Phase 8 — commit, merge, doco-cd check (performer, laptop)

```sh
cd /Users/dan/src/github.com/dan1elhughes/home-os
git add truenas-databases/docker-compose.yml truenas-databases/README.md \
        stacks/media/docker-compose.yml docs/superpowers/specs/2026-12-15-arr-postgres-migration.md
git commit -m "Move arr app databases to Postgres on TrueNAS"
git push origin master
```

Wait for the next doco-cd poll (5 minutes). Check:

```sh
docker --context swarm service ps doco-cd_doco-cd
docker --context swarm service logs --since 10m doco-cd_doco-cd | tail -50
docker --context swarm service ps media_sonarr media_radarr media_lidarr media_prowlarr
```

Expected: doco-cd applies the `media` stack with no error; the four apps
keep the same running tasks (no double roll because the local deploy
created the same config object names/content). Re-check the API status and
counts one more time.

## Phase 9 — rollback (only if verification fails)

Use this for all cut-over apps. Postgres writes made after cutover are
lost; the SQLite files from before the window are the rollback state.

From the laptop:
1. `docker --context swarm service scale media_sonarr=0 media_radarr=0 media_lidarr=0 media_prowlarr=0`
2. Revert `stacks/media/docker-compose.yml` to the version without the
   `*__POSTGRES__*` env vars (if not committed, edit the file back; if
   committed, `git revert` the commit or restore from before).
3. If `config.xml` changed since the backup, restore it from
   `/mnt/nas/arr-migration-backups/$DATE/<app>/config.xml`.
4. From the laptop `stacks/`: `./deploy-local.sh media`.
5. Verify the apps start on SQLite (`databaseType: sqLite`, Phase 5 counts).
   Leave the Postgres containers running for a later retry.

## Phase 10 — cleanup and notes

1. Drop the rehearsal databases (if any remain) and remove the work
   directory:

```sh
for spec in sonarr:5437 radarr:5438 lidarr:5439 prowlarr:5440; do
  app=${spec%%:*}; port=${spec##*:}
  docker run --rm --network host postgres:18.7 \
    psql "postgresql://$app:$app@10.10.10.60:$port/postgres" \
    -c "DROP DATABASE IF EXISTS \"$app-rehearsal\" WITH (FORCE);" \
    -c "DROP DATABASE IF EXISTS \"$app-rehearsal-log\" WITH (FORCE);"
done
sudo rm -rf /mnt/nas/arr-migration-work
```

2. Keep `/mnt/nas/arr-migration-backups/$DATE/` as the archive (it holds
   API keys; never commit it). The SQLite files stay in
   `/mnt/nas/<app>-config` and are no longer used by the apps.
3. Note in the handoff: Postgres backups are not made by the apps. The
   TrueNAS backup regime covers `/mnt/SSD/local/cluster-db`, as for the
   other database datasets. If stronger point-in-time backups are wanted,
   add `pg_dump` jobs later.

## Phase 11 — Dan: re-add the Prowlarr indexers

Prowlarr started fresh on Postgres with its applications re-added. Dan adds
the five public torrent indexers again in the Prowlarr UI. This is low
priority and can happen after the migration is verified and committed.

Open `https://prowlarr.danhughes.dev` → **Indexers** → **Add Indexer**.
Search for each indexer name, select it, keep the default settings, set
**Priority** to `25` and **Sync Profile** to `Standard` (or the default
Application/Standard profile), and save. All five are **Torrent**,
**Public**.

| Indexer | Protocol | Privacy | Priority | Sync Profile | Categories |
| --- | --- | --- | --- | --- | --- |
| EZTV | torrent | Public | 25 | Standard | TV |
| LimeTorrents | torrent | Public | 25 | Standard | Console, Movies, Audio, PC, TV, Books, Other |
| The Pirate Bay | torrent | Public | 25 | Standard | Console, Movies, Audio, PC, TV, XXX, Books, Other |
| TheRARBG | torrent | Public | 25 | Standard | Movies, Audio, PC, TV, XXX, Books, Other |
| YTS | torrent | Public | 25 | Standard | Movies |

Original values (from the old SQLite database, added Jan 2 2025) are also
in `/mnt/nas/arr-migration-backups/<date>/prowlarr/indexers.json`.

After adding all five, click **Sync App Indexers** in Prowlarr, or wait for
the app sync. Then check:
- Prowlarr Indexers shows 5 indexers, all enabled (for example
  `/api/v1/indexer | jq length` returns 5 on Prowlarr's node).
- Sonarr, Radarr and Lidarr show their Prowlarr indexers again
  (`/api/v3/indexer` on Sonarr and Radarr, `/api/v1/indexer` on Lidarr).
- Test one indexer search in Prowlarr.

## Execution log — Phase 1

- UTC time: 2026-12-15T21:39:18Z.
- Files changed in the working tree (uncommitted, as the runbook requires):
  - `truenas-databases/docker-compose.yml`: port-map comment now lists
    `sonarr-postgres 5437`, `radarr-postgres 5438`, `lidarr-postgres 5439`,
    `prowlarr-postgres 5440`; added the four `*-postgres` services after
    `ombi-postgres` with the exact values from Phase 1.
  - `truenas-databases/README.md`: added the four rows to the images/data
    table and a note that each needs a `<app>-log` database (`createdb`) and
    that the four new datasets are owner `999:999`.
  - `stacks/media/docker-compose.yml`: added the six
    `<APP>__POSTGRES__*` env lines to each of `sonarr`, `radarr`, `lidarr` and
    `prowlarr` with ports 5437-5440 and the matching users, passwords and
    `-main`/`-log` databases.
- Validation commands and result:
  - `PUID=1000 PGID=1000 TZ=Europe/London docker compose -f stacks/media/docker-compose.yml config >/dev/null`
    exited 0 (`media config OK`). It printed the expected warnings that
    `deploy.labels` are only applied to Swarm services (pre-existing labels
    for all services in that file).
  - `docker compose -f truenas-databases/docker-compose.yml config >/dev/null`
    exited 0 (`truenas-databases config OK`) with no warnings.
  - Rendered output check confirmed the four new services publish
    5437/5438/5439/5440 and the media stack renders all 24
    `*__POSTGRES__*` env values with the correct hosts, ports and DB names.
- Discoveries / deviations: none. The `git status --short` after validation
  listed only the three Phase 1 files (107 insertions total). The three files
  stay uncommitted until Phase 9 per the runbook (not staged in this commit).

## Execution log — Phase 3

- UTC time: 2026-12-15T21:46:49Z (performer, SSH on cl03, 10.10.10.23).
- Reachability check (exact command from Phase 3):

  ```text
  10.10.10.60:5437 - accepting connections
  10.10.10.60:5438 - accepting connections
  10.10.10.60:5439 - accepting connections
  10.10.10.60:5440 - accepting connections
  ```

- Log database creation (exact command from Phase 3): four `CREATE DATABASE`
  results, one per app (sonarr, radarr, lidarr, prowlarr).
- Database existence check (`SELECT datname FROM pg_database WHERE datname LIKE
  '$app-%' ORDER BY 1`), results per app:

  ```text
  == sonarr (5437) ==
  sonarr-log
  sonarr-main
  == radarr (5438) ==
  radarr-log
  radarr-main
  == lidarr (5439) ==
  lidarr-log
  lidarr-main
  == prowlarr (5440) ==
  prowlarr-log
  prowlarr-main
  ```

- Validation: passed. Each app has `<app>-log` and `<app>-main`, and all four
  Postgres ports accept connections.
- Discoveries / deviations: none. The Phase 1 working-tree edits stayed
  uncommitted; this commit changes only the runbook file.

## Execution log — Phase 4

- UTC time: 2026-12-15T21:57:37Z (performer, SSH on cl03, 10.10.10.23).
- Helper setup: created `/mnt/nas/arr-migration-work` (owner `1000:1000`) and
  `/mnt/nas/arr-migration-backups`; wrote `sqlite-backup.py` and
  `reset-sequences.sql` exactly as in Phase 4.
- pgloader image digest:
  `ghcr.io/roxedus/pgloader@sha256:1a7a86ad56623c00ee714ee4969913ed5c6f59ac9785073e2ffd1bea9cc54d31`.
- Sonarr (port 5437, `ghcr.io/linuxserver/sonarr:4.0.20`): **PASS**.
  - SQLite copy: `sonarr-rehearsal.db: 39 tables` (38 user tables plus
    `sqlite_sequence`).
  - Throwaway container reached `/ping` on port 8989 and created the schema
    (migrations completed). Schema dump: `sonarr-main-schema.sql` (2273
    lines); schema restore exited 0 with no errors or warnings.
  - pgloader default command: 0 errors, 29309 rows, 30.1 MB, 1.410s. It
    printed only type-conversion warnings (`bigint`/`bigserial` to
    `integer`, `bigint` to `boolean`, `text` to `varchar`). No pgloader
    adjustment was needed.
  - Reset sequences: `DO`, exit 0. Row-count diff: empty (38 tables on both
    sides). Sanity count: Series 74, Episodes 4697. Rehearsal databases
    dropped.
- Radarr (port 5438, `ghcr.io/linuxserver/radarr:7.0.3`): **PASS**.
  - SQLite copy: `radarr-rehearsal.db: 42 tables` (41 user tables).
  - Throwaway container reached `/ping` on port 7878 and created the schema
    (migrations completed). Schema dump: `radarr-main-schema.sql` (1904
    lines); schema restore exited 0 with no errors or warnings.
  - pgloader default command: 0 errors, 30629 rows, 22.1 MB, 1.579s. It
    printed only type-conversion warnings. No pgloader adjustment was
    needed.
  - Reset sequences: `DO`, exit 0. Row-count diff: empty (41 tables on both
    sides). Sanity count: Movies 237, MovieFiles 227. Rehearsal databases
    dropped.
- Lidarr (port 5439, `ghcr.io/linuxserver/lidarr:3.1.6`): **PASS** with one
  transient retry.
  - Deviation: the first `sqlite-backup.py` attempt exited 1 with
    `sqlite3.OperationalError: locking protocol` and left a 0-byte
    `lidarr-rehearsal.db` in `/work`. Removed the 0-byte file and ran the
    exact same command again. The retry printed
    `lidarr-rehearsal.db: 41 tables` (40 user tables). No command change was
    needed.
  - Throwaway container reached `/ping` on port 8686 and created the schema
    (migrations completed). Schema dump: `lidarr-main-schema.sql` (2389
    lines); schema restore exited 0 with no errors or warnings.
  - pgloader default command: 0 errors, 9513 rows, 3.4 MB, 1.463s. It
    printed only type-conversion warnings. No pgloader adjustment was
    needed.
  - Reset sequences: `DO`, exit 0. Row-count diff: empty (40 tables on both
    sides). Sanity count: Artists 15, Albums 147. Rehearsal databases
    dropped.
- Prowlarr (port 5440, `ghcr.io/linuxserver/prowlarr:3.1.0`): **FAIL**.
  - SQLite copy: `prowlarr-rehearsal.db: 21 tables` (20 user tables).
  - Throwaway container reached `/ping` on port 9696 and created the schema
    (migrations completed). Schema dump: `prowlarr-main-schema.sql` (857
    lines); schema restore exited 0 with no errors or warnings.
  - pgloader default command failed with 5 errors and exit code 0:
    - `Commands`: `CORRUPT: database disk image is malformed`, then
      duplicate key `PK_Commands` for Id 50952 (0 rows committed).
    - `History`: `CORRUPT: database disk image is malformed`; 22330 of
      285915 rows committed before the error.
    - `ScheduledTasks`: `junk in string "2025-07-02 20:16:20.5456616Z"`
      and `The value NIL is not of type NUMBER` (0 rows committed).
    - Summary: 5 errors, 22404 rows; partial Postgres counts in the
      rehearsal database were Commands 0, History 22330, ScheduledTasks 0,
      Indexers 5, Applications 3.
  - Root cause: the live `/mnt/nas/prowlarr-config/prowlarr.db` is already
    corrupt, not a pgloader option or cast problem. Its SHA-256
    (`943c1439d2cc7fa9b364a7ce650450f18d622a9569107c616d67753a2461db88`)
    equals the copy on TrueNAS and the cl03 copy. `PRAGMA integrity_check`
    reports `Tree 14 page 42 cell 8: Rowid 50960 out of order`, wrong entry
    counts for indexes `IX_ScheduledTasks_TypeName`, `IX_History_Date` and
    `IX_History_DownloadId`, and `NUMERIC value in ScheduledTasks.TypeName`.
    Direct reads fail with `database disk image is malformed` on `Commands`
    and during a full column scan of `History`. `ScheduledTasks` contains
    damaged rows (for example TypeName is integer `1`..`5` and Interval
    holds timestamp text). A diagnostic `.recover` run on a throwaway
    temporary copy gave `Commands` 276, `History` 285904,
    `ScheduledTasks` 5 (with damaged values), `Indexers` 5 and
    `Applications` 3; it was not used for the load.
  - No pgloader cast or option was added because a cast would hide data
    damage. Reset-sequences (step 6), row-count diff (step 7) and sanity
    count (step 8) were not run after the failed load. Rehearsal databases
    were dropped. Prowlarr must not proceed to cutover until the source data
    is repaired or a recovery decision is made.
- Cleanup and safety: all throwaway rehearsal containers and temp configs
  were removed; all four `<app>-rehearsal` and `<app>-rehearsal-log`
  databases were dropped. The real `<app>-main` and `<app>-log` databases,
  the live apps, and the uncommitted Phase 1 working-tree files were not
  changed. The work directory holds the helper scripts, the four rehearsal
  SQLite copies and the four `<app>-main-schema.sql` files. This commit
  changes only the runbook file.

## Execution log — Phase 5

- UTC time: 2026-12-15T22:02:35Z (performer, laptop for `docker --context
  swarm` and node SSH).
- Node and container placement (from `docker --context swarm service ps
  media_<app>`): sonarr on cl03 (`10.10.10.23`), radarr on cl02
  (`10.10.10.22`), lidarr and prowlarr on cl01 (`10.10.10.21`). Containers
  were discovered on each node with `docker ps --filter name=media_<app>`.
- Backup directory: `/mnt/nas/arr-migration-backups/2026-12-15/pre-cutover/`.
- Recorded status and counts per app (all four reported `databaseType:
  sqLite`, as expected):

  ```text
  sonarr   version 4.0.20.3014   databaseType sqLite  databaseVersion 3.54.1  migrationVersion 217  startTime 2026-12-15T01:09:17Z  series 74
  radarr   version 7.0.3.10918   databaseType sqLite  databaseVersion 3.53.4  migrationVersion 243  startTime 2026-12-15T01:51:48Z  movies 237
  lidarr   version 3.1.6.5079    databaseType sqLite  databaseVersion 3.53.4  migrationVersion 81   startTime 2026-12-13T06:18:03Z  artists 15
  prowlarr version 3.1.0.5799    databaseType sqLite  databaseVersion 3.53.4  migrationVersion 44   startTime 2026-12-13T06:18:05Z  indexers 5, applications 3
  ```

  Live counts equal the scoping base values (Sonarr 74, Radarr 237, Lidarr
  15, Prowlarr 5/3). These are the Phase 7 equality references for Sonarr,
  Radarr and Lidarr; Prowlarr starts fresh.
- Files written under `pre-cutover/`: `sonarr-status.json`,
  `sonarr-counts.txt`, `radarr-status.json`, `radarr-counts.txt`,
  `lidarr-status.json`, `lidarr-counts.txt`, `prowlarr-status.json`,
  `prowlarr-counts.txt`. Each status JSON holds `version`, `databaseType`,
  `databaseVersion`, `migrationVersion` and `startTime`.
- Prowlarr export: `/mnt/nas/arr-migration-backups/2026-12-15/prowlarr/`
  holds `indexers.json` (53695 bytes) and `applications.json` (61458 bytes).
  Both `jq -e 'type == "array"'` checks exited 0; `jq length` returned 5 for
  indexers and 3 for applications.
- Discoveries / deviations: none. No app was stopped, scaled, restarted or
  modified; the databases and the Phase 1 working-tree files were not
  changed. This commit changes only the runbook file.

## Execution log — Phase 6

- UTC time: window started at 2026-12-15T22:03:34Z and ended at
  2026-12-15T22:08:12Z (performer; laptop for swarm/deploy, SSH on cl03 for
  backup and load).
- Stop confirmations:
  - Tasks running before the scale to 0:
    `media_sonarr.1` on cl03 (Running 21 hours), `media_radarr.1` on cl02
    (Running 20 hours), `media_lidarr.1` on cl01 (Running 2 days),
    `media_prowlarr.1` on cl01 (Running 2 days).
  - `docker --context swarm service scale media_sonarr=0 media_radarr=0
    media_lidarr=0 media_prowlarr=0` converged all four services to 0.
  - `docker --context swarm service ps media_<app> --format '{{.Name}}
    {{.CurrentState}}'` printed no rows for any of the four apps.
- Backups under `/mnt/nas/arr-migration-backups/2026-12-15/` (each directory
  has `<app>.db` and `config.xml` as required):
  - `sonarr/`: `config.xml` (641 B), `logs.db` (1806336 B), `logs.db-shm`
    (32768 B), `logs.db-wal` (24752 B), `sonarr.db` (35258368 B),
    `sonarr.db-shm` (32768 B), `sonarr.db-wal` (1371992 B).
  - `radarr/`: `config.xml` (643 B), `logs.db` (2129920 B), `logs.db-shm`
    (32768 B), `logs.db-wal` (24752 B), `radarr.db` (25202688 B). No
    `radarr.db-wal` / `radarr.db-shm` existed in the config dir.
  - `lidarr/`: `config.xml` (643 B), `lidarr.db` (4911104 B), `logs.db`
    (405504 B), `logs.db-shm` (32768 B), `logs.db-wal` (24752 B). No
    `lidarr.db-wal` / `lidarr.db-shm` existed in the config dir.
  - `prowlarr/`: `applications.json` (61458 B), `config.xml` (645 B),
    `indexers.json` (53695 B), `logs.db` (73981952 B), `logs.db-shm`
    (32768 B), `logs.db-wal` (24752 B), `prowlarr.db` (123076608 B).
- Load results (sonarr, radarr, lidarr; Prowlarr skipped, `prowlarr-main` and
  `prowlarr-log` each still have 0 public tables):
  - Sonarr (5437, `sonarr-main`): cutover copy `sonarr-cutover.db: 39 tables`;
    schema restore exit 0 with no errors/warnings; pgloader exit 0, 0 errors,
    29307 rows, 30.1 MB, 1.554s; reset sequences `DO`; row-count diff empty
    (38 tables on both sides). Sanity counts: Series 74, Episodes 4697.
  - Radarr (5438, `radarr-main`): cutover copy `radarr-cutover.db: 42 tables`
    (integrity_check `ok`); schema restore exit 0 with no errors/warnings;
    pgloader exit 0, 0 errors, 30629 rows, 22.1 MB, 1.590s; reset sequences
    `DO`; row-count diff empty (41 tables on both sides). Sanity counts:
    Movies 237, MovieFiles 227.
  - Lidarr (5439, `lidarr-main`): cutover copy `lidarr-cutover.db: 41 tables`
    (integrity_check `ok`); schema restore exit 0 with no errors/warnings;
    pgloader exit 0, 0 errors, 9514 rows, 3.4 MB, 1.027s; reset sequences
    `DO`; row-count diff empty (40 tables on both sides). Sanity counts:
    Artists 15, Albums 147.
- Deviation (sqlite copy for Radarr and Lidarr only): the exact
  `sqlite-backup.py` command against `/mnt/nas/<app>-config:/src:ro` failed
  with `sqlite3.OperationalError: unable to open database file`. The stopped
  databases are WAL mode, and after app stop no `-shm` file exists; a
  read-only NFS mount cannot create the `-shm` file. The DB files were copied
  to `/mnt/nas/arr-migration-work/<app>-src/<app>.db`, `PRAGMA
  integrity_check` returned `ok` for both, and the same
  `sqlite-backup.py` command was run with that staged directory mounted rw
  as `/src`. Sonarr used the original read-only mount because its `-wal`/`-shm`
  files existed. No Phase 6 command text was changed.
- Deploy: `cd stacks && ./deploy-local.sh media` exited 0 with all four
  `media_*` services converged; the uncommitted Phase 1 working-tree edits
  (`stacks/media/docker-compose.yml`, `truenas-databases/docker-compose.yml`,
  `truenas-databases/README.md`) were deployed. Service states after ~55 s
  (all `Running`, no errors):
  - `media_sonarr.1` on cl01 (`Running 55 seconds ago`), 1/1 replica.
  - `media_radarr.1` on cl03 (`Running 54 seconds ago`), 1/1 replica.
  - `media_lidarr.1` on cl01 (`Running 55 seconds ago`), 1/1 replica.
  - `media_prowlarr.1` on cl01 (`Running 56 seconds ago`), 1/1 replica.
- Phase 7 verification was not run (left for the next performer). The Phase 1
  working-tree files were not committed; this commit changes only the runbook
  file.

## Execution log — Phase 7

- UTC time: first checks started at 2026-12-15T22:09:10Z; monitor re-checks
  ended at 2026-12-15T22:14:19Z. Monitor time: about 5 minutes.
- Nodes and containers (from `docker --context swarm service ps
  media_<app>`): sonarr on cl01 (`10.10.10.21`, container `23ba9122a740`),
  radarr on cl03 (`10.10.10.23`, container `13072075ed41`), lidarr on cl01
  (container `e2c980b6c795`), prowlarr on cl01 (container `888487803a12`).
  All four tasks were `Running`.
- API checks (first run):

  ```text
  sonarr   version 4.0.20.3014  databaseType postgreSQL  databaseVersion 18.7  migrationVersion 217  series 74  timing 0.399083s
  radarr   version 7.0.3.10918  databaseType postgreSQL  databaseVersion 18.7  migrationVersion 243  movies 237  timing 0.332819s
  lidarr   version 3.1.6.5079   databaseType postgreSQL  databaseVersion 18.7  migrationVersion 81   artists 15  timing 0.359218s
  prowlarr version 3.1.0.5799   databaseType postgreSQL  databaseVersion 18.7  migrationVersion 44   indexers 0, applications 0  timing 0.044010s
  ```

  Version and migrationVersion equal the Phase 5 values for all four apps.
  The counts equal the Phase 5 values for sonarr, radarr and lidarr. Prowlarr
  started fresh with no indexers and no applications. All timings are below
  1 second.
- Log check (`docker --context swarm service logs --since 20m media_<app>`
  filtered for `database is locked` and `npgsql`): 0 matches for
  `database is locked` and 0 matches for `npgsql` for all four apps. Radarr
  and Lidarr had warnings, as expected, about HTTP 404 from Prowlarr
  `/api?t=caps` for their old indexer IDs; Prowlarr has no indexers until
  Phase 11.
- Prowlarr application re-add: the Phase 5 export masked `apiKey` as
  `********`. The payload for each application used the real API key from
  `/mnt/nas/<app>-config/config.xml`, with `id` removed. `POST
  /api/v1/applications` returned HTTP 201 for each application:
  Lidarr (id 1), Radarr (id 2), Sonarr (id 3). `/api/v1/applications | jq
  length` returns 3. Indexers were not re-added (`/api/v1/indexer | jq
  length` returns 0, for Phase 11).
- Write checks:
  - Sonarr `POST /api/v3/command {"name":"RssSync"}` (id 1366404): status
    `completed`, result `successful` (Reports found: 0, Reports grabbed: 0).
  - Radarr `POST /api/v3/command {"name":"RssSync"}` (id 1319263): status
    `completed`, result `successful`.
  - Lidarr `POST /api/v1/command {"name":"RssSync"}` (id 1326254): status
    `completed`, result `successful`.
  - Prowlarr `POST /api/v1/command {"name":"RssSync"}` returned HTTP 500
    (`System.InvalidOperationException: Sequence contains no matching
    element`): `RssSync` is not a Prowlarr command name. No indexer, app or
    database state changed. The retry used the harmless command
    `POST /api/v1/command {"name":"CheckHealth"}` (id 1): status `completed`,
    duration `00:00:00.5605375`. This is a command-name deviation, not a
    database error.
- Monitor re-check (about 5 minutes after first checks): timings were sonarr
  `0.230489s` (series 74), radarr `0.151715s` (movies 237), lidarr
  `0.131773s` (artists 15), prowlarr `0.007973s` (applications 3). Log check
  again had 0 `database is locked` and 0 `npgsql` matches for all four apps.
  All four tasks were `Running`.
- Result: **PASS** for sonarr, radarr and lidarr. **PASS** for prowlarr
  (fresh-start criteria and 3 applications restored). Dan's UI check at
  `https://<app>.danhughes.dev` is still required.
- Deviations: Prowlarr `RssSync` is not a valid command name (HTTP 500, see
  above; used `CheckHealth`). The HTTP 404 caps warnings in Sonarr, Radarr
  and Lidarr continue until Phase 11 adds the indexers and the indexer sync
  runs. The Phase 1 working-tree files were not committed; this commit
  changes only the runbook file.

## Execution log — Phase 8

- UTC time: started 2026-12-15T22:15:13Z; doco-cd poll check ended at
  2026-12-15T22:19:10Z (performer, laptop).
- Working-tree check: `git status --short` listed only
  `stacks/media/docker-compose.yml`, `truenas-databases/README.md` and
  `truenas-databases/docker-compose.yml` (107 insertions). The runbook file had
  no uncommitted changes, so it was not changed in the deployment commit.
- Commit and push:
  - Commit `99f428264123b9edd7879e22e77303979007537d`
    (`99f4282 Move arr app databases to Postgres on TrueNAS`, 3 files changed,
    107 insertions). The runbook file was added to the `git add` command but
    had no diff, so it was not part of this commit.
  - `git push origin master` result: `435198b..99f4282 master -> master`
    (pushed the earlier local runbook commits too).
- Task IDs before the doco-cd poll
  (`docker --context swarm service ps media_sonarr media_radarr media_lidarr
  media_prowlarr --format '{{.Name}} {{.ID}} {{.CurrentState}}'`):

  ```text
  media_lidarr.1   vjny7dbz6r81  Running
  media_prowlarr.1 b6sf216nebnt  Running
  media_radarr.1   l645ywimqhdr  Running
  media_sonarr.1   uu1p174quc9o  Running
  ```

- doco-cd state before the poll: `doco-cd_doco-cd.1` (`1vgqqgle2ocf`) was
  `Running` on cl03 since 2 hours. The previous poll at 22:17:19Z was the first
  after the push:
  - `revision`: `99f428264123b9edd7879e22e77303979007537d`
  - `changes detected, proceeding with deployment` for `stacks/media`,
    `compose_config: true`, `mismatch_services: null`
  - `deploying swarm stack` at 22:17:22Z; `job completed successfully` at
    22:18:12Z (`elapsed_time: 52.488s`), `next_run: 2026-12-15T22:23:12Z`.
  - `docker --context swarm service logs --since 10m doco-cd_doco-cd | tail -50`
    ended with these lines (condensed to the key fields):

  ```text
  22:17:19Z polling repository job_id=01a27bc8-13b4-740b-a085-8956c6647895
  22:17:21Z resolved and published repository content revision=99f428264123b9edd7879e22e77303979007537d
  22:17:21Z changes detected stack=media compose_config=true
  22:17:22Z deploying swarm stack reference=refs/heads/master revision=99f428264123b9edd7879e22e77303979007537d
  22:17:27Z..22:18:07Z deployment in progress phase=deploying swarm stack
  22:18:12Z job completed successfully elapsed_time=52.488s next_run=2026-12-15T22:23:12Z
  ```

  No errors were logged. (The 22:06Z poll, before the push, also deployed
  `media` at revision `435198b` because the apps were scaled to 0 in Phase 6;
  that was before this phase.)
- Double roll: **yes**. doco-cd reported `compose_config: true` (it compared
  revision `435198b` from its last deployment with `99f4282`; the laptop
  `deploy-local.sh` config was not in its state), so it redeployed `media` and
  replaced all four tasks. Task IDs after the poll and API checks:

  ```text
  media_lidarr.1   a95rm29qtn7p  Running 35 seconds ago  cl01
  media_prowlarr.1 smxlprl9eqy8  Running 34 seconds ago  cl01
  media_radarr.1   1jcjkmohrttu  Running 33 seconds ago  cl03
  media_sonarr.1   1sc0s0negxvs  Running 32 seconds ago  cl01
  ```

  All four task IDs changed from the before values. No app task is in a
  failed or rejected state.
- Post-poll API status and count checks (per app on its node, after the
  redeploy; container IDs discovered with `docker ps`):

  ```text
  sonarr   container 03d926f5ec9b  version 4.0.20.3014  databaseType postgreSQL  databaseVersion 18.7  migrationVersion 217  series 74
  radarr   container 4539f8202890  version 7.0.3.10918  databaseType postgreSQL  databaseVersion 18.7  migrationVersion 243  movies 237
  lidarr   container c9d450341842  version 3.1.6.5079   databaseType postgreSQL  databaseVersion 18.7  migrationVersion 81   artists 15
  prowlarr container 5e7364e05521  version 3.1.0.5799   databaseType postgreSQL  databaseVersion 18.7  migrationVersion 44   applications 3, indexers 0
  ```

  Versions, migration versions and counts equal the Phase 5/7 values for all
  four apps. Prowlarr still has 3 applications and 0 indexers; indexers were
  not re-added (Phase 11, Dan).
- Discoveries / deviations: the expected no-double-roll result did not occur;
  doco-cd redeployed `media` with no error and the apps still pass all status
  and count checks. No services were scaled or restarted manually in this
  phase. Phase 9, 10 and 11 were not started.

## Execution log — Phase 10

- UTC time: 2026-12-15T22:24:30Z (performer, SSH on cl03, 10.10.10.23, and
  node SSH for the app checks).
- Phase 9 was not needed: Phase 7 and Phase 8 passed. No rollback was run.
- Rehearsal database drop (exact Phase 10 loop): all eight databases
  (`<app>-rehearsal` and `<app>-rehearsal-log` for sonarr, radarr, lidarr and
  prowlarr) did not exist (they were dropped in Phase 4); psql reported
  `does not exist, skipping` for each, and the drop exited 0.
- Database listings after cleanup (`SELECT datname FROM pg_database ORDER BY 1`
  per app; default `postgres`, `template0`, `template1` remain in each):

  ```text
  == sonarr (5437) ==
  postgres
  sonarr-log
  sonarr-main
  template0
  template1
  == radarr (5438) ==
  postgres
  radarr-log
  radarr-main
  template0
  template1
  == lidarr (5439) ==
  lidarr-log
  lidarr-main
  postgres
  template0
  template1
  == prowlarr (5440) ==
  postgres
  prowlarr-log
  prowlarr-main
  template0
  template1
  ```

- Work directory: `sudo rm -rf /mnt/nas/arr-migration-work` exited 0;
  `/mnt/nas/arr-migration-work` is gone. The schema files and rehearsal/cutover
  copies in it were removed with it (as accepted).
- Backups archive `/mnt/nas/arr-migration-backups/2026-12-15/` was kept and
  checked (`find ... -type f`, size in bytes):
  - `sonarr/`: `config.xml` 641, `logs.db` 1806336, `logs.db-shm` 32768,
    `logs.db-wal` 24752, `sonarr.db` 35258368, `sonarr.db-shm` 32768,
    `sonarr.db-wal` 1371992.
  - `radarr/`: `config.xml` 643, `logs.db` 2129920, `logs.db-shm` 32768,
    `logs.db-wal` 24752, `radarr.db` 25202688.
  - `lidarr/`: `config.xml` 643, `lidarr.db` 4911104, `logs.db` 405504,
    `logs.db-shm` 32768, `logs.db-wal` 24752.
  - `prowlarr/`: `applications.json` 61458, `config.xml` 645,
    `indexers.json` 53695, `logs.db` 73981952, `logs.db-shm` 32768,
    `logs.db-wal` 24752, `prowlarr.db` 123076608.
  - `pre-cutover/`: status JSON and counts files for all four apps.
- SQLite files in `/mnt/nas/<app>-config` were kept (not removed):
  `<app>.db`, `logs.db` and `config.xml` exist for all four apps.
- Service tasks (`docker --context swarm service ps media_sonarr media_radarr
  media_lidarr media_prowlarr`):

  ```text
  media_lidarr.1   a95rm29qtn7p Running 6 minutes ago cl01
  media_prowlarr.1 smxlprl9eqy8 Running 6 minutes ago cl01
  media_radarr.1   1jcjkmohrttu Running 6 minutes ago cl03
  media_sonarr.1   1sc0s0negxvs Running 6 minutes ago cl01
  ```

- Post-cleanup API status check (`GET /system/status` per app, container
  discovered with `docker ps` on its node):

  ```text
  sonarr   container 03d926f5ec9b  version 4.0.20.3014  databaseType postgreSQL  databaseVersion 18.7  migrationVersion 217
  radarr   container 4539f8202890  version 7.0.3.10918  databaseType postgreSQL  databaseVersion 18.7  migrationVersion 243
  lidarr   container c9d450341842  version 3.1.6.5079   databaseType postgreSQL  databaseVersion 18.7  migrationVersion 81
  prowlarr container 5e7364e05521  version 3.1.0.5799   databaseType postgreSQL  databaseVersion 18.7  migrationVersion 44
  ```

  All four apps report `databaseType: postgreSQL` with the same versions and
  migration versions as Phase 7/8.
- Handoff notes: Postgres backups are not made by the apps; the TrueNAS backup
  regime covers `/mnt/SSD/local/cluster-db` as for the other database datasets
  (add `pg_dump` jobs later if stronger point-in-time backups are wanted). Phase
  11 remains for Dan: re-add the five Prowlarr indexers (not done here;
  Prowlarr still has 0 indexers and 3 applications).
- Discoveries / deviations: none. No live data was changed apart from the
  no-op rehearsal database drop and work-directory removal; no apps were
  restarted, scaled or reconfigured. This commit changes only the runbook file.

## Execution log — Phase 11 (Dan) and final state

- UTC time: 2026-12-15, evening session after Phase 10.
- Dan added three Prowlarr indexers in the UI: LimeTorrents, The Pirate Bay,
  YTS (all Torrent, Public, priority 25, Standard). They show in Prowlarr
  with ids 1, 2 and 3, all enabled.
- The other two from the Phase 11 table could not be added:
  - EZTV: its add test fails because Cloudflare returns HTTP 451
    UnavailableForLegalReasons at `https://eztvx.to/home` (cf-ray LHR;
    `server: cloudflare`). DNS is not the cause: the node resolves through
    `10.10.10.20` (our resolver, also used by the container via
    `127.0.0.11`), and `eztvx.to` returns the same Cloudflare IPs from
    10.10.10.20, 1.1.1.1 and 8.8.8.8. EZTV was already failing before the
    migration (Sonarr had it disabled until 08:10 the next day).
  - TheRARBG: not offered by Prowlarr 3.1.0. The fresh-start definitions
    update (indexers.prowlarr.com master/12) does not include `therarbg`
    (664 schema entries, no match); only an old `therarbg.yml` from October
    2025 remains in `/config/Definitions`. No add attempt was logged.
  - Also tried 1337x (add test fails: Cloudflare protection) and one add
    test failed with "Name: Should be unique".
- App sync result: Sonarr has `LimeTorrents (Prowlarr)` and
  `The Pirate Bay (Prowlarr)`; Radarr has `The Pirate Bay (Prowlarr)` and
  `YTS (Prowlarr)`; Lidarr has `The Pirate Bay (Prowlarr)`. LimeTorrents was
  skipped for Radarr/Lidarr ("No results in configured categories" from
  Prowlarr's test query); YTS is movie-only so synced to Radarr only.
- Health checks after the cutover (`/api/*/health`, after triggering
  `CheckHealth`):
  - Sonarr: error `RemovedSeriesCheck` for "Bradley Walsh's Million Pound
    Shot" (tvdbid 484160 removed from TheTVDB) + `AllowedHostsCheck` warning.
  - Radarr, Lidarr, Prowlarr: `AllowedHostsCheck` warning only.
  - A transient Transmission "Connection refused (transmission:9091)" health
    warning appeared at 22:17 during the doco-cd restart before Transmission
    was ready; it cleared on the next `CheckHealth`. From each app container
    `transmission:9091` now answers HTTP 409 (normal RPC).
  - Follow-up on the removed TVDB series: TheTVDB reclassified "Bradley
    Walsh's Million Pound Shot" as a movie (TheTVDB movie ID 377645, TMDB ID
    339785), so there is no alternate TVDB series ID for Sonarr. Remove the
    series in Sonarr; it can be added to Radarr by TMDB 339785 or TVDB
    377645.
- Final state: all four apps on PostgreSQL 18.7, all data for Sonarr/Radarr/
  Lidarr preserved, Prowlarr fresh with 3 applications and 3 working
  indexers. Migration complete.

## Follow-up — Allowed Hosts (2026-12-15)

The `AllowedHostsCheck` warning was cleared by setting allowed hosts through
the compose env vars (mapped to `<App>:Server:AllowedHosts`, which overrides
`config.xml`):

```yaml
- SONARR__SERVER__ALLOWEDHOSTS=sonarr,sonarr.danhughes.dev
- RADARR__SERVER__ALLOWEDHOSTS=radarr,radarr.danhughes.dev
- LIDARR__SERVER__ALLOWEDHOSTS=lidarr,lidarr.danhughes.dev
- PROWLARR__SERVER__ALLOWEDHOSTS=prowlarr,prowlarr.danhughes.dev
```

Checked with a throwaway Sonarr 4.0.20 container first: the startup log
showed `Accepting requests for hosts: sonarr, sonarr.danhughes.dev,
localhost, 127.0.0.1, [::1], <container-hostname>`. Committed as `4870b3f`
and pushed; doco-cd redeployed the media stack (22:43Z) and recreated the
four services.

Proof after deploy:
- All four startup logs show `Accepting requests for hosts: <app>,
  <app>.danhughes.dev, localhost, 127.0.0.1, [::1], <container-hostname>`.
- Disallowed Host header (`Host: evil.example`) returns HTTP 400 on all
  four; the overlay service name (`http://<app>:<port>/ping`) returns 200;
  the ingress (`https://<app>.danhughes.dev/ping`) returns 200 in about
  0.07–0.08 s.
- `/api/*/health` returns `[]` (no warnings or errors) on all four apps.
