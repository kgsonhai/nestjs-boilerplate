# NestJS API Starter

A TypeScript backend with account registration, sign-in, user management, reports and media endpoints. TypeORM handles MySQL data, while Redis supports caching and background jobs.

## Request flow

```mermaid
flowchart TD
    A[HTTP request] --> B[NestJS controllers]
    B --> C[Services]
    C --> D[TypeORM and MySQL]
    C --> E[Redis cache]
    C --> F[Bull mail queue]
    F --> G[Mail processor]
```

## Local development

Install Node.js, Yarn and Docker Compose. Create a local configuration from [.env.example](.env.example) if you do not already have one.

```bash
cp -n .env.example .env
yarn install
docker compose up -d nestjs-db redis
```

Match the MySQL and Redis settings in `.env` to the host ports in [docker-compose.yml](docker-compose.yml). When running Node.js on the host, use host-accessible addresses. Once MySQL accepts connections, run

```bash
yarn migration:run
yarn start:dev
```

## Explore the API

Start with [request.http](request.http) and the [authentication controller](src/modules/auth/auth.controller.ts) for sign-up and sign-in. The [modules directory](src/modules) also contains users, reports and media. Configure the mail transport before testing the [mail worker](src/shared/mail/mail.processor.ts).

Run `yarn test` for unit tests. Review [the migrations](src/database/migrations) before applying them to an existing database.
