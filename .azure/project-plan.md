# Project Plan

**Status**: Planning
**Created**: 2026-12-30
**Mode**: NEW

---

## 1. Project Overview

**Goal**: Build an authenticated web application with two strict roles: Security users capture or upload supported identity documents and review only the current scan, while Admin users view, search, and delete retained document images, extracted fields, and scan history for 30 days.

**App Type**: SPA + API

**API Login**: Yes

**Mode**: NEW

**Deployment Plan**: Azure is recommended, but the exact Azure region and hosting configuration remain undecided.

---

## 2. Backend - Azure Functions

| Component | Technology |
|-----------|-----------|
| **Language** | TypeScript |
| **Runtime** | Node |
| **Framework** | Azure Functions |
| **Package Manager** | npm |
| **Test Runner** | jest |
| **Mocking Library** | jest.mock |
| **Test Command** | npm test |
| **Orchestration** | docker-compose |

---

## 3. Frontend - Web App

| Component | Technology |
|-----------|-----------|
| **Language** | TypeScript |
| **Framework** | React |
| **Package Manager** | npm |
| **Test Runner** | vitest |
| **Mocking Library** | vi.mock |
| **Test Command** | npm test |

---

## 4. Services Required

| Azure Service | Role in App | Environment Variable | Default Value (Local) | Classification |
|---------------|------------|---------------------|----------------------|----------------|
| Azure Static Web Apps | Host the React single-page application | `SWA_CLI_AUTH` | `Local dev server` | Essential |
| Azure Functions | Run authenticated document-processing HTTP endpoints | `AZURE_FUNCTIONS_ENVIRONMENT` | `Development` | Essential |
| Microsoft Entra External ID | Authenticate Security and Admin users and supply role claims | `ENTRA_TENANT_ID`, `ENTRA_CLIENT_ID` | `Local mock identity provider` | Essential |
| Azure AI Document Intelligence | OCR supported identity documents and produce structured text confidence | `DOCUMENT_INTELLIGENCE_ENDPOINT`, `DOCUMENT_INTELLIGENCE_KEY` | `Mock OCR service` | Essential |
| Azure SQL | Store extracted identity fields and scan history for 30 days | `SQL_CONNECTION_STRING` | `Local SQL container or emulator` | Essential |
| Azure Blob Storage | Store retained original document images and associate Functions runtime storage | `STORAGE_CONNECTION_STRING` | `UseDevelopmentStorage=true` | Essential |

---

## 5. Prerequisites

### Run

| Tool | Service(s) | Installed | Version |
|------|------------|-----------|---------|
| Node.js | frontend, backend | ✅ | v24.22.2 |
| npm | frontend, backend | ✅ | 11.19.1 |
| Azure Functions Core Tools | backend | ❓ | Not confirmed in this shell |

### Debug

| Tool | Service(s) | Installed | Version |
|------|------------|-----------|---------|
| Docker | backend (Blob Storage emulator) | ✅ | 29.9.2-2 |
| Docker Compose | backend (Blob Storage emulator) | ✅ | v5.6.1 |
| Chrome or Edge | frontend | ❓ | Not confirmed in this shell |
| `ms-azuretools.vscode-azurefunctions` | backend | ❓ | Not confirmed |

---

## 6. Design System & UI

**Component Library**: Fluent UI v9
**Style Direction**: Trust-oriented, restrained, and privacy-conscious. Use a compact information hierarchy, clear guidance, secure-looking neutral surfaces, and bright but limited action accents.
**Typography**: Segoe UI Variable, Segoe UI, system-ui

### Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `primary` | `#0F5C75` | Primary actions such as scan and upload, active navigation, and focused controls |
| `accent`  | `#2E9B78` | Success and verification accents in extraction review |
| `surface` | `#F5F8F8` | Page background and calm document-processing canvas |
| `text`    | `#18323A` | Headings and body text |
| `muted`   | `#62777D` | Capture guidance, field hints, timestamps, and helper text |
| `border`  | `#CFDADC` | Inputs, cards, and dividers |

