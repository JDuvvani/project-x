# Technical Design Document: Personal Finance Tracker

| Field        | Value            |
| ------------ | ---------------- |
| Author       | [Your name]      |
| Status       | Draft            |
| Version      | 0.1              |
| Last updated | 23 December 2026 |

## Revision history

| Version | Date             | Change        |
| ------- | ---------------- | ------------- |
| 0.1     | 23 December 2026 | Initial draft |

## Contents

1. [Introduction](#1-introduction)
2. [Goals and scope](#2-goals-and-scope)
3. [Requirements](#3-requirements)
4. [System architecture](#4-system-architecture)
5. [Data design](#5-data-design)
6. [API design](#6-api-design)
7. [Detailed design](#7-detailed-design)
8. [Security and privacy](#8-security-and-privacy)
9. [Testing strategy](#9-testing-strategy)
10. [Deployment and operations](#10-deployment-and-operations)
11. [Alternatives considered](#11-alternatives-considered)
12. [Risks and open questions](#12-risks-and-open-questions)

## 1. Introduction

### 1.1 Purpose

This document describes how I will build v1 of my Personal Finance Tracker, a web app for budgeting and saving toward goals.

### 1.2 Background

I currently track my finances with my banking app, which is not built for tracking and has limited features, and with Notion, which is limited and has a UI I don't enjoy using.

### 1.3 Definitions

| Term          | Meaning                                                           |
| ------------- | ----------------------------------------------------------------- |
| Cycle         | A payday-to-payday budgeting period with a configurable start day |
| Limit         | The most I plan to spend in a category per cycle                  |
| Access token  | A short-lived JWT that authorizes API requests                    |
| Refresh token | A longer-lived, revocable token used to get new access tokens     |

## 2. Goals and scope

**Success:** every transaction is logged or imported weekly, and spending stays within budget.

**In scope for v1**

- Sign-up and sign-in for multiple users
- Manual transaction entry and CSV import
- Configurable cycle start day
- Category spending limits
- Rule-based categorization
- Basic reports
- Savings goals with manual contributions
- A hosted app that works on laptop and phone

**Out of scope for v1**

- Automatic bank sync
- PDF statement import
- Recurring transactions
- Native mobile app, offline use
- Multiple currencies (ZAR only)
- Shared or household budgets

## 3. Requirements

### 3.1 Functional

| ID   | Requirement                                                                         |
| ---- | ----------------------------------------------------------------------------------- |
| FR-1 | A user can register, verify their email, sign in, sign out and reset their password |
| FR-2 | A user can create, edit and delete transactions                                     |
| FR-3 | A user can preview, confirm and undo a CSV import                                   |
| FR-4 | A user can manage categories, categorization rules and limits                       |
| FR-5 | A user can set their cycle start day                                                |
| FR-6 | A user can see spent and remaining amounts per category for a cycle                 |
| FR-7 | A user can create savings goals and record contributions                            |
| FR-8 | A user can export their data and delete their account                               |

### 3.2 Non-functional

| ID    | Requirement                                             |
| ----- | ------------------------------------------------------- |
| NFR-1 | No user can read or change another user's data          |
| NFR-2 | Money calculations are exact                            |
| NFR-3 | Screens are designed for phone width first              |
| NFR-4 | The database is backed up daily and restores are tested |

User stories and acceptance criteria are tracked in Linear.

## 4. System architecture

The app is a modular monolith: one React app, one Express API and one PostgreSQL database. In production, a single Docker container serves the built React files and the API from the same origin.

```mermaid
flowchart TD
    B["Browser (laptop or phone)<br/>React + TypeScript"]
    subgraph C["Docker container: Node.js + Express"]
        M["Middleware<br/>JWT verification, validation, rate limits, CSRF"]
        F["Modules<br/>Auth, Transactions, Imports, Budgets, Goals, Reports"]
        D["Data access (Drizzle ORM)<br/>always filtered by user_id"]
        M --> F --> D
    end
    B -->|"HTTPS, JSON, JWT cookies"| M
    D -->|SQL| P[("PostgreSQL")]
    F -->|"Auth: verification and reset emails"| E["Email provider"]
```

### 4.1 Technology stack

| Layer      | Choice                                       |
| ---------- | -------------------------------------------- |
| Front end  | React, TypeScript, Vite                      |
| API        | Node.js, Express, TypeScript                 |
| Database   | PostgreSQL, Drizzle ORM                      |
| Validation | Zod schemas shared by front end and API      |
| Repository | Turborepo, PNPM workspaces                   |
| Runtime    | Docker, Docker Compose for local development |
| Tests      | Vitest, Supertest, Playwright                |

### 4.2 Repository layout

```text
apps/web          React app
apps/api          Express API
packages/db       Drizzle schema and migrations
packages/shared   Zod schemas, types, money and cycle logic
```

Each API module has routes (HTTP), a service (business rules) and data access (the only layer that touches the database).

## 5. Data design

| Table              | Key fields                                                                            | Notes                           |
| ------------------ | ------------------------------------------------------------------------------------- | ------------------------------- |
| users              | email, password_hash, email_verified_at, cycle_start_day                              | Email is unique                 |
| refresh_tokens     | user_id, token_hash, family_id, expires_at, revoked_at                                | One family per sign-in          |
| email_tokens       | user_id, token_hash, purpose, expires_at, used_at                                     | Verification and password reset |
| categories         | user_id, name, kind                                                                   | Income or expense               |
| transactions       | user_id, date, amount_cents, description, category_id, source, import_id, fingerprint | Negative is money out           |
| imports            | user_id, filename, status, row_count                                                  | Supports undo                   |
| category_rules     | user_id, match_text, category_id, priority                                            | First match wins                |
| category_limits    | user_id, category_id, limit_cents, effective_from                                     | Preserves past limits           |
| goals              | user_id, name, target_cents, target_date                                              |                                 |
| goal_contributions | user_id, goal_id, amount_cents, date                                                  |                                 |

- Every table also has an `id` primary key.
- Money is stored as integer cents.
- Transaction dates use the `DATE` type.
- `transactions` is indexed on `(user_id, date)`.

## 6. API design

JSON under `/api/v1`. Errors use the shape `{ code, message, fields? }`.

| Area         | Endpoints                                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Auth         | `POST /auth/register`, `/auth/verify-email`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/password-reset`, `/auth/password-reset/confirm` |
| Transactions | `GET, POST /transactions`; `PATCH, DELETE /transactions/:id`                                                                                        |
| Imports      | `POST /imports/preview`, `/imports/:id/confirm`; `DELETE /imports/:id`                                                                              |
| Budgets      | `GET, POST /categories`; `GET, POST /rules`; `PUT /categories/:id/limit`                                                                            |
| Goals        | `GET, POST /goals`; `POST /goals/:id/contributions`                                                                                                 |
| Reports      | `GET /reports/cycle?date=`                                                                                                                          |
| Account      | `PATCH /me`; `GET /me/export`; `DELETE /me`                                                                                                         |

All routes under `/auth` are public. `/auth/refresh` and `/auth/logout` rely on the refresh token cookie. Everything else requires a valid access token.

## 7. Detailed design

### 7.1 Authentication

- Passwords are hashed with Argon2id.
- Sign-in issues an access token (JWT, 15 minutes) and a refresh token (random value, 30 days), both in `HttpOnly`, `Secure`, `SameSite` cookies. The refresh cookie is limited to the `/api/v1/auth` path.
- Only a hash of each refresh token is stored.
- Each refresh replaces the token. If a replaced token is used again, the whole token family is revoked.
- The API accepts only the configured signing algorithm and checks the signature, expiry, issuer and audience.
- The access token carries the user ID and no personal details.
- Sign-out revokes the token family. Password reset revokes all of the user's refresh tokens. An access token already issued stays valid until it expires.
- The client makes one refresh request at a time, so parallel requests don't trigger reuse detection.

### 7.2 Budget cycle

A cycle runs from the start day to the day before the next start day. With a start day of 25, one cycle is 25 December to 24 January. If a month is too short for the start day, its last day is used. Cycles are calculated, not stored, using the `Africa/Johannesburg` time zone. Changing the start day recalculates past reports. Weekend and holiday payday shifts are not handled.

### 7.3 CSV import

1. The user uploads a file (maximum 2 MB).
2. A bank adapter parses the rows into a common shape and reports invalid rows.
3. Rules suggest categories and likely duplicates are flagged.
4. The user reviews the preview and confirms.
5. Accepted rows are saved in one database transaction.

Each row gets a fingerprint from its date, amount, cleaned description and occurrence number, unique per user. This keeps two identical purchases on one day while preventing overlapping files from adding them twice. Manual entries that match an imported row are flagged for review.

### 7.4 Categorization and budgets

Rules match text in the description, in priority order. A manually chosen category is never overwritten. Spent and remaining amounts are calculated on request.

## 8. Security and privacy

- Every query is scoped to the signed-in user, including referenced categories and goals.
- Inputs are validated at the API.
- Sign-in, refresh, password reset and uploads are rate limited.
- State-changing requests have CSRF protection.
- Uploaded files are discarded after parsing.
- Tokens, descriptions and amounts are kept out of logs.
- POPIA applies to personal information. Before public sign-up I will publish a privacy notice, support export and deletion, and check my obligations.

## 9. Testing strategy

| Level       | Coverage                                           |
| ----------- | -------------------------------------------------- |
| Unit        | Money, cycle dates, CSV parsing, categorization    |
| Integration | API, token rotation and revocation, data isolation |
| End-to-end  | Sign-up, import, budget view                       |

CI runs type checks, lint, tests and a build on every pull request.

## 10. Deployment and operations

- The container is hosted with a managed PostgreSQL database.
- Migrations run as a separate step before each release.
- Secrets, including the JWT signing key, are set as environment variables and never committed.
- Structured logs and a health check endpoint support troubleshooting.

## 11. Alternatives considered

| Decision       | Chosen                           | Alternative          | Trade-off                                                                                                                  |
| -------------- | -------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Authentication | JWT with rotating refresh tokens | Server-side sessions | Sessions are simpler and revoke immediately. JWT avoids a session lookup per request but needs refresh and rotation logic. |
| Architecture   | Modular monolith                 | Separate services    | One deployable is easier to build and run alone                                                                            |
| Bank data      | Manual entry and CSV             | Automatic bank sync  | Less convenient, much less to build                                                                                        |

## 12. Risks and open questions

| Item                           | Detail                                                  | Next step                                                                             |
| ------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Capitec CSV export (high risk) | It is unclear whether a personal account can export CSV | Check before building the importer. If not, add PDF import or start with manual entry |
| Hosting provider               | Not yet chosen                                          | Decide before first deployment                                                        |
| Email provider                 | Not yet chosen                                          | Decide before building authentication                                                 |
| Other banks                    | v1 has one adapter                                      | Consider column mapping later                                                         |
