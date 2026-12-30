# Project Plan

**Status**: Planning
**Created**: 2026-12-30
**Mode**: NEW

---

## 1. Project Overview

**Goal**: Build an identity-document scanning application with separate capture/review and retained-record management workflows. The application supports US and UK passports, US driver's licenses, and EU member-state driver's licenses or national ID cards. Users review and correct the five requested fields before explicitly saving; record managers can search, view, and delete retained images, confirmed fields, and scan history. OCR is fallible: it assists data entry but does not prove identity or document authenticity, and the application must not claim error-free extraction. Nothing is retained until the user confirms the reviewed result; confirmed records expire 30 days after saving. The Azure region and jurisdiction-specific privacy/compliance requirements remain undecided and must be resolved before production deployment. Every module is independently testable.

**App Type**: SPA + API

**API Login**: Yes

**Mode**: NEW

**Deployment Plan**: No deployment plan found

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

## 3. Frontend — Web App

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
| Azure Static Web Apps | Host the React single-page application and configure its API base URL | `VITE_API_BASE_URL` | `http://localhost:7071` | Essential |
| Azure Functions | Run document preview, confirmed-record, administration, health, and scheduled cleanup endpoints | `FUNCTIONS_WORKER_RUNTIME` | `node` | Essential |
| Azure AI Document Intelligence | Use OCR-based `prebuilt-idDocument` structured extraction without adding separate MRZ, barcode, or NFC recognition; validate representative samples for every supported document format before release | `DOCUMENT_INTELLIGENCE_ENDPOINT` | `Mock OCR service` | Essential |
| Azure SQL | Store only user-confirmed/corrected field values and scan history; expire records 30 days after confirmation and retry failed deletions | `SQL_CONNECTION_STRING` | `Local SQL container or emulator` | Essential |
| Azure Blob Storage | Store confirmed original images separately from Functions host data; remove each image with its SQL record at the 30-day expiry | `STORAGE_CONNECTION_STRING` | `UseDevelopmentStorage=true` | Essential |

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
| Sign In | `/login` | Sign in and continue to the appropriate application workflow | `header, split(form|main)` |
| Document Scanner | `/` | Capture or upload a supported document and request a transient extraction preview | `header, nav, split(form|main), actions` |
| Extraction Review | `/review` | Review and correct every extracted field; explicitly confirm before a record is saved | `header, nav, two-column(form+main), action-bar` |
| Recorded Data | `/records` | Search, view, and delete retained identity records | `header, nav, filters, table, action-bar` |
| Privacy | `/privacy` | Explain retention, deletion, and privacy controls | `header, nav, main, footer` |

### Sample Content

```text
Sign In — account state:
Email: alex.reed@company.com · Action: Sign in

Document Scanner — supported document (synthetic examples):
Document type: US Passport · Document type: UK Passport · Document type: US Driver License
Document type: EU member-state Driver License · Document type: EU member-state National ID
Capture method: Upload or camera · OCR result: Review every field; no data is retained until confirmation

Extraction Review — synthetic example values:
| Field | Example value | Source | Confidence |
| Name | ALEXANDRA MARIE REED | OCR | High |
| Date of birth | 12 Mar 1992 | OCR | High |
| Document number | 528491736 | OCR | High |
| Expiry date | 18 Sep 2032 | OCR | Medium |
| Nationality | UNITED STATES | OCR | High |
Every field is editable. Confidence is an extraction hint, not proof of correctness. Require the user to review and confirm before saving; allow retake or discard. If a field is not present or legible on the document, mark it unavailable and never infer it; require acknowledgement before saving and store it as unavailable. Do not silently auto-correct values or claim that identity/authenticity has been verified.

Recorded Data — synthetic records:
| Name | Document | Scanned | Retention ends |
| ALEXANDRA MARIE REED | US Passport | 30 Dec 2026, 08:12 | 29 Jan 2027 |
| DANIEL JAMES COLE | UK Passport | 29 Dec 2026, 16:44 | 28 Jan 2027 |
| MORGAN TAYLOR | EU National ID | 28 Dec 2026, 14:05 | 27 Jan 2027 |

Privacy — processing statement: Images, confirmed extracted fields, and scan history are retained for 30 days from confirmation. Record access follows least-privilege policy.
Privacy — controls: Encryption in transit and at rest · Least-privilege access · No identity values in application logs · Automatic deletion of SQL and Blob data after 30 days · Expired records are unavailable even if physical cleanup is retrying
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
| 2 | POST | `/api/scans/preview` | Validate and analyze a supported image without writing it to durable storage; return provisional extraction values, per-field confidence/source, and validation warnings | `multipart/form-data` with image and declared document type | `{ fields, sources, confidence, warnings }` | 200, 400, 413, 422, 503 |
| 3 | POST | `/api/scans` | Save the original image and user-confirmed/corrected fields only after explicit confirmation; set expiry to 30 days after saving | `multipart/form-data` with image, document type, and confirmed fields | `{ recordId, savedAt, expiresAt }` | 201, 400, 413, 422, 503 |
| 4 | GET | `/api/records` | List retained scan records | Query: date, document type | `{ records, total }` | 200, 400, 503 |
| 5 | GET | `/api/records/{recordId}` | Return one retained record's confirmed fields and scan history | — | `{ fields, documentType, scannedAt, expiresAt }` | 200, 404, 410, 503 |
| 6 | GET | `/api/records/{recordId}/image` | Stream the retained image through the API; do not return a public or long-lived storage URL | — | Image bytes | 200, 404, 410, 503 |
| 7 | DELETE | `/api/records/{recordId}` | Delete one retained record and its image; retry partial failures and prevent access after expiry | — | — | 204, 404, 410, 503 |

---

## 9. Next Steps

1. Run **azure-project-scaffold** to execute this plan
2. Run **azure-project-integrate** to wire the frontend to live data, smoke-test the backend, and create the migrations
3. Run **azure-debug-plan** → **azure-debug-generate** for Docker emulators and VS Code debugging
4. Run the **azure-deploy** agent when ready; it uses **azure-app-onboard** for architecture, cost estimation, IaC generation, provisioning, and health verification
