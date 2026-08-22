# Postgres (Docker Compose)

PostgreSQL 16 runs via Docker Compose. Data is persisted across restarts in the `postgres_data` volume.

Note: this stack only defines a `postgres` service — there is no dockerized pgAdmin container here. Connect to it using your local pgAdmin 4 desktop app instead (see below).

## Prerequisites

- Docker and Docker Compose
- Create the external network (required by this stack):

  ```bash
  docker network create local_docker
  ```

## Quick start

```bash
docker compose up -d
```

- **PostgreSQL**: `localhost:5432` (user/password/db from `.env` — check `.env`, not `.env.example`, for the actual values in use)

## Connecting with pgAdmin 4 (desktop client)

Register a new server in pgAdmin 4 with:

| Field | Value |
|---|---|
| Host name/address | `localhost` |
| Port | `5432` |
| Maintenance database | value of `POSTGRES_DB` in `.env` |
| Username | value of `POSTGRES_USER` in `.env` |
| Password | value of `POSTGRES_PASSWORD` in `.env` |

**Common mistake:** don't assume the password is `postgres` just because that's the default in `.env.example` — always check the actual `.env` file, since it may have been customized (e.g. set to `root`).

**Gotcha:** `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` are only applied the **first time** Postgres initializes an empty `postgres_data` volume. If you edit `.env` after the volume already exists, the change will *not* take effect — pgAdmin will fail with `password authentication failed` even though `.env` "looks right". To apply new values, either:
- run `ALTER USER postgres PASSWORD 'newpass';` inside the running container, or
- `docker compose down -v` to wipe the volume and let it reinitialize from the current `.env` (this deletes all existing data).

## Environment variables

Set variables in `.env` as needed. Defaults (used when unset):

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | postgres | Database user |
| `POSTGRES_PASSWORD` | postgres | Database password |
| `POSTGRES_DB` | postgres | Default database |

Remember: changing these in `.env` only affects a fresh volume — see the gotcha above.

## Persistence

- **Postgres data**: `postgres_data` volume → `/var/lib/postgresql/data`

## Useful commands

```bash
# Stop
docker compose down

# Stop and remove volumes (deletes all DB data — required if you changed
# .env credentials and need them to actually take effect)
docker compose down -v
```