### Pages

| Page | Route | Purpose | Layout |
|------|-------|---------|--------|
| Sign In | `/login` | Authenticate a Security or Admin user and route to the role-approved area | `header, split(form|main)` |
| Document Scanner — Security | `/` | Security-only capture, upload, processing, and current-scan review | `header, nav, split(form|main), actions` |
| Extraction Review — Security | `/review` | Security-only review of the current extracted identity fields; no recorded-data access | `header, nav, two-column(form+main), action-bar` |
| Recorded Data — Admin | `/admin/records` | Search, view, and delete retained identity records; admins only | `header, nav, filters, table, action-bar` |
| Privacy | `/privacy` | Explain retention, deletion, and privacy controls | `header, nav, main, footer` |

### Sample Content

```text
Sign In — account state:
Email: alex.reed@company.com · Password: protected credential field · Reminder: Remember me · Action: Sign in

Document Scanner — supported document:
Document type: US Passport · Document type: UK Passport · Document type: US Driver License
Document type: EU National ID · Capture method: Upload or camera · Retention: 30 days · Viewer: Admin only

Extraction Review — extracted fields:
| Field | Sample OCR value | Source | Confidence |
| Name | ALEXANDRA MARIE REED | MRZ | High |
| Date of birth | 12 Mar 1992 | MRZ / OCR | High |
| Document number | 528491736 | MRZ | High |
| Expiry date | 18 Sep 2032 | OCR | Medium |
| Nationality | UNITED STATES | MRZ / OCR | High |

Privacy — processing statement: Identity images, extracted fields, and scan history are retained for 30 days and visible only to administrators.
Privacy — controls: Encryption in transit and at rest · Least-privilege access · Short-lived credentials · Admin-only record access · Automatic deletion after 30 days
```

---

## 7. Project Structure

```text
ID-SCANNER/
├── api/
│   ├── src/
│   │   └── functions/
│   ├── host.json
│   ├── local.settings.json.example
│   └── package.json
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── App.tsx
├── migrations/
│   └── 001-create-records.sql
├── tests/
├── docker-compose.yml
├── package.json
└── README.md
```

---

## 8. Route Definitions

| # | Method | Path | Description | Request Body | Response Body | Status Codes |
|---|--------|------|-------------|-------------|--------------|-------------|
| 1 | GET | `/api/health` | Health check | — | `{ status, services }` | 200, 503 |
| 2 | POST | `/api/auth/sign-in` | Authenticate a user and return the Security or Admin role | `{ email, password }` | `{ session, role }` | 200, 400, 401 |
| 3 | POST | `/api/scans` | Security-only validation and processing of an identity document, retaining it for 30 days | `multipart/form-data` with image | `{ fields, sources, confidence, expiresAt }` | 200, 403, 400, 413, 422, 503 |
| 4 | GET | `/api/admin/scans` | List retained scan records; requires the admin role | Query: date, document type, status | `{ records, total }` | 200, 403, 503 |
| 5 | GET | `/api/admin/scans/{scanId}` | View one retained identity record and image; requires the admin role | — | `{ fields, imageUrl, scanHistory, expiresAt }` | 200, 403, 404, 410, 503 |
| 6 | DELETE | `/api/admin/scans/{scanId}` | Permanently delete one retained record and image; requires the admin role | — | `{ status }` | 204, 403, 404, 410 |

---

## 9. Next Steps

1. Run **azure-project-scaffold** to execute this plan
2. Run **azure-project-integrate** to wire the frontend to live data, smoke-test the backend, and create the migrations
3. Run **azure-debug-plan** → **azure-debug-generate** for Docker emulators and VS Code debugging
4. Run the **azure-deploy** agent when ready; it uses **azure-app-onboard** for architecture, cost estimation, IaC generation, provisioning, and health verification
