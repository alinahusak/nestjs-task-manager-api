# Task Manager API

REST API for managing personal tasks. Users can register, log in, and work only with their own tasks. Each task has a status, optional labels, and can be filtered, searched, and paginated.

## Features

- JWT authentication (`/auth/register`, `/auth/login`, `/auth/profile`)
- Role-based access for `/auth/admin`
- Task CRUD with ownership checks
- Task labels, search, status filter, sorting, and pagination
- Request validation with `class-validator`
- PostgreSQL persistence with TypeORM
- Health check at `GET /health`

## Tech stack

- NestJS 10
- TypeScript
- PostgreSQL
- TypeORM
- JWT
- Docker Compose

## Requirements

- Node.js 18+
- npm
- Docker and Docker Compose

## Setup

1. Copy environment variables:

```bash
cp .env.example .env
```

2. Start PostgreSQL:

```bash
docker compose up -d
```

3. Install dependencies:

```bash
npm install
```

4. Start the API in watch mode:

```bash
npm run start:dev
```

The app listens on [http://localhost:3000](http://localhost:3000).

For local development, keep `DB_SYNC=1` so TypeORM can create or update tables automatically.

## Environment variables

| Variable | Description |
| --- | --- |
| `PORT` | HTTP port, default `3000` |
| `APP_MESSAGE_PREFIX` | Prefix used by `GET /` |
| `DB_HOST` | PostgreSQL host |
| `DB_PORT` | PostgreSQL port |
| `DB_USER` | PostgreSQL user |
| `DB_PASSWORD` | PostgreSQL password |
| `DB_DATABASE` | Database name |
| `DB_SYNC` | `1` to auto-sync schema, `0` to use migrations |
| `JWT_SECRET` | Secret used to sign tokens |
| `JWT_EXPIRES_IN` | Token lifetime, for example `60m` |

Do not commit `.env`. Use `.env.example` as a template.

## API overview

Public routes:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Greeting |
| `GET` | `/health` | Health check |
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Get a JWT |

Authenticated routes:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/auth/profile` | Current user profile |
| `GET` | `/auth/admin` | Admin-only route |
| `GET` | `/tasks` | List current user's tasks |
| `GET` | `/tasks/:id` | Get one owned task |
| `POST` | `/tasks` | Create a task |
| `PATCH` | `/tasks/:id` | Update an owned task |
| `DELETE` | `/tasks/:id` | Delete an owned task |
| `POST` | `/tasks/:id/labels` | Add labels |
| `DELETE` | `/tasks/:id/labels` | Remove labels |

Send the token as:

```http
Authorization: Bearer <accessToken>
```

Task list query parameters: `status`, `search`, `labels`, `sortBy`, `sortOrder`, `limit`, `offset`.

Task statuses: `OPEN`, `IN_PROGRESS`, `DONE`. Status can only move forward.

Example registration:

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","name":"Test User","password":"Password123!"}'
```

Password rules: at least 6 characters, one uppercase letter, one number, and one special character.

## Tests

Unit tests do not need a database:

```bash
npm test
```

E2E tests use a separate database named `tasks_e2e`. Create it once:

```bash
docker exec -it task_manager_postgres psql -U postgres -c "CREATE DATABASE tasks_e2e;"
```

Then run:

```bash
npm run test:e2e
```

## Migrations

Use migrations when `DB_SYNC=0`.

```bash
npm run migration:run
```

Production start runs pending migrations first:

```bash
npm run start:prod
```

If the local database was already created with `DB_SYNC=1`, keep using synchronize for development. Running the initial migration on that database will fail because the tables already exist.

## Docker

Build and run the API image:

```bash
docker build -t task-manager-api .
docker run --env-file .env -p 3000:3000 task-manager-api
```

The container expects PostgreSQL to be reachable with the values from `.env`. If the API runs in Docker and the database runs in Compose, set `DB_HOST` to the Compose service name or host gateway instead of `localhost`.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run start:dev` | Development server with watch |
| `npm run build` | Compile to `dist/` |
| `npm run start:prod` | Run migrations and start the compiled app |
| `npm test` | Unit tests |
| `npm run test:e2e` | End-to-end tests |
| `npm run lint` | ESLint |
| `npm run migration:run` | Apply TypeORM migrations |
