# Living Stage

A responsive web app where dance schools plan group choreography and shows: place dancers on a virtual stage, animate them between formations in sync with the music, and organize dances into shows.

The project is an npm workspaces monorepo:

| Workspace         | What it is                                                 |
| ----------------- | ---------------------------------------------------------- |
| `apps/frontend`   | React + Vite web app (SVG stage)                           |
| `apps/backend`    | Node + Express REST API, Prisma, Better Auth               |
| `packages/shared` | Types, validation and animation math used by both apps     |

See [`docs/plan.md`](docs/plan.md) for requirements, decisions and the roadmap.

## Prerequisites

- Node.js 24 (the version is pinned in `.nvmrc`; run `nvm use` if you use nvm)
- Docker with Docker Compose, for the local database and file storage

## First-time setup

### 1. Install dependencies

From the repository root:

```sh
npm install
```

This installs the dependencies for every workspace.

### 2. Start the database and storage

```sh
docker compose up -d
```

This starts two services from [`compose.yaml`](compose.yaml):

- **PostgreSQL** on `localhost:5433` (user, password and database are all `living_stage`)
- **SeaweedFS**, an S3-compatible store for song files, on `localhost:8333`. It stands in for Cloudflare R2 during development.

### 3. Configure the backend

Copy the example env file:

```sh
cp apps/backend/.env.example apps/backend/.env
```

Then fill in the empty values in `apps/backend/.env`:

```sh
DATABASE_URL="postgresql://living_stage:living_stage@localhost:5433/living_stage"
BETTER_AUTH_SECRET=<a random string, e.g. the output of `openssl rand -base64 32`>
BETTER_AUTH_URL=http://localhost:5173
```

`BETTER_AUTH_URL` points at the frontend because the browser talks to the API through the Vite proxy. The `S3_*` values in the example already match the local SeaweedFS service.

### 4. Create the database tables

```sh
npm run db:migrate -w @living-stage/backend
```

This applies the migrations in `apps/backend/prisma/migrations` and generates the Prisma client.

### 5. Create the storage bucket

```sh
npm run storage:setup -w @living-stage/backend
```

This creates the bucket and allows uploads from the frontend's origin. You only need to run it once.

## Running the app

From the repository root, start the backend and the frontend together:

```sh
npm run dev
```

- Frontend: http://localhost:5173
- API: http://localhost:3000

The frontend forwards every request under `/api` to the backend, so open the app on port 5173.

### Running only one side

Backend only (restarts on file changes):

```sh
npm run dev -w @living-stage/backend
```

Frontend only (needs the backend running for anything that calls `/api`):

```sh
npm run dev -w @living-stage/frontend
```

To try the app on an iPad or iPhone on the same network, start the frontend with `npm run dev -w @living-stage/frontend -- --host` and open the network URL Vite prints.

## Useful commands

Run these from the repository root.

| Command                                         | What it does                                       |
| ----------------------------------------------- | -------------------------------------------------- |
| `npm test`                                      | Runs every test with Vitest                        |
| `npm run typecheck`                             | Type-checks all workspaces                         |
| `npm run lint`                                  | Runs ESLint                                        |
| `npm run format`                                | Formats the code with Prettier                     |
| `npm run build -w @living-stage/frontend`       | Builds the frontend into `apps/frontend/dist`      |
| `npm run db:migrate -w @living-stage/backend`   | Creates and applies a migration after a schema change |
| `npm run db:studio -w @living-stage/backend`    | Opens Prisma Studio to browse the database         |

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs typecheck, lint, format check and tests on every push.

## Stopping

```sh
docker compose down
```

Your data is kept in Docker volumes. Add `-v` to delete it and start fresh.
