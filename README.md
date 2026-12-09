# mfua-cloud

Local collaborative office suite for a university lab network.

Nextcloud stores files and manages users. ONLYOFFICE Document Server renders and co-edits documents. The stand is deployed with Docker Compose and is intended for HTTP access inside a LAN.

Status: working integration. No TLS, no public internet exposure.

## Features

- Nextcloud + MariaDB.
- ONLYOFFICE Document Server + PostgreSQL + Redis + RabbitMQ.
- Two Compose stacks connected through one external Docker network.
- JWT secret shared between Nextcloud and ONLYOFFICE.
- Persistent data in Docker volumes.
- Machine-independent setup through `.env`.

## Architecture

```text
Browser -> http://APP_HOST:8080 -> Nextcloud
Nextcloud -> http://APP_HOST:8081 -> ONLYOFFICE Document Server
ONLYOFFICE -> http://APP_HOST:8080 -> Nextcloud
```

Important:

- `APP_HOST` is the IPv4 address of the machine running Docker.
- Browser, Nextcloud container and ONLYOFFICE container must use the same `APP_HOST`.
- Do not use `localhost` or `127.0.0.1` as the ONLYOFFICE address inside Nextcloud.

## Requirements

- Docker Engine and Docker Compose v2.
- 8 GB RAM recommended.
- Open ports 8080 and 8081 on the host.
- Static or predictable LAN IP for the demo machine.

## Quick start

1. Clone the repository and create a local env file:

```bash
git clone <repo-url>
cd mfua-cloud
cp env/.env.example .env
```

2. Edit `.env`. Minimum fields:

```env
COMPOSE_PROJECT_NAME=mfua-cloud
APP_HOST=192.168.x.x
NC_PORT=8080
OO_PORT=8081

MYSQL_ROOT_PASSWORD=...
MYSQL_DATABASE=nextcloud
MYSQL_USER=nextcloud
MYSQL_PASSWORD=...

NEXTCLOUD_ADMIN_USER=admin
NEXTCLOUD_ADMIN_PASSWORD=...
NEXTCLOUD_TRUSTED_DOMAINS=localhost 127.0.0.1 192.168.x.x

JWT_SECRET=...

OO_DB_NAME=onlyoffice
OO_DB_USER=onlyoffice
OO_DB_PASSWORD=...

RABBITMQ_USER=onlyoffice
RABBITMQ_PASSWORD=...

REDIS_PASSWORD=...
```

Rules:

- No spaces after `=`.
- `APP_HOST` and `NEXTCLOUD_TRUSTED_DOMAINS` must contain the current LAN IP.
- `JWT_SECRET` must be identical in ONLYOFFICE and Nextcloud settings.

3. Create the shared Docker network:

```bash
docker network create mfua-net
```

If your compose files use another network name, use that name consistently.

4. Start ONLYOFFICE first:

```bash
docker compose -f compose/onlyoffice/docker-compose.yml --env-file .env up -d
```

Wait until healthcheck returns `true`:

```bash
curl http://<APP_HOST>:8081/healthcheck
```

Expected response:

```text
true
```

5. Start Nextcloud:

```bash
docker compose -f compose/nextcloud/docker-compose.yml --env-file .env up -d
```

Open:

```text
http://<APP_HOST>:8080
```

Login with `NEXTCLOUD_ADMIN_USER` and `NEXTCLOUD_ADMIN_PASSWORD`.

6. Connect ONLYOFFICE to Nextcloud:

In Nextcloud admin settings, open ONLYOFFICE and set:

```text
Document Server Address: http://<APP_HOST>:8081
Secret JWT: value of JWT_SECRET from .env
```

Save and check connection.

If Nextcloud reports an invalid healthcheck status while `curl` returns `true`, allow local remote servers:

```bash
docker compose -f compose/extcloud/docker-compose.yml --env-file .env exec nextcloud php occ config:system:set allow_local_remote_servers --value=true --type=bool
docker compose -f compose/extcloud/docker-compose.yml --env-file .env restart nextcloud
```

## Verification

The stand is considered working when:

- `http://<APP_HOST>:8081/healthcheck` returns `true`.
- Nextcloud ONLYOFFICE settings show a successful connection.
- A document can be opened in edit mode.
- Two browser profiles can edit the same document and see live cursors/text.
- After `docker compose down` and `docker compose up -d`, users, files and settings remain.

## Repository layout

```text
.
├─ README.md
├─ .gitignore
├─ env/
│  └─ .env.example
├─ compose/
│  ├─ extcloud/
│  │  └─ docker-compose.yml
│  └─ onlyoffice/
│     └─ docker-compose.yml
├─ docs/
│  ├─ addressing.md
│  ├─ runbook.md
│  ├─ troubleshooting.md
│  └─ evidence/
└─ scripts/
```

## Operations

Stop stacks:

```bash
docker compose -f compose/extcloud/docker-compose.yml --env-file .env down
docker compose -f compose/onlyoffice/docker-compose.yml --env-file .env down
```

View logs:

```bash
docker compose -f compose/extcloud/docker-compose.yml --env-file .env logs --tail=200 nextcloud
docker compose -f compose/onlyoffice/docker-compose.yml --env-file .env logs --tail=200 documentserver
```

Reset and delete persistent data:

```bash
docker compose -f compose/extcloud/docker-compose.yml --env-file .env down -v
docker compose -f compose/onlyoffice/docker-compose.yml --env-file .env down -v
```

## Security notes

- `.env` contains secrets and must not be committed.
- The stand uses HTTP. Do not expose it to the public internet without TLS and hardening.
- JWT secret authenticates requests between Nextcloud and ONLYOFFICE.
- Trusted domains must include the address used by browsers.

## Known issue

Nextcloud may block requests to private LAN addresses by default. When ONLYOFFICE is addressed by `APP_HOST`, enable `allow_local_remote_servers` as shown above.
