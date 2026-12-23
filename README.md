# NestJS API Starter

A TypeScript starter for building a NestJS API with JWT authentication, role-based access, reports and S3 media uploads. TypeORM manages the MySQL schema. Redis backs the cache and a Bull queue for background jobs.

```mermaid
flowchart TD
    A[HTTP client] --> B[NestJS controllers]
    B --> C[Feature services]
    C -->|TypeORM| D[(MySQL)]
    C -->|Cache| E[(Redis)]
    C --> F[Bull mail queue]
    F --> E
    F --> G[Mail processor]
    C -->|Media| H[Amazon S3]
```

## Run locally

Choose where to run the API. Both options use [Docker Compose](docker-compose.yml) for MySQL and Redis.

| API runtime | Open on your machine | `DB_HOST` | `REDIS_HOST` |
| --- | --- | --- | --- |
| Docker Compose | http://localhost:5001/test | `nestjs-db` | `redis` |
| Node.js on the host | http://localhost:8080/test | `127.0.0.1` | `127.0.0.1` |

### 1. Configure the environment

From the repository root, copy [.env.example](.env.example) if you do not already have a local configuration.

```bash
cp -n .env.example .env
```

Set the two hosts from the table above and check these values in `.env`:

- Set `SERVER_PORT=8080`, `DB_PORT=3306` and `REDIS_PORT=6379`. Compose forwards host port 5001 to port 8080 inside the API container.
- Set `DB_NAME` and choose a non-root MySQL account. For a fresh database, match `DB_USERNAME` to `DB_USER_CONTAINER` and `DB_PASSWORD` to `DB_PASSWORD_CONTAINER`. The current Compose file also uses `DB_PASSWORD` as the MySQL root password.
- Set a local `TOKEN_SECRET_KEY` and numeric token lifetimes, for example `ACCESS_TOKEN_EXPIRED_IN_SECOND=3600` and `REFRESH_TOKEN_EXPIRED_IN_SECOND=604800`.

### 2. Start MySQL and Redis

```bash
docker compose up -d nestjs-db redis
docker compose logs -f nestjs-db
```

Wait for MySQL to report that it is ready for connections on port 3306. Press **Ctrl+C** to exit the log viewer. The services keep running. Use a fresh development database because the [migrations](src/database/migrations) create tables and seed initial users and roles.

### 3A. Run the API in Docker

```bash
docker compose build nestjs-boilerplate
docker compose run --rm nestjs-boilerplate yarn migration:run
docker compose up -d nestjs-boilerplate
docker compose logs -f nestjs-boilerplate
```

The [Dockerfile](Dockerfile) builds the app on Node 18 Alpine and starts `yarn start:dev` in watch mode. Compose mounts the working directory at `/usr/src/app` and keeps container dependencies in a separate `node_modules` volume.

Once Nest starts, check the API from another terminal:

```bash
curl http://localhost:5001/test
```

### 3B. Run the API on the host

With Node.js and Yarn Classic installed, use the host addresses from the table and run:

```bash
yarn install --frozen-lockfile
yarn migration:run
yarn start:dev
```

In another terminal, run `curl http://localhost:8080/test`. Both setups should return `Hello world`. This checks the HTTP server. It does not exercise S3 or email delivery.

### Stop the stack

Use **Ctrl+C** to stop a host Node.js process, then run `docker compose down` to stop the containers. The named volumes `mysql-data` and `redis-data` persist. Changing MySQL initialization variables in `.env` does not update accounts in an existing database.

## Project structure

[main.ts](src/main.ts) starts the server and enables CORS and global request validation. [AppModule](src/modules/app.module.ts) connects TypeORM and registers the feature modules.

| Directory | Responsibility |
| --- | --- |
| [src/config](src/config) | Application settings, token lifetimes, Redis, S3 and mail configuration |
| [src/modules/auth](src/modules/auth) | Registration, sign-in, authentication tests and diagnostic routes |
| [src/modules/user](src/modules/user), [roles](src/modules/roles), [user-role](src/modules/user-role) | User profiles, role definitions and user-to-role assignments |
| [src/modules/reports](src/modules/reports), [media](src/modules/media) | Report creation, file uploads and signed media URLs |
| [src/entity](src/entity), [database](src/database) | TypeORM entities, data source, schema migrations and seed data |
| [src/guards](src/guards), [decorator](src/decorator), [interceptors](src/interceptors) | JWT checks, role requirements and response serialization |
| [src/shared](src/shared) | Redis client, token manager, JWT strategy, mail queue, logger and transaction helpers |
| [src/utils](src/utils) | Encryption helpers |

## API examples

Use [request.http](request.http) and the [report requests](src/modules/reports/request.http) as starting points. Adjust the base URL for your runtime. For protected user routes, send `Authorization: Bearer <access-token>`.

| Method and path | Purpose |
| --- | --- |
| `POST /signup`, `POST /signin` | Register or sign in with email and password |
| `GET /user/me` | Fetch the authenticated user's profile |
| `GET /user/list`, `GET /user/users-with-role` | List users or inspect role assignments as an admin |
| `POST /user`, `GET /user/:id`, `PATCH /user/:id` | Create, retrieve or update a user as an admin |
| `POST /reports` | Submit a report |
| `POST /media/upload` | Upload a multipart form with a field named `file` |
| `GET /media?key=<object-key>` | Request a signed S3 URL |

**Media uploads** require `AWS_REGION`, `AWS_ACCESS_KEY`, `AWS_SERCRET_ACCESS_KEY` and `AWS_PUBLIC_BUCKET_KEY`. The spelling of `SERCRET` matches the current [configuration](src/config/application.config.ts).

**Email delivery** is unfinished. The [Bull processor](src/shared/mail/mail.processor.ts) logs jobs and the send call is commented out. Use dummy data when testing the queue.

## Development commands

| Command | Purpose |
| --- | --- |
| `yarn build` | Compile the application into `dist` |
| `yarn test` / `yarn test:cov` | Run Jest tests or collect coverage |
| `yarn migration:run` | Apply pending migrations |
| `yarn migration:revert` | Roll back the most recent migration |

For a running container, prefix a command with `docker compose exec nestjs-boilerplate`, for example `docker compose exec nestjs-boilerplate yarn test`.
