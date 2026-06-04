# API Test Suite Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a standalone Newman/Postman API test suite for the Personal Finance Tracker REST API with 17 independent tests across happy path, validation error, and 404 categories, runnable locally and in GitHub Actions CI.

**Architecture:** A single Postman collection with three test folders, each test fully independent via pre/post-request scripts that create and delete their own test data. Two environment files (local and CI) parameterise the base URL. Newman runs the collection from the command line; GitHub Actions spins up MongoDB and the Spring Boot app before running Newman.

**Tech Stack:** Newman 6.x, Postman Collection Format v2.1, GitHub Actions, MongoDB 7 (service container), Java 17 / Maven (Spring Boot app started in CI), Node.js / npm

---

## File Map

| File | Responsibility |
|------|---------------|
| `collections/finance-tracker.postman_collection.json` | All 17 tests with pre/post scripts |
| `environments/local.postman_environment.json` | baseUrl for local runs |
| `environments/ci.postman_environment.json` | baseUrl for CI runs |
| `package.json` | Newman dependency + `npm test` script |
| `.github/workflows/api-tests.yml` | CI workflow |
| `README.md` | Portfolio-facing documentation |

---

## Task 1: Scaffold the repo

**Files:**
- Create: `package.json`
- Create: `environments/local.postman_environment.json`
- Create: `environments/ci.postman_environment.json`
- Create: `.gitignore`

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "finance-tracker-api-tests",
  "version": "1.0.0",
  "description": "Newman API test suite for the Personal Finance Tracker REST API",
  "scripts": {
    "test": "newman run collections/finance-tracker.postman_collection.json --environment environments/local.postman_environment.json --reporters cli"
  },
  "devDependencies": {
    "newman": "^6.1.0"
  }
}
```

- [ ] **Step 2: Create `environments/local.postman_environment.json`**

```json
{
  "id": "env-local",
  "name": "local",
  "values": [
    {
      "key": "baseUrl",
      "value": "http://localhost:8080",
      "enabled": true
    }
  ],
  "_postman_variable_scope": "environment"
}
```

- [ ] **Step 3: Create `environments/ci.postman_environment.json`**

```json
{
  "id": "env-ci",
  "name": "ci",
  "values": [
    {
      "key": "baseUrl",
      "value": "http://localhost:8080",
      "enabled": true
    }
  ],
  "_postman_variable_scope": "environment"
}
```

- [ ] **Step 4: Create `.gitignore`**

```
node_modules/
```

- [ ] **Step 5: Install Newman**

```bash
cd /Users/mandeepduklu/Projects/finance-tracker-api-tests
npm install
```

Expected output: `added N packages` with no errors. `node_modules/` and `package-lock.json` are created.

- [ ] **Step 6: Commit**

```bash
git add package.json package-lock.json environments/ .gitignore
git commit -m "feat: scaffold repo with Newman and environment files"
```

---

## Task 2: Create the Postman collection — Happy Path tests

**Files:**
- Create: `collections/finance-tracker.postman_collection.json`

This task creates the collection with the 7 happy path tests. Each test that needs a specific transaction uses a pre-request script to POST one and a test script to DELETE it after assertions.

- [ ] **Step 1: Create `collections/finance-tracker.postman_collection.json`**

```json
{
  "info": {
    "name": "Finance Tracker API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Transactions - Happy Path",
      "item": [
        {
          "name": "GET /api/transactions - returns 200 and array",
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 200', () => pm.response.to.have.status(200));",
                  "pm.test('Response is an array', () => {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.be.an('array');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "url": "{{baseUrl}}/api/transactions"
          }
        },
        {
          "name": "POST /api/transactions - returns 201 and created object",
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 201', () => pm.response.to.have.status(201));",
                  "pm.test('Response has required fields', () => {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.have.property('id');",
                  "    pm.expect(body.description).to.eql('Test salary');",
                  "    pm.expect(body.amount).to.eql(1000);",
                  "    pm.expect(body.type).to.eql('INCOME');",
                  "    pm.expect(body.category).to.eql('salary');",
                  "    pm.expect(body.date).to.eql('2024-01-01');",
                  "    pm.collectionVariables.set('cleanupId', body.id);",
                  "});",
                  "pm.test('Cleanup: delete created transaction', async () => {",
                  "    const id = pm.collectionVariables.get('cleanupId');",
                  "    await pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions/' + id, method: 'DELETE' });",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\"description\":\"Test salary\",\"amount\":1000,\"type\":\"INCOME\",\"category\":\"salary\",\"date\":\"2024-01-01\"}"
            },
            "url": "{{baseUrl}}/api/transactions"
          }
        },
        {
          "name": "GET /api/transactions/:id - returns 200 and correct object",
          "event": [
            {
              "listen": "prerequest",
              "script": {
                "exec": [
                  "const payload = JSON.stringify({description:'Seed for GET by ID',amount:50,type:'EXPENSE',category:'food',date:'2024-01-01'});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions', method: 'POST', header: {'Content-Type':'application/json'}, body: {mode:'raw',raw:payload} }, (err, res) => {",
                  "    pm.collectionVariables.set('testId', res.json().id);",
                  "});"
                ]
              }
            },
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 200', () => pm.response.to.have.status(200));",
                  "pm.test('Response has correct id', () => {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body.id).to.eql(pm.collectionVariables.get('testId'));",
                  "    pm.expect(body.description).to.eql('Seed for GET by ID');",
                  "});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions/' + pm.collectionVariables.get('testId'), method: 'DELETE' }, () => {});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "url": "{{baseUrl}}/api/transactions/{{testId}}"
          }
        },
        {
          "name": "GET /api/transactions/category/:category - returns 200 and filtered array",
          "event": [
            {
              "listen": "prerequest",
              "script": {
                "exec": [
                  "const payload = JSON.stringify({description:'Seed for category filter',amount:30,type:'EXPENSE',category:'transport',date:'2024-01-01'});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions', method: 'POST', header: {'Content-Type':'application/json'}, body: {mode:'raw',raw:payload} }, (err, res) => {",
                  "    pm.collectionVariables.set('categoryTestId', res.json().id);",
                  "});"
                ]
              }
            },
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 200', () => pm.response.to.have.status(200));",
                  "pm.test('Response is an array', () => pm.expect(pm.response.json()).to.be.an('array'));",
                  "pm.test('All items have category transport', () => {",
                  "    pm.response.json().forEach(t => pm.expect(t.category).to.eql('transport'));",
                  "});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions/' + pm.collectionVariables.get('categoryTestId'), method: 'DELETE' }, () => {});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "url": "{{baseUrl}}/api/transactions/category/transport"
          }
        },
        {
          "name": "GET /api/transactions/summary - returns 200 with summary fields",
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 200', () => pm.response.to.have.status(200));",
                  "pm.test('Response has summary fields', () => {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.have.property('totalIncome');",
                  "    pm.expect(body).to.have.property('totalExpenses');",
                  "    pm.expect(body).to.have.property('netBalance');",
                  "    pm.expect(body.totalIncome).to.be.a('number');",
                  "    pm.expect(body.totalExpenses).to.be.a('number');",
                  "    pm.expect(body.netBalance).to.be.a('number');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "url": "{{baseUrl}}/api/transactions/summary"
          }
        },
        {
          "name": "PUT /api/transactions/:id - returns 200 and updated object",
          "event": [
            {
              "listen": "prerequest",
              "script": {
                "exec": [
                  "const payload = JSON.stringify({description:'Seed for PUT',amount:200,type:'INCOME',category:'freelance',date:'2024-01-01'});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions', method: 'POST', header: {'Content-Type':'application/json'}, body: {mode:'raw',raw:payload} }, (err, res) => {",
                  "    pm.collectionVariables.set('putTestId', res.json().id);",
                  "});"
                ]
              }
            },
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 200', () => pm.response.to.have.status(200));",
                  "pm.test('Response reflects update', () => {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body.description).to.eql('Updated description');",
                  "    pm.expect(body.amount).to.eql(999);",
                  "});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions/' + pm.collectionVariables.get('putTestId'), method: 'DELETE' }, () => {});"
                ]
              }
            }
          ],
          "request": {
            "method": "PUT",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\"description\":\"Updated description\",\"amount\":999,\"type\":\"INCOME\",\"category\":\"freelance\",\"date\":\"2024-01-01\"}"
            },
            "url": "{{baseUrl}}/api/transactions/{{putTestId}}"
          }
        },
        {
          "name": "DELETE /api/transactions/:id - returns 204",
          "event": [
            {
              "listen": "prerequest",
              "script": {
                "exec": [
                  "const payload = JSON.stringify({description:'Seed for DELETE',amount:10,type:'EXPENSE',category:'misc',date:'2024-01-01'});",
                  "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions', method: 'POST', header: {'Content-Type':'application/json'}, body: {mode:'raw',raw:payload} }, (err, res) => {",
                  "    pm.collectionVariables.set('deleteTestId', res.json().id);",
                  "});"
                ]
              }
            },
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test('Status is 204', () => pm.response.to.have.status(204));"
                ]
              }
            }
          ],
          "request": {
            "method": "DELETE",
            "url": "{{baseUrl}}/api/transactions/{{deleteTestId}}"
          }
        }
      ]
    }
  ]
}
```

- [ ] **Step 2: Verify the file is valid JSON**

```bash
node -e "JSON.parse(require('fs').readFileSync('collections/finance-tracker.postman_collection.json','utf8')); console.log('Valid JSON');"
```

Expected output: `Valid JSON`

- [ ] **Step 3: Run Newman against the happy path folder only (API must be running locally)**

```bash
npx newman run collections/finance-tracker.postman_collection.json \
  --environment environments/local.postman_environment.json \
  --folder "Transactions - Happy Path" \
  --reporters cli
