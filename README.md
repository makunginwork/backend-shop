# NestJS Product Catalog REST API (`backend-shop`)

Modular product catalog REST API built with **NestJS 11**, **TypeScript**, **MongoDB (Mongoose)**, **class-validator DTOs**, **Multer** image upload handling, **OpenAPI 3.0 (Swagger)**, and **Docker Compose**.

## Architecture

```mermaid
flowchart LR
    Client["Next.js Frontend / Postman"] --> Pipe["Global ValidationPipe<br/>(Create/Search/Update DTOs)"]
    Pipe --> Ctrl["ProductsController<br/>/products + Multer Upload"]
    Ctrl --> Svc["ProductsService"]
    Svc --> DB["MongoDB (Mongoose)"]
    Ctrl --> Static["ServeStaticModule<br/>(/uploads)"]
```

## Key Features
- **Products CRUD & Search Filtering:** Full create, list, filter (`SearchProductDto`), update, and delete operations on MongoDB via Mongoose.
- **Multer Image Upload & Static Serving:** Validated multipart file uploads served via `@nestjs/serve-static` at `/uploads`.
- **Strict DTO Validation:** Global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`, implicit type conversion).
- **OpenAPI / Swagger UI:** Interactive API documentation at `/api/docs`.
- **Postman Collection:** Verified request & test assertions in `postman/backend-shop.postman_collection.json`.

## Quick Start

### Option 1: Docker Compose (1 Command)
```bash
docker compose up --build
# Swagger UI: http://localhost:3000/api/docs
```

### Option 2: Local Development
```bash
cp .env.example .env
npm ci
npm run start:dev
```

## Testing
```bash
npm run build
npm test
```
