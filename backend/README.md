# ADM Home Care — E-Commerce Backend

> **Production backend** for [shop.adm-group.kz](https://shop.adm-group.kz) — a full-featured online shop for home care goods in Kazakhstan.

Built with **Java 21 + Spring Boot 3.5**, containerised with Docker, deployed on a VPS behind an external load balancer.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Features](#features)
- [API Reference](#api-reference)
- [Security](#security)
- [External Integrations](#external-integrations)
- [Testing](#testing)
- [Deployment](#deployment)
- [Environment Variables](#environment-variables)

---

## Overview

ADM Home Care is a production-ready e-commerce platform that covers the full shopping lifecycle: user registration with OTP verification, product catalog with filtering and pagination, cart-to-order checkout synced with an external inventory system (UTP), Kaspi QR payment, and real-time WhatsApp notifications at every order event.

```
Client (React SPA)
       │  HTTPS
       ▼
  Nginx (port 80)  ──── /api/** ────▶  Spring Boot (port 8080)
                                              │
                          ┌───────────────────┼───────────────────┐
                          ▼                   ▼                   ▼
                    PostgreSQL 16       UTP Inventory        WhatsApp API
                    (persistence)      (stock & orders)    (notifications)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5 |
| Security | Spring Security 6 + JWT (jjwt 0.12) |
| Persistence | Spring Data JPA + Hibernate + PostgreSQL 16 |
| Mapping | MapStruct 1.5 |
| Validation | Jakarta Validation + libphonenumber |
| Rate Limiting | Bucket4j 8 + Caffeine Cache |
| Scheduling | ShedLock 6 (distributed lock for scheduled jobs) |
| Resilience | Spring Retry (exponential back-off) |
| API Docs | SpringDoc OpenAPI 3 / Swagger UI |
| Testing | JUnit 5 + Mockito + Testcontainers (PostgreSQL) |
| Build | Maven 3.9, multi-stage Docker build |
| Runtime | Eclipse Temurin 21 JRE Alpine |
| Orchestration | Docker Compose (dev & prod profiles) |

---

## Architecture

The application follows a **layered architecture** with clear separation of concerns:

```
controllers/          ← REST layer, input validation, auth guards
  product/            ← ProductController, CategoryController, ProductVariantController
  AdminOrderController
  AdminUserController
  AuthController
  OrderController
  WebhookController

services/             ← Business logic
  order/
    OrderService      ← CRUD, status transitions
    OrderFacade       ← orchestrates UTP sync, payment checks, webhook handling
  product/
    ProductService, CategoryService
    ProductVariantService, ProductVariantFacade
  AuthService         ← register / login / OTP flow / password reset
  AdminUserService
  BannerService
  FileService         ← MIME-validated image upload
  external/
    UtpService        ← inventory REST client with @Retryable / @Recover
    WhatsappService   ← async message dispatch

security/             ← JwtAuthenticationFilter, WebhookAuthFilter
aspects/              ← RateLimitAspect (AOP, per-phone token bucket)
configs/              ← SecurityConfig, CacheConfig, RestClientConfig, OpenApiConfig
```

### Design Patterns Used

- **Facade** — `OrderFacade` and `ProductVariantFacade` hide multi-service orchestration from controllers
- **AOP** — `@RateLimited` custom annotation + `RateLimitAspect` apply Bucket4j rate limiting declaratively
- **Strategy** — Order status transition logic branched by enum in the facade
- **Repository** — `BaseRepository<T, ID>` extends `JpaRepository` with shared soft-delete helpers

---

## Features

### Authentication & User Management
- Phone-number registration with **OTP verification** sent via WhatsApp
- **JWT-based stateless auth** (24-hour tokens); tokens invalidated on password change
- Password reset flow (forgot → OTP → new password)
- Resend OTP with rate limiting
- Roles: `CUSTOMER` / `ADMIN`
- Admin endpoints: search users, grant/revoke admin role

### Product Catalog
- **CRUD** for products, categories, and product variants
- Multi-image upload with MIME-type validation (≤ 10 MB per file)
- Dynamic filtering by `name` and `categoryId` via `ProductSpecification` (JPA Criteria)
- **Paginated** results with Spring Data `Pageable`
- Sync product price from UTP inventory

### Order Management
- Create order → validate stock in UTP → persist locally → sync to UTP → receive Kaspi QR link
- Full order status lifecycle: `PENDING → PAID → PREPARING → DELIVERING → DELIVERED → ACCEPTED / CANCELLED`
- Cancel order (user self-service or admin)
- Payment status polling against UTP
- Admin: list all orders filtered by status

### Real-time Notifications
- WhatsApp message sent **asynchronously** (`@Async`) at each order event:
  - Order placed, payment confirmed, preparing, out for delivery, delivered, cancelled

### Webhook Integration
- Signed webhook endpoint (`WebhookAuthFilter`) for UTP to push payment events
- Handles `status=0` (paid) and `status=1` (cancelled) automatically

### System Settings & Banners
- Key-value `SystemSetting` store (configurable at runtime)
- Banner CRUD with image upload for homepage promotions

---

## API Reference

Base path: `/api/v1`

### Auth — `/auth`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/register` | public | Register new user |
| `POST` | `/login` | public | Login, returns JWT |
| `PATCH` | `/activate` | public | Verify OTP, activate account |
| `PATCH` | `/resend-code` | public | Resend OTP |
| `PATCH` | `/forgot-password` | public | Request password reset OTP |
| `PATCH` | `/reset-password` | public | Set new password with OTP |
| `GET` | `/me` | user | Get current user profile |

### Products — `/product`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/product` | public | Paginated list (filter by name, category) |
| `GET` | `/product/{id}` | public | Product detail |
| `POST` | `/product` | admin | Create product + images |
| `PUT` | `/product/{id}` | admin | Update product + images |
| `DELETE` | `/product/{id}` | admin | Delete product |

### Orders — `/order`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/order` | user | Place order (syncs to UTP, gets Kaspi QR) |
| `GET` | `/order/{id}` | user | Get order by ID |
| `GET` | `/order/user/{userId}` | user | List orders by user |
| `PATCH` | `/order/{id}/cancel` | user | Cancel own order |
| `PATCH` | `/order/{id}/payment-status` | user | Poll payment status from UTP |
| `PATCH` | `/order/{id}/status` | admin | Cycle order status |
| `GET` | `/order/external/{externalId}` | admin | Lookup by UTP external ID |

### Admin — `/admin`

| Method | Path | Description |
|---|---|---|
| `GET` | `/admin/orders` | All orders (optional status filter) |
| `PATCH` | `/admin/orders/{id}/status` | Toggle status |
| `PATCH` | `/admin/orders/{id}/cancel` | Cancel order |
| `GET` | `/admin/users?query=` | Search users |
| `PATCH` | `/admin/users/{id}/grant-admin` | Promote to admin |
| `PATCH` | `/admin/users/{id}/revoke-admin` | Demote to customer |

### Webhook — `/webhook/order`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/webhook/order` | API key header | Receive UTP payment event |

---

## Security

| Mechanism | Implementation |
|---|---|
| Authentication | Stateless JWT (`Bearer` header), `JwtAuthenticationFilter` |
| Authorization | Method-level `@PreAuthorize` + `@EnableMethodSecurity` |
| Brute force protection | Per-IP / per-phone `Bucket4j` token buckets stored in Caffeine cache |
| OTP rate limiting | `@RateLimited` AOP annotation, configurable `maxAttempts` / `durationInSeconds` |
| Webhook security | `WebhookAuthFilter` validates shared API key header |
| File upload | MIME-type validation; rejects non-image content regardless of extension |
| CORS | Allowlist-based, environment-configurable origins |
| Password storage | BCrypt via Spring Security `PasswordEncoder` |

---

## External Integrations

### UTP Inventory System
- Provides real-time stock and pricing data via REST
- `UtpService` uses `@Retryable` (3 attempts, exponential back-off: 2 s → 4 s → 8 s) for order creation
- `@Recover` fallback method gracefully handles full UTP outages
- Price stale-data handling: detects `result=2`, syncs local prices, returns descriptive error to client

### WhatsApp Business API (Green API)
- Sends OTP codes and order status notifications
- All calls are `@Async` — never blocks request threads
- Error handling: logs API errors without propagating to callers

### Kaspi QR
- QR link received from UTP after successful order creation, stored and returned to client

---

## Testing

The project has **27 test classes** covering unit and integration levels.

```
src/test/
├── controllers/
│   ├── AuthControllerTest
│   ├── OrderControllerTest
│   ├── BannerControllerTest
│   ├── AdminUserControllerTest
│   ├── SystemSettingControllerTest
│   └── WebhookControllerTest
│   └── product/
│       ├── ProductControllerTest
│       ├── ProductVariantControllerTest
│       └── CategoryControllerTest
├── services/
│   ├── AuthServiceTest
│   ├── BannerServiceTest
│   ├── AdminUserServiceTest
│   ├── FileServiceTest
│   ├── SystemSettingServiceTest
│   ├── order/
│   │   ├── OrderServiceTest
│   │   └── OrderFacadeTest
│   ├── product/
│   │   ├── ProductServiceTest
│   │   ├── ProductVariantServiceTest
│   │   └── CategoryServiceTest
│   └── external/security/
│       ├── JwtServiceTest
│       └── OtpServiceTest
├── integration/
│   ├── AbstractIntegrationTest   ← Testcontainers PostgreSQL base
│   ├── AuthIntegrationTest       ← full HTTP stack with real DB
│   └── ProductIntegrationTest
└── utils/
    ├── PhoneNormalizerTest
    └── StockCheckerTest
```

- **Unit tests**: Mockito mocks, fast feedback
- **Integration tests**: Testcontainers spins up a real PostgreSQL 16 container — no mocks for the DB layer
- **Controller tests**: `@WebMvcTest` + `MockMvc` for request/response contract validation

---

## Deployment

### Docker (Development)

```bash
cp .env.example .env   # fill in secrets
docker compose up --build
```

Services started: `db` (Postgres 16), `backend` (Spring Boot), `frontend` (React + Nginx).

### Docker (Production)

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

Production compose adds an isolated `internal` bridge network; frontend is built with `Dockerfile.prod`.

### Multi-stage Dockerfile

```
Stage 1 (maven:3.9-amazoncorretto-21-alpine)
  └── dependency:go-offline → mvn package -DskipTests

Stage 2 (eclipse-temurin:21-jre-alpine)
  └── copies fat JAR only — final image ~200 MB
```

### Infrastructure

- VPS behind an **external load balancer** (handles TLS termination)
- Spring `forward-headers-strategy: framework` for correct `X-Forwarded-*` handling
- Persistent Docker volumes for PostgreSQL data and uploaded images

---

## Environment Variables

| Variable | Description |
|---|---|
| `POSTGRES_URL` | JDBC URL (`jdbc:postgresql://db:5432/adm_db`) |
| `POSTGRES_USERNAME` | DB user |
| `POSTGRES_PASSWORD` | DB password |
| `JWT_KEY` | HS256 signing secret (≥ 256-bit) |
| `INVENTORY_URL` | Base URL of UTP inventory REST API |
| `WHATSAPP_API_URL` | Green API base URL |
| `WHATSAPP_API_KEY` | Green API token |
| `WHATSAPP_INSTANCE_ID` | Green API instance ID |
| `WEBHOOK_API_KEY` | Shared secret for incoming UTP webhooks |
| `CORS_ALLOWED_ORIGINS` | Comma-separated list of allowed frontend origins |

---

## Project Structure

```
src/main/java/org/adm/kz/
├── AdmSiteApplication.java
├── annotations/        RateLimited (custom AOP annotation)
├── aspects/            RateLimitAspect
├── configs/            Security, Cache, RestClient, OpenAPI, MVC, DB initialiser
├── controllers/        REST controllers
├── dto/                Request / Response / UTP / Webhook / WhatsApp DTOs
├── enums/              OrderStatus, UserRole
├── exceptions/         GlobalExceptionHandler, domain exceptions
├── mappers/            MapStruct mappers (compile-time generated)
├── models/             JPA entities (User, Order, OrderItem, Address, Product, …)
├── repositories/       Spring Data JPA repositories
├── security/           JWT filter, Webhook auth filter
├── services/           Business logic + external adapters
├── specifications/     ProductSpecification (JPA Criteria)
└── utils/              PhoneNormalizer, StockChecker
```

---

*Backend by [@crapxxi](https://github.com/crapxxi)*