```

Expected: 7 requests, all green. If the local API is not running, start it first:
```bash
cd /Users/mandeepduklu/Projects/personal-finance-tracker && mvn spring-boot:run &
```

- [ ] **Step 4: Commit**

```bash
git add collections/
git commit -m "feat: add happy path tests to Postman collection"
```

---

## Task 3: Add Validation Error (400) tests to the collection

**Files:**
- Modify: `collections/finance-tracker.postman_collection.json`

Add a second folder `Transactions - Validation Errors (400)` to the `item` array in the collection. These tests POST invalid bodies — no pre-request setup needed (no transaction is successfully created, so nothing to clean up).

- [ ] **Step 1: Add the validation error folder**

Open `collections/finance-tracker.postman_collection.json`. Append the following object into the top-level `"item"` array (after the closing `}` of the `Transactions - Happy Path` folder item, before the final `]`):

```json
{
  "name": "Transactions - Validation Errors (400)",
  "item": [
    {
      "name": "POST missing description - returns 400",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 400', () => pm.response.to.have.status(400));",
            "pm.test('fieldErrors contains description', () => {",
            "    const body = pm.response.json();",
            "    pm.expect(body).to.have.property('fieldErrors');",
            "    pm.expect(body.fieldErrors).to.have.property('description');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "POST",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"amount\":100,\"type\":\"INCOME\",\"category\":\"salary\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions"
      }
    },
    {
      "name": "POST missing amount - returns 400",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 400', () => pm.response.to.have.status(400));",
            "pm.test('fieldErrors contains amount', () => {",
            "    pm.expect(pm.response.json().fieldErrors).to.have.property('amount');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "POST",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"Test\",\"type\":\"INCOME\",\"category\":\"salary\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions"
      }
    },
    {
      "name": "POST negative amount - returns 400",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 400', () => pm.response.to.have.status(400));",
            "pm.test('fieldErrors contains amount', () => {",
            "    pm.expect(pm.response.json().fieldErrors).to.have.property('amount');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "POST",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"Test\",\"amount\":-50,\"type\":\"INCOME\",\"category\":\"salary\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions"
      }
    },
    {
      "name": "POST missing type - returns 400",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 400', () => pm.response.to.have.status(400));",
            "pm.test('fieldErrors contains type', () => {",
            "    pm.expect(pm.response.json().fieldErrors).to.have.property('type');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "POST",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"Test\",\"amount\":100,\"category\":\"salary\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions"
      }
    },
    {
      "name": "POST missing category - returns 400",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 400', () => pm.response.to.have.status(400));",
            "pm.test('fieldErrors contains category', () => {",
            "    pm.expect(pm.response.json().fieldErrors).to.have.property('category');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "POST",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"Test\",\"amount\":100,\"type\":\"INCOME\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions"
      }
    },
    {
      "name": "POST missing date - returns 400",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 400', () => pm.response.to.have.status(400));",
            "pm.test('fieldErrors contains date', () => {",
            "    pm.expect(pm.response.json().fieldErrors).to.have.property('date');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "POST",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"Test\",\"amount\":100,\"type\":\"INCOME\",\"category\":\"salary\"}" },
        "url": "{{baseUrl}}/api/transactions"
      }
    },
    {
      "name": "PUT with invalid body - returns 400",
      "event": [
        {
          "listen": "prerequest",
          "script": {
            "exec": [
              "const payload = JSON.stringify({description:'Seed for invalid PUT',amount:100,type:'INCOME',category:'salary',date:'2024-01-01'});",
              "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions', method: 'POST', header: {'Content-Type':'application/json'}, body: {mode:'raw',raw:payload} }, (err, res) => {",
              "    pm.collectionVariables.set('invalidPutId', res.json().id);",
              "});"
            ]
          }
        },
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status is 400', () => pm.response.to.have.status(400));",
              "pm.test('Response has fieldErrors', () => {",
              "    pm.expect(pm.response.json()).to.have.property('fieldErrors');",
              "});",
              "pm.sendRequest({ url: pm.environment.get('baseUrl') + '/api/transactions/' + pm.collectionVariables.get('invalidPutId'), method: 'DELETE' }, () => {});"
            ]
          }
        }
      ],
      "request": {
        "method": "PUT",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"\",\"amount\":-1,\"type\":\"INCOME\",\"category\":\"\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions/{{invalidPutId}}"
      }
    }
  ]
}
```

- [ ] **Step 2: Verify the file is still valid JSON**

```bash
node -e "JSON.parse(require('fs').readFileSync('collections/finance-tracker.postman_collection.json','utf8')); console.log('Valid JSON');"
```

Expected: `Valid JSON`

- [ ] **Step 3: Run Newman against the validation folder only**

```bash
npx newman run collections/finance-tracker.postman_collection.json \
  --environment environments/local.postman_environment.json \
  --folder "Transactions - Validation Errors (400)" \
  --reporters cli
