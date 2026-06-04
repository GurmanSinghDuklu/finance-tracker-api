# API Test Suite Design — Finance Tracker

**Date:** 2026-06-04  
**Project:** `finance-tracker-api-tests`  
**Target API:** Personal Finance Tracker (Spring Boot 3, MongoDB)

---

## Overview

A standalone Newman/Postman API test suite for the Personal Finance Tracker REST API, structured as a portfolio piece demonstrating SDET skills. Tests run locally via Newman and automatically in CI via GitHub Actions on every push and PR.

---

## Repo Structure

```
finance-tracker-api-tests/
├── collections/
│   └── finance-tracker.postman_collection.json
├── environments/
│   ├── local.postman_environment.json
│   └── ci.postman_environment.json
├── .github/
│   └── workflows/
│       └── api-tests.yml
├── package.json
└── README.md
```

No build step. No `src/` directory. Pure test artefact repo.

---

## Test Strategy

### Independence

Every test is fully self-contained:
- A **pre-request script** creates a transaction via POST and stores the returned `id` in a collection variable.
- The test runs against that specific resource.
- A **post-response script** deletes the created transaction.

No test depends on the state left by another. Any test can run in isolation or be skipped without breaking others.

### Categories

**Happy Path** — verifies correct behaviour under valid input:
- Correct HTTP status codes (200, 201, 204)
- Response body shape (required fields present)
- Response data matches what was sent

**Validation Errors (400)** — verifies the API rejects bad input correctly:
- Missing required fields (description, amount, type, category, date)
- Invalid values (negative amount)
- Response includes `fieldErrors` map with the correct field name

**Not Found (404)** — verifies the API handles missing resources correctly:
- GET, PUT, DELETE against a non-existent ID
- Response includes `message` field with meaningful text

---

## Collection Structure

```
Finance Tracker API
├── Transactions - Happy Path
│   ├── GET /api/transactions - 200, array
│   ├── POST /api/transactions - 201, created object
│   ├── GET /api/transactions/:id - 200, correct object
│   ├── GET /api/transactions/category/:category - 200, filtered array
│   ├── GET /api/transactions/summary - 200, totalIncome/totalExpenses/netBalance
│   ├── PUT /api/transactions/:id - 200, updated object
│   └── DELETE /api/transactions/:id - 204
├── Transactions - Validation Errors (400)
│   ├── POST missing description
│   ├── POST missing amount
│   ├── POST negative amount
│   ├── POST missing type
│   ├── POST missing category
│   ├── POST missing date
│   └── PUT with invalid body
└── Transactions - Not Found (404)
    ├── GET /api/transactions/nonexistent-id
    ├── PUT /api/transactions/nonexistent-id
    └── DELETE /api/transactions/nonexistent-id
```

Total: 17 tests.

---

## Environment Files

| File | `baseUrl` | Purpose |
|------|-----------|---------|
| `local.postman_environment.json` | `http://localhost:8080` | Manual runs from dev machine |
| `ci.postman_environment.json` | `http://localhost:8080` | GitHub Actions (app runs on same host) |

Switch environments by passing `--environment environments/<file>` to Newman.

---

## GitHub Actions Workflow

Triggers on: push and pull_request to `main`.

Steps:
1. Checkout test repo
2. Start MongoDB 7 service container
3. Checkout `GurmanSinghDuklu/personal-finance-tracker` (public repo, no credentials needed)
4. Set `JAVA_HOME` to Java 17, start Spring Boot app in background
5. Wait for port 8080 to be ready (poll with `curl`, timeout 60s)
6. `npm install` (installs Newman)
7. Run Newman against `ci` environment
8. Job fails if any assertion fails

---

## Newman CLI

```bash
npx newman run collections/finance-tracker.postman_collection.json \
  --environment environments/local.postman_environment.json \
  --reporters cli
```

Or via npm script:

```bash
npm test
```
