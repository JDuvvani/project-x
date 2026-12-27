# Personal Finance Tracker

## 1. Introduction

### 1.1 Purpose

This document outlines the architectural plan for the Minimum Viable Product (MVP) of the Finance Tracker App. It's intended for the project's development team, stakeholders, and future architects. It will guide the initial development and future enhancements.

### 1.2 Scope

The architecture covers the MVP of the Finance Tracker App, focusing on user account management, manual transaction entry, category spending limits, payday-to-payday cycles with a settable start day, and basic reports.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term           | Meaning                                                            |
| -------------- | ------------------------------------------------------------------ |
| Cycle          | A budget period running from one payday to the day before the next |
| Category limit | The most a user plans to spend on a category in one cycle          |
| Rule           | A text match that assigns a category to a transaction              |
| SPA            | Single-page application                                            |
| REST           | Representational State Transfer, the API style                     |
| JWT            | JSON Web Token, used for authentication                            |
| ORM            | Object-relational mapper                                           |
| CSV            | Comma-separated values                                             |
| POPIA          | Protection of Personal Information Act (South Africa)              |

### 1.4 References

- [Capitec statement conversion guide](https://invoicedataextraction.com/blog/capitec-bank-statement-to-excel) (third party, relevant to risk R1)
- Linear workspace for user stories and acceptance criteria

### 1.5 Overview

The document proceeds to detail the architectural style, system stakeholders and concerns, a high-level system overview, architectural strategies, system architecture, key decisions, quality attributes, risks, and technical debt.

## 2. Architectural Representation

### 2.1 Architectural Style and Rationale

The system will use a Monolithic Architectural Style for the MVP, in a client-server arrangement: a React single-page app talks over HTTPS to one Express REST API backed by PostgreSQL. I am a solo developer with 17 to 20 hours a week, so one deployable backend keeps operations simple. Clear module boundaries let me change one area without breaking others. Given the scope and scale at this stage, a monolithic approach is cost-effective and straightforward to implement.

## 3. System Stakeholders and Concerns

### 3.1 Stakeholders

| Stakeholder | Interests and concerns                                            |
| ----------- | ----------------------------------------------------------------- |
| Developer   | Maintainable code, learning professional practice, finishing MVP  |
| User        | Quick transaction input, clear view of budget, pleasant interface |

### 3.2 System Concerns

- **Security and privacy**: financial data must be visible only to its owner.
- **Correctness**: totals must be exact and imports must not duplicate transactions.
- **Usability**: weekly logging must be quick on a phone or laptop.
- **Performance and scalability**: responsive pages for a small user base, with room to grow.
- **Cost**: hosting should stay cheap.

## 4. System Overview

### 4.1 High-Level Description

A user registers, sets their cycle start day, creates categories and limits, then adds transactions. Rules categorise them, and the user corrects any that are wrong. Reports show spending against each limit for the current and past cycles.

Success means every transaction is logged and spending stays within budget.

The components are the web client, the API, the database, and a shared package of types and validation schemas.

## 5. Architectural Strategies

### 5.1 Key Strategies

| Strategy                                                 | Concern addressed            |
| -------------------------------------------------------- | ---------------------------- |
| TypeScript end to end with shared schemas (Zod proposed) | Correctness, maintainability |
| Every query scoped to the signed-in user’s ID            | Privacy                      |
| Money stored as integer cents, ZAR only                  | Exact totals                 |
| Responsive, mobile-friendly layout                       | Use on phone and laptop      |
| Docker for local and deployed environments               | Consistency                  |

## 6. System Architecture

### 6.1 Overview of Layers/Modules

The system has four layers. Requests pass down through them in order, and each layer depends only on the one below.

| Layer          | Responsibility                                                     | Technology and location                   |
| -------------- | ------------------------------------------------------------------ | ----------------------------------------- |
| Presentation   | Screens, forms, navigation and calls to the API                    | React SPA, `apps/web`                     |
| API            | HTTP routes, authentication checks and request validation          | Express, `apps/api`                       |
| Business logic | Budget cycles, category limits, categorisation and reporting rules | TypeScript services, `apps/api`           |
| Data           | Queries scoped to the signed-in user, and persistent storage       | Drizzle ORM and PostgreSQL, `packages/db` |

Shared types and validation schemas (`packages/shared`) are used by the presentation and API layers. Error handling and logging apply across the backend.

**Cycle rule**: a cycle starts on the chosen day and ends the day before the next start. If a month lacks that day, the cycle starts on the month’s last day. Weekend and holiday payday shifts are not handled in MVP.

### 6.2 Component Diagrams

### System overview

```mermaid
flowchart TB
    user["User (phone or laptop)"]
    web["Presentation<br/>React SPA"]
    subgraph api["Express API"]
        routes["API layer<br/>routes and middleware"]
        services["Business logic<br/>services"]
        data["Data access<br/>Drizzle repositories"]
        routes --> services --> data
    end
    db[("PostgreSQL")]

    user --> web
    web -->|"HTTPS / JSON"| routes
    data -->|"SQL"| db
```

### API components

```mermaid
flowchart LR
    web["React SPA"] --> mw["Auth and validation middleware"]

    mw --> auth["Auth"]
    mw --> users["Users and settings"]
    mw --> tx["Transactions"]
    mw --> cats["Categories and rules"]
    mw --> budgets["Budgets"]
    mw --> reports["Reports"]

    tx -->|"apply rules"| cats
    budgets -->|"cycle start day"| users
    budgets -->|"spend per category"| tx
    reports --> budgets
    reports --> tx

    auth --> repo["Repositories"]
    users --> repo
    tx --> repo
    cats --> repo
    budgets --> repo
    reports --> repo
    repo --> db[("PostgreSQL")]
```

### Authentication components

```mermaid
flowchart LR
    subgraph browser["Browser"]
        spa["React SPA<br/>access token in memory"]
        cookie["HttpOnly cookie<br/>refresh token"]
    end
    subgraph server["Express API"]
        routes["Auth routes<br/>register, sign in, refresh, sign out"]
        service["Auth service<br/>password hashing, token issue and rotation"]
        guard["JWT middleware"]
        protected["Protected routes"]
    end
    db[("users, auth and refresh_tokens")]

    spa -->|"credentials"| routes
    cookie -->|"sent on refresh and sign out"| routes
    routes --> service
    service --> db
    routes -->|"access token and cookie"| browser
    spa -->|"access token"| guard
    guard --> protected
```

### Repository packages

```mermaid
flowchart TD
    web["apps/web"] --> shared["packages/shared<br/>types and validation schemas"]
    api["apps/api"] --> shared
    api --> dbpkg["packages/db<br/>schema, migrations, client"]
    dbpkg --> pg[("PostgreSQL")]
```

### 6.3 Database Design

PostgreSQL, accessed through Drizzle ORM. This is a proposed schema for the MVP.

```mermaid
erDiagram
    users ||--|| auth : "signs in with"
    users ||--o{ refresh_tokens : has
    users ||--o{ categories : owns
    users ||--o{ transactions : records
    users ||--o{ rules : defines
    users ||--o{ category_limits : sets
    categories |o--o{ transactions : classifies
    categories ||--o{ rules : "assigned by"
    categories ||--o{ category_limits : "limited by"

    users {
        uuid id PK
        text email UK
        smallint cycle_start_day "1 to 31"
        timestamptz created_at
        timestamptz updated_at
    }
    auth {
        uuid id PK
        uuid user_id FK,UK
        text provider "local for now"
        text provider_user_id "nullable"
        text password_hash "nullable"
        timestamptz created_at
        timestamptz updated_at
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        text token_hash UK
        timestamptz expires_at
        timestamptz revoked_at "nullable"
        timestamptz created_at
        timestamptz updated_at
    }
    categories {
        uuid id PK
        uuid user_id FK
        text name "unique per user"
        text kind "income or expense"
        timestamptz created_at
        timestamptz updated_at
    }
    transactions {
        uuid id PK
        uuid user_id FK
        uuid category_id FK "nullable"
        date date
        text description
        bigint amount_cents "signed, negative is spending"
        timestamptz created_at
        timestamptz updated_at
    }
    rules {
        uuid id PK
        uuid user_id FK
        uuid category_id FK
        text match_text
        integer priority "lowest applies first"
        timestamptz created_at
        timestamptz updated_at
    }
    category_limits {
        uuid id PK
        uuid user_id FK
        uuid category_id FK
        date cycle_start
        bigint amount_cents "zero or more"
        timestamptz created_at
        timestamptz updated_at
    }
```

### Constraints

| Table                                | Constraint                                                                                                                    |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| users                                | `email` unique, stored in lower case. `cycle_start_day` between 1 and 31                                                      |
| auth                                 | `user_id` unique. Unique on (`provider`, `provider_user_id`). `password_hash` required when `provider` is `local`             |
| categories                           | Unique on (`user_id`, `name`). Unique on (`user_id`, `id`) to support the ownership keys below                                |
| transactions, rules, category_limits | Foreign key (`user_id`, `category_id`) references `categories` (`user_id`, `id`), so a row cannot use another user's category |
| category_limits                      | Unique on (`user_id`, `category_id`, `cycle_start`). `amount_cents` zero or more                                              |

### Indexes

- `transactions (user_id, date)` for cycle views and reports.
- `transactions (user_id, category_id, date)` for spend per category.
- `refresh_tokens (user_id)` for revoking a user's sessions.

### Deletion rules

- Deleting a user removes all of their rows.
- Deleting a category removes its rules and limits. The application first sets `category_id` to null on its transactions, in the same database transaction.

## 7. Key Architectural Decisions

### 7.1 Decision Log

| ID  | Decision                                                                                           | Rationale                                        | Status   |
| --- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------ | -------- |
| D1  | Modular monolith                                                                                   | Simple for one developer                         | Proposed |
| D2  | React and TypeScript                                                                               | Typed, widely used UI stack                      | Accepted |
| D3  | Node.js and Express REST API                                                                       | One language across the stack                    | Accepted |
| D4  | PostgreSQL with Drizzle ORM                                                                        | Relational data with typed queries               | Accepted |
| D5  | Turborepo and PNPM                                                                                 | Shared code in one repository                    | Accepted |
| D6  | Docker                                                                                             | Repeatable environments                          | Accepted |
| D7  | JWT authentication                                                                                 | My chosen auth method                            | Accepted |
| D8  | Short-lived access token in memory, rotating refresh token in an HttpOnly, Secure, SameSite cookie | Limits token theft and allows revocation         | Proposed |
| D9  | No CSV import, manual entry only                                                                   | Keeps MVP scope small                            | Accepted |
| D10 | Integer cents for money                                                                            | Avoids floating-point errors                     | Proposed |
| D11 | Credentials stored in a separate auth table                                                        | Eases a later move to a third-party auth service | Accepted |

## 8. Quality Attributes

### 8.1 Performance

Targets: most API responses under 500 ms. Indexes, pagination and database-side aggregation support this.

### 8.2 Scalability

Access tokens are verified without server-side sessions, so more API instances can be added later. A managed database can be resized. Caching and background jobs wait until measurements show a need.

### 8.3 Security

- Passwords hashed with Argon2id.
- Authorisation on every request, with tests proving one user cannot reach another’s data.
- Input validation, parameterised queries, rate limiting on auth routes, CSRF protection for cookie-based refresh.
- Secrets in environment variables, and no financial data in logs.
- POPIA: a privacy notice, data minimisation, account deletion and a plan for reporting breaches, reviewed before public sign-up.

### 8.4 Maintainability

Module boundaries, shared types, linting and formatting, versioned database migrations, and CI running type checks and tests. Unit tests cover cycle dates, money, parsing and rules. Integration tests cover API routes. A few end-to-end tests cover sign-up, import and budget view.

## 9. Risks and Technical Debt

### 9.1 Identified Risks

| ID  | Risk                  | Impact                                       | Mitigation                                      |
| --- | --------------------- | -------------------------------------------- | ----------------------------------------------- |
| R1  | Data exposure         | Severe loss of user trust and legal exposure | Controls in 8.3 before inviting others          |
| R2  | Scope creep           | MVP slips                                    | Hold to the scope in 1.2                        |
| R3  | Manual logging lapses | Success measure missed                       | Fast entry and import, show date of last import |

### 9.2 Technical Debt

Accepted for MVP, to revisit afterwards: csv import, single currency, no background jobs, no recurring transactions, no payday shifting for weekends, and simple text-match rules.

## 10. Appendices

### 10.1 Glossary

| Term             | Meaning                                                    |
| ---------------- | ---------------------------------------------------------- |
| Migration        | A versioned change to the database schema                  |
| Modular monolith | One deployable application split into clear modules        |
| Refresh token    | A longer-lived credential used to obtain new access tokens |

### 10.2 Index

| Topic          | Sections      |
| -------------- | ------------- |
| Authentication | 6.1, 7.1, 8.3 |
| Budget cycles  | 1.3, 6.1, 6.3 |
| Database       | 6.3, 8.2      |
| Privacy        | 3.2, 8.3, 9.1 |

### 10.3 Revision History

| Version | Date             | Changes     |
| ------- | ---------------- | ----------- |
| 0.1     | 24 December 2026 | First draft |
