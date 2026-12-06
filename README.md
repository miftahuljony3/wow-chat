<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="Wow Chat - AI omnichannel messaging platform" width="100%" />
</p>

<h1 align="center">Wow Chat</h1>

<p align="center">AI-powered omnichannel messaging platform.</p>

<p align="center">
  <kbd>Django + Channels</kbd> <kbd>Next.js + React</kbd> <kbd>Celery + MongoDB</kbd>
</p>

<p align="center">
  <a href="#architecture">Architecture</a> ·
  <a href="TODO.md">TODO</a>
</p>

## Architecture

```mermaid
flowchart LR
    FE["Next.js frontend"] --> BE["Django backend (Daphne)"]
    BE --> PG[("PostgreSQL 16")]
    BE --> Mongo[("MongoDB 7")]
    BE --> Redis[("Redis 7")]
    BE --> Celery["Celery worker + beat"]
    Nginx["Nginx (prod)"] --> FE
    Nginx --> BE
```

## Overview

Wow Chat is an AI-powered omnichannel messaging platform: a Django backend with
Channels/WebSockets and Celery, a Next.js frontend, and PostgreSQL, MongoDB and
Redis data stores, all wired together with Docker Compose.

## Services

| Service | Role |
|---|---|
| `backend` | Django API + WebSockets (Daphne) |
| `frontend` | Next.js web app |
| `celery_worker` / `celery_beat` | Background tasks and scheduling |
| `postgres` | PostgreSQL 16 |
| `mongodb` | MongoDB 7 |
| `redis` | Redis 7 (cache / broker) |
| `nginx` | Reverse proxy (production compose) |

## Getting started

```sh
cp .env.example .env   # fill in your own values
docker compose up -d --build
```

For production, see `docker-compose.prod.yml` and `deploy.sh`.
