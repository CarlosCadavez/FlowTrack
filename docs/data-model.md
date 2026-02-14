# Data Model --- Financeiro para Autônomos (MVP)

Este documento descreve o **modelo de dados** em nível lógico para o
MVP. A implementação sugerida é **PostgreSQL + Prisma**.

------------------------------------------------------------------------

## 1) Princípios do Modelo

-   Multitenancy simples: todas as tabelas pertencem a um `userId`.
-   Valores monetários em **centavos** (inteiro): `amountCents`.
-   Datas em ISO; persistência em `date` (DATE) ou `timestamp` conforme
    necessidade.
-   Campos `createdAt` e `updatedAt` em tabelas principais.

------------------------------------------------------------------------

## 2) Tabelas e Campos (MVP)

### 2.1 User

**user** - `id` (PK) - `name` - `email` (unique) - `passwordHash` -
`createdAt` - `updatedAt`

------------------------------------------------------------------------

### 2.2 Account

**account** - `id` (PK) - `userId` (FK → user.id) - `name` - `type`
(enum: `BANK | CASH | CARD | TAX`) - `initialBalanceCents` (default 0) -
`createdAt` - `updatedAt`

Índices: - `(userId)`

------------------------------------------------------------------------

### 2.3 Category

**category** - `id` (PK) - `userId` (FK) - `name` - `type` (enum:
`INCOME | EXPENSE`) - `isDefault` (bool) - `createdAt` - `updatedAt`

Índices: - `(userId, type)`

------------------------------------------------------------------------

### 2.4 Client

**client** - `id` (PK) - `userId` (FK) - `name` - `email` (nullable) -
`phone` (nullable) - `createdAt` - `updatedAt`

Índices: - `(userId)` - `(userId, name)` (opcional)

------------------------------------------------------------------------

### 2.5 Project

**project** - `id` (PK) - `userId` (FK) - `clientId` (FK → client.id) -
`name` - `status` (enum: `ACTIVE | COMPLETED | PAUSED`) - `budgetCents`
(nullable) - `createdAt` - `updatedAt`

Índices: - `(userId)` - `(clientId)`

------------------------------------------------------------------------

### 2.6 Transaction

**transaction** - `id` (PK) - `userId` (FK) - `accountId` (FK →
account.id) - `categoryId` (FK → category.id) - `clientId` (nullable FK
→ client.id) - `projectId` (nullable FK → project.id) - `type` (enum:
`INCOME | EXPENSE | TRANSFER`) - `status` (enum: `PENDING | PAID`) -
`amountCents` (int, \> 0) - `date` (DATE) --- caixa - `competenceDate`
(nullable DATE) --- competência (p/ relatórios) - `description`
(nullable) - `notes` (nullable)

Recorrência / parcelamento (MVP): - `isRecurring` (bool default false) -
`recurrenceRule` (nullable string; ex: RRULE simplificada) -
`installmentGroupId` (nullable string) - `installmentNumber` (nullable
int) - `totalInstallments` (nullable int)

Auditoria: - `createdAt` - `updatedAt`

Índices: - `(userId, date)` - `(userId, status)` - `(userId, type)` -
`(userId, categoryId)` - `(userId, clientId)` - `(userId, projectId)`

------------------------------------------------------------------------

### 2.7 Invoice

**invoice** - `id` (PK) - `userId` (FK) - `clientId` (FK) -
`totalCents` - `dueDate` (DATE) - `status` (enum:
`OPEN | PAID | OVERDUE | PARTIAL`) - `notes` (nullable) - `shareToken`
(nullable; para link compartilhável) - `createdAt` - `updatedAt`

Índices: - `(userId, dueDate)` - `(userId, status)` - `(clientId)`

------------------------------------------------------------------------

### 2.8 InvoiceItem

**invoice_item** - `id` (PK) - `invoiceId` (FK → invoice.id) -
`description` - `amountCents`

Índices: - `(invoiceId)`

------------------------------------------------------------------------

### 2.9 InvoicePayment

**invoice_payment** - `id` (PK) - `invoiceId` (FK) - `paymentDate`
(DATE) - `amountCents` - `method` (enum:
`PIX | BANK_TRANSFER | CASH | CARD`) - `createdAt`

Índices: - `(invoiceId)` - `(paymentDate)`

------------------------------------------------------------------------

### 2.10 TaxRule

**tax_rule** - `id` (PK) - `userId` (unique FK → user.id) - `percentage`
(decimal; ex: 0.06) - `autoReserve` (bool) - `createdAt` - `updatedAt`

------------------------------------------------------------------------

### 2.11 TaxReserveEntry (recomendado)

Registra reservas calculadas para auditoria.

**tax_reserve_entry** - `id` (PK) - `userId` (FK) - `transactionId`
(nullable FK → transaction.id) --- origem (receita) - `invoicePaymentId`
(nullable FK → invoice_payment.id) --- origem alternativa -
`amountCents` - `date` (DATE) --- data em que reservou - `createdAt`

Índices: - `(userId, date)` - `(userId, transactionId)`

------------------------------------------------------------------------

### 2.12 Attachment

**attachment** - `id` (PK) - `userId` (FK) - `ownerType` (enum:
`TRANSACTION | INVOICE | INVOICE_PAYMENT`) - `ownerId` (string) -
`url` - `mimeType` - `sizeBytes` - `checksum` (nullable) - `createdAt`

Índices: - `(userId, ownerType, ownerId)`

------------------------------------------------------------------------

## 3) Regras Derivadas e Agregações

-   **Invoice status OVERDUE**: derivado se `status=OPEN` e
    `dueDate < hoje`
-   **Profit (caixa)**:
    `SUM(INCOME PAID) - SUM(EXPENSE PAID) - taxReserved`
-   **A receber**: `invoices OPEN/OVERDUE + transactions INCOME PENDING`
-   **A pagar**: `transactions EXPENSE PENDING`

------------------------------------------------------------------------

## 4) Notas de Implementação (Prisma)

-   Use `@@index([userId, date])` e índices por filtros frequentes.
-   Garanta integridade referencial (FKs) e `ON DELETE` apropriado:
    -   Deletar cliente/projeto: preferir **soft delete** ou bloquear se
        houver transações
-   Para `shareToken`: gerar token aleatório forte e único.

------------------------------------------------------------------------
