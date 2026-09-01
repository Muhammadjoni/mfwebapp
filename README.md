# mfwebapp

Marketplace web app: Go backend (chi + pgx v5 + Redis), two Vite/React frontends
(`frontend-user`, `frontend-admin`), Postgres, Redis, and an nginx reverse proxy.

## Prerequisites

- Go 1.23+
- Node 20+
- Docker Desktop (for Postgres/Redis, and for the full container run)

## Option A — Local development (Postgres/Redis/pgAdmin in Docker, apps on host)

This is the day-to-day inner-loop setup: infra in Docker, backend and frontends
run directly on your machine so you get fast reloads and native debugging.

### 1. Start Postgres, Redis, and pgAdmin

```
make db
```

This runs `docker-compose up postgres redis pgadmin -d`. Postgres is seeded with
the `mfuser`/`mfpass`/`mfwebapp` credentials `backend/.env` already expects.

### 2. Browse the database with pgAdmin

1. Open http://localhost:5050
2. Log in with `admin@admin.com` / `admin` (from `.env`'s `PGADMIN_DEFAULT_EMAIL` /
   `PGADMIN_DEFAULT_PASSWORD` — change these if you'll expose pgAdmin beyond localhost).
3. Add a server: right-click **Servers** → **Register** → **Server...**
   - **General → Name**: `mfwebapp` (anything you like)
   - **Connection → Host name/address**: `postgres` (the docker-compose service name —
     pgAdmin runs in the same Docker network, not on your host, so `localhost` won't work here)
   - **Connection → Port**: `5432`
   - **Connection → Username**: `mfuser`
   - **Connection → Password**: `mfpass`
4. Save. You can now browse tables, run queries, and inspect the schema the
   backend auto-migrated on first boot.

### 3. Run the backend

```
make backend
```

Loads `backend/.env`, connects to the Postgres/Redis containers, and
auto-migrates the schema on startup (`cd backend && go run ./cmd/api`).
Verify it's up: `curl http://localhost:8080/health` → `{"status":"ok"}`.

### 4. Test the API with Postman

1. Import [postman/mfwebapp.postman_collection.json](postman/mfwebapp.postman_collection.json)
   into Postman.
2. The collection's `baseUrl` variable already defaults to `http://localhost:8080`.
3. Run **Auth → Register** (or **Login** if the user already exists) — a test
   script on that request automatically captures the access/refresh tokens into
   collection variables, so every other request (which uses `Bearer {{accessToken}}`)
   works without manual copy-pasting.
4. From there you can exercise Products, Cart, Orders, and (for a user promoted
   to the `admin` role — see **Admin → Update user role**) the Admin endpoints.

### 5. Run the frontends

In separate terminals, install deps once and start each app:

```
make install
make frontend-user     # http://localhost:3000
make frontend-admin    # http://localhost:3001
```

Open each in a browser and exercise the golden path (register/login, browse
products, add to cart, place an order for frontend-user; log in as an admin
user and review users/sellers/products/orders for frontend-admin).

### 6. Stop everything

```
make db-stop
```

`backend/.env` already points at the `mfuser`/`mfpass`/`mfwebapp` credentials that
`make db` provisions, and the frontends' built-in defaults (`localhost:8080` for
frontend-user, `localhost:8080/api/v1` for frontend-admin) match the backend's
default port, so no extra `.env` files are needed for this path.

## Option B — Full Docker Compose run (backend + both frontends + nginx)

1. Copy the env file (already-correct defaults for local use):
   ```
   cp .env.example .env
   ```
2. Build and start everything:
   ```
   docker-compose up --build
   ```
   or `make up`. This builds the backend, both frontends, and starts
   Postgres, Redis, pgAdmin, and nginx. The backend auto-migrates on first boot.
3. Open:
   - http://localhost/ — user-facing app
   - http://localhost/admin/ — admin app
   - http://localhost/api/v1/... — API (proxied by nginx)
   - http://localhost/health — backend health check
   - http://localhost:5050 — pgAdmin (same login/setup as in Option A, step 2)
   - http://localhost:8080 — backend directly (bypasses nginx), useful as the
     Postman `baseUrl` in this mode too
4. Stop everything:
   ```
   docker-compose down
   ```

Note: in this mode the browser talks to nginx on port 80 only; the backend's
own `8080` port is also published to the host for direct API access/debugging,
but the frontends reach it through nginx, not directly.

## Other useful targets

- `make build` — build the backend binary to `backend/bin/api`
- `make lint` — `go vet ./...`
- CI (`.github/workflows/ci.yml`) runs `go vet`, `go build`, `go test`, `tsc --noEmit`,
  frontend builds, and a Docker build gate for all three images.

## Known issues

- `frontend-user/src/api/orders.ts` calls `/orders` and `/orders/{id}` without the
  `/api/v1` prefix that every other frontend-user endpoint uses, and that the
  backend router requires (mounted at `/api/v1`). Order list/detail/create calls
  will 404 until that prefix is added. Not fixed here since it's an application
  bug, not a setup/environment issue.