```

Expected: 7 requests, all green.

- [ ] **Step 4: Commit**

```bash
git add collections/
git commit -m "feat: add validation error (400) tests to collection"
```

---

## Task 4: Add Not Found (404) tests to the collection

**Files:**
- Modify: `collections/finance-tracker.postman_collection.json`

Append a third folder to the `item` array. These use a hardcoded non-existent MongoDB ObjectId (`000000000000000000000000`) — no setup or teardown needed.

- [ ] **Step 1: Add the 404 folder**

Append to the top-level `"item"` array:

```json
{
  "name": "Transactions - Not Found (404)",
  "item": [
    {
      "name": "GET /api/transactions/:id - returns 404 for unknown id",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 404', () => pm.response.to.have.status(404));",
            "pm.test('Response has message field', () => {",
            "    pm.expect(pm.response.json()).to.have.property('message');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "GET",
        "url": "{{baseUrl}}/api/transactions/000000000000000000000000"
      }
    },
    {
      "name": "PUT /api/transactions/:id - returns 404 for unknown id",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 404', () => pm.response.to.have.status(404));",
            "pm.test('Response has message field', () => {",
            "    pm.expect(pm.response.json()).to.have.property('message');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "PUT",
        "header": [{ "key": "Content-Type", "value": "application/json" }],
        "body": { "mode": "raw", "raw": "{\"description\":\"Ghost\",\"amount\":1,\"type\":\"EXPENSE\",\"category\":\"misc\",\"date\":\"2024-01-01\"}" },
        "url": "{{baseUrl}}/api/transactions/000000000000000000000000"
      }
    },
    {
      "name": "DELETE /api/transactions/:id - returns 404 for unknown id",
      "event": [{
        "listen": "test",
        "script": {
          "exec": [
            "pm.test('Status is 404', () => pm.response.to.have.status(404));",
            "pm.test('Response has message field', () => {",
            "    pm.expect(pm.response.json()).to.have.property('message');",
            "});"
          ]
        }
      }],
      "request": {
        "method": "DELETE",
        "url": "{{baseUrl}}/api/transactions/000000000000000000000000"
      }
    }
  ]
}
```

- [ ] **Step 2: Verify the file is still valid JSON**

```bash
node -e "JSON.parse(require('fs').readFileSync('collections/finance-tracker.postman_collection.json','utf8')); console.log('Valid JSON');"
```

Expected: `Valid JSON`

- [ ] **Step 3: Run the full collection**

```bash
npm test
```

Expected: 17 requests, all green. Summary line: `17 passing`.

- [ ] **Step 4: Commit**

```bash
git add collections/
git commit -m "feat: add 404 not-found tests to collection"
```

---

## Task 5: Add GitHub Actions workflow

**Files:**
- Create: `.github/workflows/api-tests.yml`

- [ ] **Step 1: Create `.github/workflows/api-tests.yml`**

```bash
mkdir -p .github/workflows
```

```yaml
name: API Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  api-tests:
    runs-on: ubuntu-latest

    services:
      mongodb:
        image: mongo:7
        ports:
          - 27017:27017

    steps:
      - name: Checkout test repo
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Checkout Spring Boot app
        uses: actions/checkout@v4
        with:
          repository: GurmanSinghDuklu/personal-finance-tracker
          path: personal-finance-tracker

      - name: Start Spring Boot app
        working-directory: personal-finance-tracker
        run: mvn spring-boot:run -q &

      - name: Wait for app to be ready
        run: |
          echo "Waiting for Spring Boot to start..."
          for i in $(seq 1 30); do
            if curl -s http://localhost:8080/api/transactions > /dev/null 2>&1; then
              echo "App is ready"
              exit 0
            fi
            echo "Attempt $i/30 — not ready yet, sleeping 2s"
            sleep 2
          done
          echo "App did not start in time"
          exit 1

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Newman
        run: npm install

      - name: Run API tests
        run: |
          npx newman run collections/finance-tracker.postman_collection.json \
            --environment environments/ci.postman_environment.json \
            --reporters cli
```

- [ ] **Step 2: Commit**

```bash
git add .github/
git commit -m "feat: add GitHub Actions workflow for Newman tests"
```

---

## Task 6: Write README

**Files:**
- Create: `README.md`

- [ ] **Step 1: Create `README.md`**

```markdown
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

**Each test is fully independent.** Tests that require a specific transaction create one in a pre-request script and delete it in the post-response script. No test depends on state left by another.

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
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add README with test strategy and usage instructions"
```

---

## Task 7: Push to GitHub

- [ ] **Step 1: Create the GitHub repo**

Go to [github.com/new](https://github.com/new) and create a public repo named `finance-tracker-api-tests` under the `GurmanSinghDuklu` account. Do not initialise with a README.

- [ ] **Step 2: Add remote and push**

```bash
git remote add origin git@github.com:GurmanSinghDuklu/finance-tracker-api-tests.git
git push -u origin main
```

Expected: All commits pushed. GitHub Actions workflow triggers automatically.

- [ ] **Step 3: Verify CI passes**

Go to `https://github.com/GurmanSinghDuklu/finance-tracker-api-tests/actions` and confirm the workflow run completes green.
```
