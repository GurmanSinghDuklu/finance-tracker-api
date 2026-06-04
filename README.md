# Finance Tracker API Tests

Newman/Postman API test suite for the [Personal Finance Tracker](https://github.com/GurmanSinghDuklu/personal-finance-tracker) REST API. Built as a portfolio piece demonstrating SDET skills: test strategy, API testing, and CI/CD integration.

![API Tests](https://github.com/GurmanSinghDuklu/finance-tracker-api-tests/actions/workflows/api-tests.yml/badge.svg)

## Test Strategy

**17 tests across 3 categories:**

| Category | Count | What it verifies |
|----------|-------|-----------------|
| Happy Path | 7 | Correct status codes, response shapes, and data values for all CRUD operations |
| Validation Errors (400) | 7 | API rejects invalid input with per-field error messages |
| Not Found (404) | 3 | API returns structured errors for missing resources |

**Each test is fully independent.** Tests that require a specific transaction create one in the test script and delete it after assertions. No test depends on state left by another.

## Tech Stack

- [Newman](https://github.com/postmanlabs/newman) — Postman collection runner for the CLI
- [Postman Collection Format v2.1](https://schema.getpostman.com/json/collection/v2.1.0/docs/index.html)
- GitHub Actions — CI on every push and PR
- MongoDB 7 (service container in CI)
- Java 17 / Maven (Spring Boot app started in CI)

## Prerequisites (local)

- Node.js 18+
- MongoDB running on `localhost:27017`
- Personal Finance Tracker API running on `localhost:8080`

Start the API:
```bash
cd /path/to/personal-finance-tracker
mvn spring-boot:run
```

## Running Locally

```bash
npm install
npm test
```

Or with explicit environment:
```bash
npx newman run collections/finance-tracker.postman_collection.json \
  --environment environments/local.postman_environment.json \
  --reporters cli
```

## Running in CI

Tests run automatically on every push and PR to `main` via GitHub Actions. The workflow:

1. Starts a MongoDB service container
2. Clones and starts the Spring Boot app
3. Waits for port 8080 to be ready
4. Runs the full Newman collection

View results in the **Actions** tab on GitHub.

## Collection Structure

```
Finance Tracker API
├── Transactions - Happy Path
│   ├── GET /api/transactions
│   ├── POST /api/transactions
│   ├── GET /api/transactions/:id
│   ├── GET /api/transactions/category/:category
│   ├── GET /api/transactions/summary
│   ├── PUT /api/transactions/:id
│   └── DELETE /api/transactions/:id
├── Transactions - Validation Errors (400)
│   ├── POST missing description
│   ├── POST missing amount
│   ├── POST negative amount
│   ├── POST missing type
│   ├── POST missing category
│   ├── POST missing date
│   └── PUT with invalid body
└── Transactions - Not Found (404)
    ├── GET unknown id
    ├── PUT unknown id
    └── DELETE unknown id
```

## Environment Files

| File | baseUrl | Usage |
|------|---------|-------|
| `environments/local.postman_environment.json` | `http://localhost:8080` | Local development |
| `environments/ci.postman_environment.json` | `http://localhost:8080` | GitHub Actions |
