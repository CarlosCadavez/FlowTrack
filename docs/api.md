# API --- Freelancer Finance (MVP)

This document describes the REST API specification for the MVP.

Base URL: `http://localhost:3000/api/v1`

------------------------------------------------------------------------

## Conventions

-   JSON requests/responses
-   Monetary values in `amountCents` (integer)
-   Dates in ISO-8601 format
-   Pagination: `page`, `pageSize`
-   Sorting: `sortBy`, `sortDir`

------------------------------------------------------------------------

## Error Format

``` json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid payload"
  }
}
```

Common codes: - VALIDATION_ERROR - UNAUTHORIZED - NOT_FOUND - CONFLICT -
INTERNAL_ERROR

------------------------------------------------------------------------

## Health

GET `/health`

``` json
{ "status": "ok" }
```

------------------------------------------------------------------------

## Authentication

POST `/auth/register` POST `/auth/login` POST `/auth/refresh` POST
`/auth/logout`

All secured endpoints require:

Authorization: Bearer `<accessToken>`{=html}

------------------------------------------------------------------------

## Categories

GET `/categories` POST `/categories` PATCH `/categories/{id}` DELETE
`/categories/{id}`

------------------------------------------------------------------------

## Accounts

GET `/accounts` POST `/accounts` PATCH `/accounts/{id}` DELETE
`/accounts/{id}`

------------------------------------------------------------------------

## Clients

GET `/clients` POST `/clients` GET `/clients/{id}` PATCH `/clients/{id}`
DELETE `/clients/{id}`

------------------------------------------------------------------------

## Projects

GET `/projects` POST `/projects` GET `/projects/{id}` PATCH
`/projects/{id}` DELETE `/projects/{id}`

------------------------------------------------------------------------

## Transactions

GET `/transactions` POST `/transactions` PATCH `/transactions/{id}`
DELETE `/transactions/{id}`

Enums: - type: INCOME \| EXPENSE \| TRANSFER - status: PENDING \| PAID

------------------------------------------------------------------------

## Invoices

GET `/invoices` POST `/invoices` GET `/invoices/{id}` PATCH
`/invoices/{id}` DELETE `/invoices/{id}`

POST `/invoices/{id}/payments`

Status: - OPEN - PAID - OVERDUE - PARTIAL

------------------------------------------------------------------------

## Tax

GET `/tax-rule` PUT `/tax-rule` GET `/tax-reserve/summary` POST
`/tax-reserve/payments`

------------------------------------------------------------------------

## Reporting

GET `/dashboard/summary` GET `/reports/by-category` GET
`/reports/by-client` GET `/reports/monthly-trend`

------------------------------------------------------------------------
