# API --- Financeiro para Autônomos (MVP)

Este documento descreve a **API REST** do MVP (NestJS + PostgreSQL +
Prisma), incluindo convenções, autenticação, recursos e exemplos.

------------------------------------------------------------------------

## 1) Convenções

### Base URL

-   **Local:** `http://localhost:3000/api/v1`

### Formato

-   Request/response em **JSON**
-   Upload: `multipart/form-data`

### Datas

-   ISO-8601
-   `date`: data de caixa (pagamento/recebimento)
-   `competenceDate`: data de competência (opcional)

### Valores

-   **Padrão:** `amountCents` (inteiro, centavos)

### Paginação

-   Query: `page`, `pageSize`
-   Resposta: `meta`

``` json
{
  "data": [],
  "meta": { "page": 1, "pageSize": 20, "total": 0 }
}
```

### Ordenação

-   `sortBy`, `sortDir` (`asc|desc`)

### Padrão de Erros

``` json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid payload",
    "details": [{ "field": "email", "message": "Invalid email" }]
  }
}
```

Códigos comuns: - `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`,
`NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`, `INTERNAL_ERROR`

------------------------------------------------------------------------

## 2) Health

### GET `/health`

**200**

``` json
{ "status": "ok" }
```

------------------------------------------------------------------------

## 3) Auth

### POST `/auth/register`

**Body**

``` json
{ "name": "Ana", "email": "ana@email.com", "password": "********" }
```

**201**

``` json
{ "user": { "id": "usr_123", "name": "Ana", "email": "ana@email.com" } }
```

### POST `/auth/login`

**Body**

``` json
{ "email": "ana@email.com", "password": "********" }
```

**200**

``` json
{
  "accessToken": "jwt...",
  "refreshToken": "jwt...",
  "user": { "id": "usr_123", "name": "Ana", "email": "ana@email.com" }
}
```

### POST `/auth/refresh`

**Body**

``` json
{ "refreshToken": "jwt..." }
```

**200**

``` json
{ "accessToken": "jwt..." }
```

### POST `/auth/logout`

**Body**

``` json
{ "refreshToken": "jwt..." }
```

**204**

------------------------------------------------------------------------

## 4) Categories

### GET `/categories?type=INCOME|EXPENSE`

**200**

``` json
{
  "data": [
    { "id": "cat_1", "name": "Serviços", "type": "INCOME", "isDefault": true }
  ]
}
```

### POST `/categories`

**Body**

``` json
{ "name": "Software", "type": "EXPENSE" }
```

**201**

``` json
{ "id": "cat_2", "name": "Software", "type": "EXPENSE", "isDefault": false }
```

### PATCH `/categories/{id}`

**Body**

``` json
{ "name": "Ferramentas e Software" }
```

### DELETE `/categories/{id}`

**204**

------------------------------------------------------------------------

## 5) Accounts

### GET `/accounts`

**200**

``` json
{
  "data": [
    { "id": "acc_1", "name": "Banco", "type": "BANK", "initialBalanceCents": 0 }
  ]
}
```

### POST `/accounts`

**Body**

``` json
{ "name": "Cartão Nubank", "type": "CARD", "initialBalanceCents": 0 }
```

### PATCH `/accounts/{id}`

### DELETE `/accounts/{id}`

------------------------------------------------------------------------

## 6) Clients

### GET `/clients?q=...`

**200**

``` json
{
  "data": [
    { "id": "cli_1", "name": "Empresa X", "email": "financeiro@x.com", "phone": "+55..." }
  ]
}
```

### POST `/clients`

**Body**

``` json
{ "name": "Empresa X", "email": "financeiro@x.com", "phone": "+55..." }
```

### GET `/clients/{id}?from=YYYY-MM-DD&to=YYYY-MM-DD`

**200**

``` json
{
  "id": "cli_1",
  "name": "Empresa X",
  "summary": { "billedCents": 250000, "receivedCents": 200000, "openCents": 50000 }
}
```

### PATCH `/clients/{id}`

### DELETE `/clients/{id}`

------------------------------------------------------------------------

## 7) Projects

### GET `/projects?clientId=...`

### POST `/projects`

**Body**

``` json
{ "clientId": "cli_1", "name": "Site novo", "status": "ACTIVE", "budgetCents": 300000 }
```

### GET `/projects/{id}`

**200**

``` json
{
  "id": "prj_1",
  "name": "Site novo",
  "clientId": "cli_1",
  "status": "ACTIVE",
  "profit": { "incomeCents": 250000, "expenseCents": 80000, "profitCents": 170000 }
}
```

### PATCH `/projects/{id}`

### DELETE `/projects/{id}`

------------------------------------------------------------------------

## 8) Transactions (Core)

Enums: - `type`: `INCOME | EXPENSE | TRANSFER` - `status`:
`PENDING | PAID`

### GET `/transactions`

Query: - `from`, `to`, `type`, `status`, `accountId`, `categoryId`,
`clientId`, `projectId`, `q` - `page`, `pageSize`, `sortBy`, `sortDir`

**200**

``` json
{
  "data": [
    {
      "id": "txn_1",
      "type": "INCOME",
      "status": "PAID",
      "amountCents": 150000,
      "date": "2026-02-05",
      "competenceDate": "2026-02-01",
      "description": "Consultoria",
      "accountId": "acc_1",
      "categoryId": "cat_1",
      "clientId": "cli_1",
      "projectId": "prj_1",
      "attachments": []
    }
  ],
  "meta": { "page": 1, "pageSize": 20, "total": 1 }
}
```

