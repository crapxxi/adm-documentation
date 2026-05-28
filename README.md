# ADM Home Care — Full-Stack E-Commerce Platform

> **Production project** live at [shop.adm-group.kz](https://shop.adm-group.kz) — a complete online store for home care goods serving customers across Aktau, Kazakhstan.

![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat-square&logo=springboot)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)
![Status](https://img.shields.io/badge/Status-Production-brightgreen?style=flat-square)

---

## What is this?

ADM Home Care is a **production e-commerce platform** I built end-to-end — from the REST API and database schema to the React SPA and Docker deployment configuration. The store sells diapers, wet wipes, and household care products, with real-time inventory sync, Kaspi QR payment, and WhatsApp order notifications.

Everything runs in production on a VPS behind a load balancer. Real users, real orders, real money.

---

## Architecture Overview

```
Browser (React + TypeScript)
        │  HTTPS
        ▼
  Nginx (reverse proxy)
        │
        ├── /api/v1/** ──────▶  Spring Boot 3.5  (port 8080)
        │                              │
        │                 ┌────────────┼────────────┐
        │                 ▼            ▼             ▼
        │          PostgreSQL 16   UTP Inventory  WhatsApp API
        │          (persistence)  (stock+orders)  (notifications)
        │
        └── /uploads/** ───▶  Static files (product images)
```

The backend follows a **layered architecture** — Controllers → Facades → Services → Repositories — with AOP for cross-cutting concerns (rate limiting) and the Facade pattern to hide multi-service orchestration from controllers.

---

## Tech Stack

### Backend

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5 |
| Security | Spring Security 6 + JWT (jjwt 0.12) |
| Persistence | Spring Data JPA + Hibernate + PostgreSQL 16 |
| Mapping | MapStruct 1.5 (compile-time generated) |
| Validation | Jakarta Validation + Google libphonenumber |
| Rate Limiting | Bucket4j 8 + Caffeine (per-phone token buckets via AOP) |
| Distributed Locking | ShedLock 6 (for scheduled jobs) |
| Resilience | Spring Retry (exponential back-off) |
| API Docs | SpringDoc OpenAPI 3 / Swagger UI |
| Testing | JUnit 5 + Mockito + Testcontainers (PostgreSQL) |
| Build | Maven 3.9, multi-stage Docker build (~200 MB final image) |

### Frontend

| Layer | Technology |
|---|---|
| UI | React 18 + TypeScript |
| Build | Vite 5 |
| Routing | React Router v6 |
| Server state | TanStack Query v5 |
| Forms | React Hook Form + Zod |
| HTTP | Axios |
| i18n | i18next — RU / KZ / EN |
| SEO | react-helmet-async + JSON-LD structured data |

---

## Key Features

### For customers
- Product catalog with search, category filtering, and pagination
- Product detail pages with variants and stock-aware cart
- Kaspi QR payment — Kazakhstan's dominant payment method
- Order history with live payment status polling
- WhatsApp notifications at every order event (placed → paid → out for delivery → delivered)
- Registration and login by phone number with OTP verification
- Three-language interface: Russian, Kazakh, English

### For admins
- Full CRUD for products, categories, banners, and variants
- Order management with status lifecycle transitions
- Real-time inventory and pricing sync with UTP warehouse system
- User management with role promotion/demotion
- Configurable system settings: minimum order value, delivery cost, free-delivery threshold, time windows

### Infrastructure & reliability
- Signed webhook endpoint for UTP to push payment events
- `@Retryable` with exponential back-off (2 s → 4 s → 8 s) for UTP calls
- Graceful `@Recover` fallback on full UTP outage
- Per-phone Bucket4j rate limiting on OTP endpoints via custom `@RateLimited` AOP annotation
- MIME-type validated file upload (rejects disguised non-images)
- Stateless JWT auth; tokens invalidated on password change
- BCrypt password hashing, CORS allowlist, `X-Forwarded-*` support

---

## Testing

**27 test classes** across unit, controller, and integration levels.

| Level | Tooling | What's covered |
|---|---|---|
| Unit | JUnit 5 + Mockito | Services, utilities, JWT, OTP logic |
| Controller | `@WebMvcTest` + MockMvc | Request/response contracts, auth guards |
| Integration | Testcontainers (real PostgreSQL) | Auth and product flows against a live DB |

Integration tests spin up a real PostgreSQL 16 container — no mocks at the database layer.

---

## API Surface

Base path: `/api/v1`

| Domain | Endpoints | Auth |
|---|---|---|
| Auth | register, login, activate, resend OTP, forgot/reset password, `/me` | Public / JWT |
| Products | paginated list + filters, detail, CRUD | Public / Admin |
| Categories | list, CRUD | Public / Admin |
| Variants | list by product, CRUD, UTP price sync | Public / Admin |
| Orders | place, detail, user history, cancel, poll payment | JWT |
| Admin orders | all orders filtered by status, status transitions | Admin |
| Admin users | search, grant/revoke admin | Admin |
| Banners | list, CRUD with image upload | Public / Admin |
| Settings | get/update key-value system config | Admin |
| Webhooks | UTP payment push (signed API key) | API key |

Full interactive docs available at `/swagger-ui.html` when the backend is running.

---

## Running Locally

```bash
# Clone and configure
cp .env.example .env   # fill in DB credentials, JWT secret, WhatsApp keys, etc.

# Start everything with Docker Compose
docker compose up --build
# → Frontend: http://localhost
# → Backend:  http://localhost:8080
# → Swagger:  http://localhost:8080/swagger-ui.html
```

For frontend-only development:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev   # http://localhost:5173
```

---

## Project Structure

```
adm-home-care/
├── backend/
│   └── src/main/java/org/adm/kz/
│       ├── annotations/      @RateLimited (custom AOP annotation)
│       ├── aspects/          RateLimitAspect
│       ├── configs/          Security, Cache, RestClient, OpenAPI
│       ├── controllers/      REST layer — auth, products, orders, admin, webhook
│       ├── dto/              Request / Response / UTP / Webhook DTOs
│       ├── enums/            OrderStatus, UserRole
│       ├── exceptions/       GlobalExceptionHandler + domain exceptions
│       ├── mappers/          MapStruct mappers
│       ├── models/           JPA entities
│       ├── repositories/     Spring Data + BaseRepository soft-delete helpers
│       ├── security/         JwtAuthenticationFilter, WebhookAuthFilter
│       ├── services/         Business logic, OrderFacade, UtpService, WhatsappService
│       ├── specifications/   ProductSpecification (JPA Criteria)
│       └── utils/            PhoneNormalizer, StockChecker
│
└── frontend/
    └── src/
        ├── api/              HTTP clients per resource
        ├── components/       Reusable UI + layout (Header, Footer, …)
        ├── context/          AuthContext, CartContext
        ├── hooks/            useAuth, useCart, useProducts, …
        ├── i18n/             i18next config + ru / kz / en locales
        ├── pages/
        │   ├── auth/         Login, Register, Activate, ForgotPassword, ResetPassword
        │   ├── admin/        Dashboard, Products, Categories, Banners, Orders, Users
        │   └── …             Home, Catalog, ProductDetail, Cart, Orders, Profile
        ├── types/            TypeScript interfaces
        └── utils/            apiError, imageUrl helpers
```

---

## Design Patterns Applied

| Pattern | Where |
|---|---|
| **Facade** | `OrderFacade`, `ProductVariantFacade` — hide multi-service orchestration from controllers |
| **AOP** | `@RateLimited` + `RateLimitAspect` — declarative rate limiting without polluting business logic |
| **Strategy** | Order status transition logic branched by enum in the facade |
| **Repository** | `BaseRepository<T, ID>` extends `JpaRepository` with shared soft-delete helpers |

---

## Production Deployment

- VPS behind an **external load balancer** (TLS termination at the edge)
- Multi-stage Docker build: build stage (Maven + JDK) → runtime stage (JRE Alpine, ~200 MB)
- Persistent Docker volumes for PostgreSQL data and uploaded images
- `docker compose -f docker-compose.prod.yml up -d --build`

---

*Backend — [@crapxxi](https://github.com/crapxxi) · Frontend — [@ajsana](https://github.com/ajsana)*
