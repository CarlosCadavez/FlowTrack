# Data Model --- Freelancer Finance (MVP)

Logical data model for PostgreSQL + Prisma.

------------------------------------------------------------------------

## Core Principles

-   Multi-tenant by `userId`
-   Monetary values stored in cents (`amountCents`)
-   Timestamps: `createdAt`, `updatedAt`

------------------------------------------------------------------------

## User

-   id (PK)
-   name
-   email (unique)
-   passwordHash
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## Account

-   id (PK)
-   userId (FK)
-   name
-   type (BANK \| CASH \| CARD \| TAX)
-   initialBalanceCents
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## Category

-   id (PK)
-   userId (FK)
-   name
-   type (INCOME \| EXPENSE)
-   isDefault
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## Client

-   id (PK)
-   userId (FK)
-   name
-   email
-   phone
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## Project

-   id (PK)
-   userId (FK)
-   clientId (FK)
-   name
-   status (ACTIVE \| COMPLETED \| PAUSED)
-   budgetCents
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## Transaction

-   id (PK)
-   userId (FK)
-   accountId (FK)
-   categoryId (FK)
-   clientId (FK, nullable)
-   projectId (FK, nullable)
-   type (INCOME \| EXPENSE \| TRANSFER)
-   status (PENDING \| PAID)
-   amountCents
-   date (cash basis)
-   competenceDate (optional)
-   description
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## Invoice

-   id (PK)
-   userId (FK)
-   clientId (FK)
-   totalCents
-   dueDate
-   status (OPEN \| PAID \| OVERDUE \| PARTIAL)
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## InvoiceItem

-   id (PK)
-   invoiceId (FK)
-   description
-   amountCents

------------------------------------------------------------------------

## InvoicePayment

-   id (PK)
-   invoiceId (FK)
-   paymentDate
-   amountCents
-   method (PIX \| BANK_TRANSFER \| CASH \| CARD)
-   createdAt

------------------------------------------------------------------------

## TaxRule

-   id (PK)
-   userId (unique FK)
-   percentage
-   autoReserve
-   createdAt
-   updatedAt

------------------------------------------------------------------------

## TaxReserveEntry

-   id (PK)
-   userId (FK)
-   transactionId (FK, nullable)
-   amountCents
-   date
-   createdAt

------------------------------------------------------------------------

## Attachment

-   id (PK)
-   userId (FK)
-   ownerType (TRANSACTION \| INVOICE \| INVOICE_PAYMENT)
-   ownerId
-   url
-   mimeType
-   sizeBytes
-   createdAt

------------------------------------------------------------------------
