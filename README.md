# Logistics Management API

Modular Monolith built with NestJS, TypeORM, and PostgreSQL following a Hexagonal architecture. The application exposes domain-specific modules for carriers, customers, shipments, pricing, quoting, integrations, and notifications.

## Getting Started

1. **Start the database stack**
   ```bash
   docker compose up -d
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the API**
   ```bash
   npm run start
   ```
   The server starts on port `3000` by default.

## Test the HTTP Endpoints

| Method | Endpoint       | Description                |
|--------|----------------|----------------------------|
| GET    | `/api/carriers`  | List registered carriers   |
| GET    | `/api/customers` | List customers             |
| POST   | `/api/quotes`    | Generate a transportation quote |
| GET    | `/api/shipments` | List shipments             |

Use your preferred REST client to create and update carriers, customers, and shipments before generating quotes.

## Project Structure

```
apps/
+-- api/
    +-- src/
    ¦   +-- main.ts
    ¦   +-- app.module.ts
    ¦   +-- config/
    ¦   +-- shared/
    ¦   +-- modules/
    ¦       +-- carrier/
    ¦       +-- customer/
    ¦       +-- shipment/
    ¦       +-- pricing/
    ¦       +-- quoting/
    ¦       +-- integration/
    ¦       +-- notification/
    +-- ...
```

Each module respects the Hexagonal architecture with `domain`, `application`, `ports`, `adapters`, and `controllers` layers where applicable.

## Environment

Copy `.env.example` to `.env` to customise database settings if needed.

```bash
cp .env.example .env
```

Set `DATABASE_SYNC=false` in production to avoid automatic schema synchronisation.

## Tooling

- Nest CLI (`nest`) for development commands
- TypeORM for persistence
- PostgreSQL + Adminer via Docker Compose

Happy shipping! ??
