# Architecture --- Freelancer Finance (MVP)

This document describes the **High Level Design (HLD)** of the
Freelancer Finance product, built as a **modular monolith (NestJS)**
inside a **monorepo** structure.

------------------------------------------------------------------------

## 1) Architectural Goals

-   **Fast delivery (solo developer)** with scalable structure
-   **Financial consistency** (profit calculation, cash vs competence,
    tax reserve)
-   **Low operational complexity** (no microservices in MVP)
-   **Incremental evolution** toward integrations (Open Banking,
    invoicing, etc.)

------------------------------------------------------------------------

## 2) High-Level Overview

### 2.1 Monorepo Structure

    /apps
      /backend   (NestJS API)
      /frontend  (Web / PWA)
    /docs
    /infra

### 2.2 System Components

-   **Frontend (Web/PWA)**: dashboard, transactions, invoices, schedule,
    taxes, reports
-   **Backend (REST API)**: authentication, financial core, billing,
    reporting, imports
-   **PostgreSQL**: transactional database
-   **Object Storage (S3-compatible)**: attachments (receipts, invoices)
-   **(Phase 2 Optional) Redis + Queue**: background jobs
    (notifications, imports)

------------------------------------------------------------------------

## 3) Backend Architecture (Modular Monolith)

### 3.1 Domain-Based Modules

-   `auth` --- register, login, refresh, logout
-   `users` --- profile management
-   `finance` --- transactions, categories, accounts
-   `clients` --- client management
-   `projects` --- project tracking
-   `billing` --- invoices and payments
-   `schedule` --- payable/receivable aggregation
-   `tax` --- tax rules and reserves
-   `reporting` --- aggregations and reports
-   `imports` --- CSV import
-   `attachments` --- file uploads

### 3.2 Internal Module Structure

Each module should contain:

-   `controller` --- HTTP endpoints
-   `service` --- business logic
-   `repository` --- database access (Prisma)
-   `dto` / `schemas` --- validation and contracts
-   `tests` --- unit/integration tests

------------------------------------------------------------------------

## 4) Core Business Flows

### 4.1 Create Transaction

1.  Frontend sends `POST /transactions`
2.  API validates payload
3.  Transaction is persisted
4.  Dashboard and reports use aggregated data

### 4.2 Invoice Payment Flow

1.  User creates invoice (`POST /invoices`)
2.  Invoice and items are persisted
3.  User registers payment (`POST /invoices/{id}/payments`)
4.  Payment record is created
5.  If `createTransaction=true`, a PAID INCOME transaction is generated
6.  If tax auto-reserve is enabled, reserve entry is generated

### 4.3 Automatic Tax Reserve

1.  Revenue marked as PAID
2.  System calculates `reserve = amount * percentage`
3.  Reserve recorded via `TaxReserveEntry`
4.  Reporting reflects reserved balance

### 4.4 Financial Schedule

Aggregates:

-   Open/Overdue invoices
-   Pending income transactions
-   Pending expense transactions

Filtered by date range.

------------------------------------------------------------------------

## 5) Data Consistency

### 5.1 Source of Truth

PostgreSQL is the single source of truth for financial data.

### 5.2 Cash vs Competence

-   `date` = cash basis
-   `competenceDate` = accrual basis

MVP default reporting mode: **cash basis**.

------------------------------------------------------------------------

## 6) Security

-   JWT Access + Refresh tokens
-   Password hashing (argon2/bcrypt)
-   Global validation
-   Rate limiting for auth endpoints
-   Secure attachment storage

------------------------------------------------------------------------

## 7) Observability

-   `GET /health`
-   Structured logging
-   Correlation/request ID
-   Basic metrics (Phase 2)

------------------------------------------------------------------------

## 8) Deployment Strategy

Environments:

-   Local (docker-compose)
-   Staging
-   Production

Pipeline:

1.  Build
2.  Test
3.  Run migrations
4.  Deploy
5.  Smoke test

------------------------------------------------------------------------

## 9) Future Evolution

-   Open Banking integration
-   Invoice automation
-   Multi-tenant workspace
-   Background jobs
-   Native mobile app

------------------------------------------------------------------------
