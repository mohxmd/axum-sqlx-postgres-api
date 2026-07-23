# Axum SQLx Postgres API

A small Rust backend API using Axum, SQLx, PostgreSQL, and Docker.

## Stack

- Rust
- Axum
- SQLx
- PostgreSQL/PostGIS
- Docker Compose

## Run With Docker

Start the API and database:

```bash
docker compose up --build
```

Run in the background:

```bash
docker compose up --build -d
```

Stop containers:

```bash
docker compose down
```

Stop containers and delete database data:

```bash
docker compose down -v
```

## URLs

API:

```text
http://localhost:8080
```

Postgres from your machine:

```text
postgres://user:hello@localhost:5433/rust_backend_dev
```

Postgres from inside Docker Compose:

```text
postgres://user:hello@postgres:5432/rust_backend_dev
```

## Endpoints

```text
GET    /users
POST   /users
GET    /users/{id}
DELETE /users/{id}
```

Create user body:

```json
{
  "name": "Mohammed",
  "email": "mohammed@example.com"
}
```

## Local Development

Set:

```bash
export DATABASE_URL=postgres://user:hello@localhost:5433/rust_backend_dev
```

Run:

```bash
cargo run
```
