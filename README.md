# Postgres + pgAdmin (Docker Compose)

PostgreSQL 16 and pgAdmin 4 run via Docker Compose. Data and pgAdmin server registrations are persisted across restarts.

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

- **PostgreSQL**: `localhost:5432` (user/password/db from `.env`, default `postgres/postgres/postgres`)
- **pgAdmin**: http://localhost:5050 (login with `PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD` from `.env`)

In pgAdmin, register your Postgres server once; the connection is stored in the `pgadmin_data` volume and will persist when you bring the stack down and back up.

## Environment variables

Set variables in `.env` as needed. Defaults (used when unset):

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | postgres | Database user |
| `POSTGRES_PASSWORD` | postgres | Database password |
| `POSTGRES_DB` | postgres | Default database |
| `PGADMIN_DEFAULT_EMAIL` | admin@admin.com | pgAdmin login email |
| `PGADMIN_DEFAULT_PASSWORD` | admin | pgAdmin login password |
| `PGADMIN_PORT` | 5050 | Host port for pgAdmin UI |

## Persistence

- **Postgres data**: `postgres_data` volume → `/var/lib/postgresql/data`
- **pgAdmin data** (servers, settings): `pgadmin_data` volume → `/var/lib/pgadmin`

## Useful commands

```bash
# Stop
docker compose down

# Stop and remove volumes (deletes all DB and pgAdmin data)
docker compose down -v
```
