# Architecture --- Financeiro para Autônomos (MVP)

Este documento descreve o **High Level Design (HLD)** do produto
**Financeiro para Autônomos/Freelancers**, no formato **monólito
modular** (NestJS) dentro de um **monorepo**.

------------------------------------------------------------------------

## 1) Objetivos Arquiteturais

-   **Velocidade de entrega (solo dev)** com estrutura escalável
-   **Consistência de regras financeiras** (lucro, caixa vs competência,
    reserva de impostos)
-   **Baixa complexidade operacional** (evitar microserviços no MVP)
-   **Evolução incremental** para integrações (Open Banking, NFS-e) no
    futuro

------------------------------------------------------------------------

## 2) Visão de Alto Nível

### 2.1 Monorepo

    /apps
      /backend   (NestJS API)
      /frontend  (Web/PWA)
    /docs
    /infra

### 2.2 Componentes

-   **Frontend** (Web/PWA): dashboard, lançamentos, cobranças, agenda,
    impostos, relatórios
-   **Backend** (API REST): auth, core financeiro, billing, relatórios,
    importação
-   **PostgreSQL**: dados transacionais
-   **Object Storage (S3/compatível)**: anexos (recibos, comprovantes)
-   **(Opcional Fase 2) Redis + Queue**: notificações e jobs (e.g.,
    lembretes, importação assíncrona)

------------------------------------------------------------------------

## 3) Arquitetura do Backend (Monólito Modular)

### 3.1 Organização por Domínio

-   `auth` --- cadastro/login/refresh/logout
-   `users` --- perfil básico
-   `finance` --- transactions, categories, accounts
-   `clients` --- clientes
-   `projects` --- projetos
-   `billing` --- invoices, payments
-   `schedule` --- a receber/a pagar (agregação)
-   `tax` --- tax rule e reserva
-   `reporting` --- agregações e relatórios
-   `imports` --- importação CSV e regras simples
-   `attachments` --- upload e vínculo de arquivos

### 3.2 Estrutura interna sugerida (por módulo)

-   `controller` --- endpoints HTTP (thin controllers)
-   `service` --- regras de negócio
-   `repository` --- acesso ao Prisma/DB encapsulado
-   `dto`/`schemas` --- validação e contratos
-   `tests` --- unit/integration mínimos

------------------------------------------------------------------------

## 4) Fluxos Principais

### 4.1 Registrar Transação (Receita/Despesa)

1.  FE envia `POST /transactions`
2.  API valida payload (DTO/schema)
3.  Persiste em `Transaction`
4.  Retorna `id`
5.  Dashboard e relatórios usam agregações por período

### 4.2 Criar Cobrança e Marcar Pagamento

1.  FE cria cobrança `POST /invoices`
2.  API cria `Invoice` + `InvoiceItem(s)`
3.  Quando usuário registra pagamento: `POST /invoices/{id}/payments`
4.  API cria `InvoicePayment`
5.  **Se `createTransaction=true`**, API cria
    `Transaction (INCOME, PAID)` associada a cliente/projeto
6.  Se `tax.autoReserve=true`, gera reserva (ver fluxo 4.3)

### 4.3 Reserva Automática de Impostos

1.  Usuário marca receita como **PAID** (ou via pagamento da fatura)
2.  API calcula `reserve = amount * percentage`
3.  Reserva é aplicada como:
    -   **(MVP simples)**: evento contábil lógico (agregado no
        reporting), e/ou
    -   **(MVP completo)**: transação interna tipo `TAX_RESERVE` ou
        `TRANSFER` para conta "Impostos"

> Recomendação MVP: persistir **TaxReserveEntry** (tabela leve) para
> auditoria e relatórios.

### 4.4 Agenda (A pagar / A receber)

Agrega: - `Invoices` com status `OPEN/OVERDUE` - `Transactions`
`PENDING` (INCOME e EXPENSE) e retorna por data entre `from/to`.

------------------------------------------------------------------------

## 5) Dados e Consistência

### 5.1 Fonte de Verdade

-   PostgreSQL é o **source of truth** para transações e cobranças.
-   Relatórios devem ser **determinísticos** por filtros de período e
    modo (caixa/competência).

### 5.2 Caixa vs Competência

-   `date` (caixa): quando pagou/recebeu
-   `competenceDate` (competência): mês de referência (opcional)
-   No MVP:
    -   Dashboard padrão em **caixa**
    -   Relatórios podem alternar caixa/competência

------------------------------------------------------------------------

## 6) Segurança

-   JWT Access + Refresh
-   Hash seguro de senha (argon2/bcrypt)
-   Rate limit em login e endpoints sensíveis
-   Validação global (DTO/schema)
-   Logs sem dados sensíveis
-   Armazenamento de anexos com URLs expiráveis (presigned) quando
    possível

------------------------------------------------------------------------

## 7) Observabilidade (mínimo)

-   `GET /health`
-   Request id (correlation id)
-   Logs estruturados (level, requestId, userId)
-   Métricas simples (Fase 2): latência, erros, jobs

------------------------------------------------------------------------

## 8) Deploy e Ambientes

-   **Local**: docker-compose (Postgres)
-   **Staging**: ambiente de validação
-   **Production**: deploy com migrações controladas

Pipeline sugerido: 1. Build 2. Test 3. Migrate 4. Deploy 5. Smoke test

------------------------------------------------------------------------

## 9) Evolução (Fase 2+)

-   Jobs/Queue: lembretes, importação assíncrona, reprocessamento
-   Integrações: Open Banking, gateways de pagamento, emissão fiscal
    (NFS-e)
-   Multi-tenant (Workspace) e permissões
-   App mobile nativo (se necessário)

------------------------------------------------------------------------