### POST `/transactions`

**Body**

``` json
{
  "type": "EXPENSE",
  "status": "PAID",
  "amountCents": 3990,
  "date": "2026-02-10",
  "categoryId": "cat_2",
  "accountId": "acc_1",
  "description": "Figma",
  "clientId": null,
  "projectId": null,
  "competenceDate": "2026-02-01"
}
```

**201**

``` json
{ "id": "txn_2" }
```

### PATCH `/transactions/{id}`

### DELETE `/transactions/{id}` (**204**)

------------------------------------------------------------------------

## 9) Attachments

### POST `/attachments`

Upload (recibo/comprovante).

**Content-Type:** `multipart/form-data`

Campos: - `file` - `ownerType`:
`TRANSACTION | INVOICE_PAYMENT | INVOICE` - `ownerId`

**201**

``` json
{
  "id": "att_1",
  "url": "https://storage/...",
  "mimeType": "image/jpeg",
  "sizeBytes": 123456
}
```

------------------------------------------------------------------------

## 10) Invoices (Cobranças)

Enums: - `status`: `OPEN | PAID | OVERDUE | PARTIAL`

### GET `/invoices?status=...&clientId=...&from=...&to=...`

**200**

``` json
{
  "data": [
    { "id": "inv_1", "clientId": "cli_1", "totalCents": 150000, "dueDate": "2026-02-15", "status": "OPEN" }
  ]
}
```

### POST `/invoices`

**Body**

``` json
{
  "clientId": "cli_1",
  "dueDate": "2026-02-15",
  "items": [{ "description": "Consultoria", "amountCents": 150000 }],
  "notes": "Obrigado! Pagamento via Pix."
}
```

**201**

``` json
{ "id": "inv_1", "shareLink": "https://app/.../pay/inv_1?token=..." }
```

### GET `/invoices/{id}`

Inclui itens e pagamentos.

### POST `/invoices/{id}/payments`

Registra pagamento manual (MVP) e opcionalmente cria transação.

**Body**

``` json
{
  "paymentDate": "2026-02-14",
  "amountCents": 150000,
  "method": "PIX",
  "createTransaction": true,
  "accountId": "acc_1",
  "categoryId": "cat_1"
}
```

**201**

``` json
{ "paymentId": "pay_1", "invoiceStatus": "PAID", "transactionId": "txn_3" }
```

### PATCH `/invoices/{id}`

### DELETE `/invoices/{id}` (**204**)

------------------------------------------------------------------------

## 11) Schedule (A pagar / A receber)

### GET `/schedule?from=YYYY-MM-DD&to=YYYY-MM-DD&kind=RECEIVABLE|PAYABLE|ALL`

Regras: - `RECEIVABLE`: invoices `OPEN/OVERDUE` + transactions
`INCOME PENDING` - `PAYABLE`: transactions `EXPENSE PENDING`

**200**

``` json
{
  "from": "2026-02-01",
  "to": "2026-02-28",
  "items": [
    { "date": "2026-02-15", "kind": "RECEIVABLE", "source": "INVOICE", "sourceId": "inv_1", "title": "Empresa X", "amountCents": 150000, "status": "OPEN" },
    { "date": "2026-02-20", "kind": "PAYABLE", "source": "TRANSACTION", "sourceId": "txn_10", "title": "Aluguel", "amountCents": 250000, "status": "PENDING" }
  ]
}
```

------------------------------------------------------------------------

## 12) Tax (Reserva de impostos)

### GET `/tax-rule`

**200**

``` json
{ "percentage": 0.06, "autoReserve": true }
```

### PUT `/tax-rule`

**Body**

``` json
{ "percentage": 0.06, "autoReserve": true }
```

### GET `/tax-reserve/summary?from=...&to=...`

**200**

``` json
{ "reservedCents": 12000, "recommendedCents": 15000, "paidTaxesCents": 0 }
```

### POST `/tax-reserve/payments`

Registrar pagamento de imposto (opcional: cria despesa).

**Body**

``` json
{
  "paymentDate": "2026-02-20",
  "amountCents": 12000,
  "method": "BANK_TRANSFER",
  "createExpenseTransaction": true,
  "accountId": "acc_1",
  "categoryId": "cat_tax"
}
```

**201**

``` json
{ "id": "taxpay_1", "expenseTransactionId": "txn_99" }
```

------------------------------------------------------------------------

## 13) Reporting (Dashboard e Relatórios)

### GET `/dashboard/summary?month=YYYY-MM`

Resumo do mês (padrão caixa).

**200**

``` json
{
  "month": "2026-02",
  "incomePaidCents": 250000,
  "expensePaidCents": 90000,
  "profitCents": 160000,
  "receivableOpenCents": 50000,
  "payablePendingCents": 20000,
  "taxReservedCents": 15000
}
```

### GET `/reports/by-category?from=...&to=...&type=EXPENSE&mode=CASH|COMPETENCE`

**200**

``` json
{
  "data": [
    { "categoryId": "cat_2", "categoryName": "Software", "totalCents": 3990 }
  ]
}
```

### GET `/reports/by-client?from=...&to=...&mode=CASH|COMPETENCE`

### GET `/reports/monthly-trend?months=12&mode=CASH|COMPETENCE`

------------------------------------------------------------------------
