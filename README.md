# College Timetable Management System

A multi-tenant platform that lets colleges and universities manage their academic structure, faculty and facilities, and generate weekly timetables under scheduling constraints.

It consists of one REST API (Node.js, Express, TypeScript, MongoDB) and three role-specific React portals: platform administration, organization administration and faculty self-service.

> **Project status:** working prototype, not production ready. All four applications compile and the core flows run locally, but the audit found defects in session refresh, validation responses, scheduling conflict checks and tenant isolation. Read [Known limitations](#known-limitations-and-deployment-considerations) before deploying.

## Contents

- [Overview](#overview)
- [Problem statement](#problem-statement)
- [Solution](#solution)
- [Objectives](#objectives)
- [Features](#features)
- [Roles and access](#roles-and-access)
- [System workflow](#system-workflow)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Backend](#backend-architecture)
- [Frontend](#frontend-architecture)
- [API communication](#api-integration-and-communication)
- [Data model](#database-and-data-management)
- [Security](#authentication-and-security)
- [Timetable lifecycle](#timetable-lifecycle)
- [Allocation and onboarding](#subject-allocation-and-faculty-onboarding)
- [Import and export](#import-and-export)
- [Installation](#installation-and-environment-setup)
- [Running](#running-the-application)
- [API documentation](#api-documentation)
- [Testing](#testing-and-verification)
- [Engineering decisions](#engineering-challenges-and-technical-decisions)
- [Known limitations](#known-limitations-and-deployment-considerations)
- [Future improvements](#future-improvements)
- [Project structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Overview

| Application | Audience | Local port |
|---|---|---|
| Backend API | All portals | 5000 |
| Organization Admin Portal | Organization admins and heads of department (HODs) | 5173 |
| Super Admin Portal | Platform operators | 5174 |
| Teacher Portal | Faculty and HODs | 5175 |

Each institution is an *organization*. It registers itself, is reviewed by a platform operator, and then manages its own departments, people, rooms and timetables inside a shared deployment.

## Problem statement

A weekly timetable looks like a simple grid, but every cell is a claim on several scarce things at once: a teacher, a group of students, a room or laboratory, and an hour of the week. Change one cell and the effects can reach another department that the person making the change never sees.

In many institutions that coordination happens in spreadsheets. Each department keeps its own copy, so nothing checks that the same teacher or laboratory has not been promised twice. Workload limits and teacher availability live in someone's memory. Teachers learn about their schedule from a forwarded file that may already be out of date.

The problem grows when one platform has to serve several institutions. Each needs its own working days, time slots, holidays and staff, and none of them should see another's data. Accounts also need an owner and an approval step, or the list of people who can sign in quickly stops matching the list of people who work there.

## Solution

The platform keeps academic data in one database, scoped by organization, and puts scheduling rules in the API rather than in people's heads.

- **Organizations self-register.** A platform operator approves them, which creates the organization's first administrator and emails a temporary password.
- **Administrators describe their institution once:** departments, academic years, semesters, divisions, subjects, buildings, rooms, laboratories, time slots, working days and holidays.
- **Faculty join by organization code** and wait for approval, or are created directly by an administrator.
- **Subjects are allocated to a pool of eligible teachers**, and a generator places each division's weekly sessions while respecting availability and workload.
- **Each audience gets its own portal**, so a teacher is not shown administrative screens.

## Objectives

1. Keep each institution's data separate within one deployment.
2. Prevent faculty, room, laboratory and division double-booking.
3. Generate a usable weekly draft from subject allocations, and report what could not be placed.
4. Make onboarding traceable through registration and approval.
5. Give teachers direct access to their own schedule.

These are design goals. The [limitations](#known-limitations-and-deployment-considerations) section records where the implementation does not yet meet them.

## Features

### Platform administration
- Platform statistics and a list of recent organizations.
- Approve, reject, suspend and reactivate organizations.
- Per-organization Groq API key and model settings.
- Cross-organization faculty list and creation of platform accounts.

### Organization administration
- Screens for departments, buildings, rooms, laboratories, academic years, semesters, divisions, subjects, time slots, working days and holidays.
- Faculty records, workload limits and a queue for pending registrations.
- Subject-to-faculty allocation (one to six teachers per subject, division and year).
- Timetable screen to add, cancel and auto-generate entries, and a month calendar that blanks holidays.
- Dashboard totals.

### Faculty self-service
- Self-registration with an organization code.
- Personal weekly timetable and colleagues' timetables within the department.
- Department workload view with CSV export.
- Profile editing and password change, including an emailed one-time code.

### Present in the code but incomplete
- **Notifications:** the list and mark-as-read endpoints and screens exist, but no workflow creates notifications.
- **Students:** a `Student` model and a `STUDENT` role exist, with no management API or portal.
- **Audit log and faculty leave:** models only.
- **Permissions:** a module and action matrix is seeded, but routes check role names only.
- **Holiday "AI" generation:** despite the endpoint name, it inserts a built-in list of Indian holidays. Movable festivals are included for 2025 and 2026 only.

## Roles and access

| Role | Scope | How the account is created | Portal |
|---|---|---|---|
| `SUPER_ADMIN` | All organizations | Seed script, or by another super admin | Super Admin |
| `ORG_ADMIN` | One organization | Automatically, when the organization is approved | Organization Admin |
| `HOD` | One organization | By an organization manager | Organization Admin, Teacher |
| `FACULTY` | One organization | Self-registration with approval, or created directly | Teacher |
| `VIEWER` | Intended as read-only | By a super admin | None |
| `STUDENT` | Reserved | Not created by any flow | None |

An HOD currently has the same organization-wide management rights as an organization admin. Access is not narrowed to the HOD's department.

Portals reject roles they are not built for, but that check is a convenience. Enforcement belongs to the API's `requireAuth`, `requireRole` and tenant filters.

## System workflow

```mermaid
sequenceDiagram
    actor C as College contact
    actor S as Super admin
    actor A as Org admin
    actor F as Faculty
    participant API

    C->>API: Register organization
    S->>API: Approve organization
    API-->>C: Org admin credentials by email
    A->>API: Set up academic structure and time grid
    F->>API: Register with organization code
    A->>API: Approve faculty
    API-->>F: Temporary password by email
    A->>API: Allocate subjects to faculty
    A->>API: Generate division timetable
    API-->>A: Placed count and unplaced sessions
    F->>API: View own timetable
```

## Architecture

```mermaid
flowchart LR
    SA[Super admin] --> P1[Super Admin Portal]
    OA[Org admin / HOD] --> P2[Organization Admin Portal]
    FA[Faculty / HOD] --> P3[Teacher Portal]

    P1 -->|REST + Bearer JWT| API
    P2 -->|REST + Bearer JWT| API
    P3 -->|REST + Bearer JWT| API

    subgraph API[Express API under /api/v1]
        MW[Auth, role and tenant checks] --> CT[Controllers]
        CT --> GEN[Timetable generator]
        CT --> MD[Mongoose models]
        GEN --> MD
    end

    MD --> DB[(MongoDB)]
    CT -.->|optional| GQ[Groq API]
    CT -.->|optional| SMTP[SMTP server]
```

Key points:

- **Single API, separate portals.** Each audience can be deployed and changed independently while business rules stay in one place.
- **Shared database, tenant column.** Tenant-owned documents carry an `organizationId`, and queries filter by the value inside the signed token.
- **Deterministic scheduling.** Placement is ordinary code. The language model only comments on the result and never assigns a slot.
- **Two hosting modes.** `src/server.ts` runs a normal Node process; `api/index.ts` exports the same app as a Vercel function, with a cached database connection for warm invocations.

## Technology stack

| Technology | Purpose here |
|---|---|
| Node.js, TypeScript | Backend runtime and language (`package.json` declares Node 24.x) |
| Express 4 | HTTP routing and middleware |
| MongoDB, Mongoose 8 | Persistence, schemas and unique indexes |
| Zod | Request validation in several backend controllers |
| jsonwebtoken | Access and refresh tokens |
| bcryptjs | Password and one-time code hashing |
| Helmet, CORS, express-rate-limit | HTTP headers, cross-origin policy, request limiting |
| Morgan | Request logging |
| Nodemailer | Credential and one-time code email |
| Groq SDK | Optional written insights after generation |
| swagger-jsdoc, Swagger UI | OpenAPI description and explorer |
| React 18, TypeScript, Vite 5 | The three portals |
| Tailwind CSS 3 | Styling |
| React Router 6 | Client-side routing and route guards |
| Axios | API client with token refresh interceptors |
| lucide-react | Icons |
| framer-motion, clsx | Motion and class composition in the Super Admin Portal |

## Backend architecture

```text
src/
├── config/        environment, database connection, OpenAPI document
├── middleware/    authentication, role checks, error handling
├── routes/        one router per resource, mounted in routes/index.ts
├── controllers/   validation, business rules and data access
├── models/        Mongoose schemas and indexes
├── utils/         CRUD factory, generator, tokens, email, AI client
└── seed/          development bootstrap
```

The layering is **routes → controllers → models**. There is no separate service or repository layer; the two substantial pieces of domain logic (generation and AI insights) live in `utils/`.

Most reference resources share `makeCrudController`, which provides list, read, create, update and delete with pagination, search, tenant filtering and optional soft delete. Faculty, organizations, timetables and allocations have dedicated controllers.

Successful responses share one shape:

```json
{ "success": true, "message": "Success", "data": {} }
```

Lists add `pagination` with `total`, `page`, `limit` and `totalPages`.

## Frontend architecture

Each portal is an independent Vite single-page application with the same outline:

```text
src/
├── api/           Axios client and types
├── components/    layout, route guards and reusable UI
├── context/       authentication (and theme, where present)
└── pages/         one component per screen
```

- The Organization Admin Portal reuses `DataTable`, `Modal`, `ConfirmDialog` and `PageHeader` across its CRUD screens, with validation helpers in `utils/validation.ts`.
- The Teacher Portal separates requests into `api/services/`.
- The Super Admin and Teacher portals include theme switching.
- State is held in React context and component state. No external state library is used.

## API integration and communication

The portals call the API with JSON over HTTP and attach the access token as a `Bearer` header. An Axios response interceptor reacts to `401` by calling `POST /auth/refresh`, queueing concurrent requests, then retrying or signing the user out.

The base URL is configured differently in each portal:

| Portal | Where the API address comes from |
|---|---|
| Super Admin | `VITE_API_URL`, falling back to a hosted deployment |
| Organization Admin | Hardcoded in `src/api/client.ts` |
| Teacher | Hardcoded in `src/api/client.ts` |

> **Important for local development:** by default, all three portals talk to a **hosted backend**, not your machine. Change the address as described in [Running the application](#running-the-application) before creating or deleting anything. The `/api` proxy in the Organization Admin and Teacher `vite.config.ts` files is not used, because their requests use absolute URLs.

## Database and data management

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : has
    ORGANIZATION ||--o{ DEPARTMENT : has
    ROLE ||--o{ USER : assigned
    USER ||--o| FACULTY : profile
    DEPARTMENT ||--o{ FACULTY : employs
    DEPARTMENT ||--o{ SEMESTER : runs
    ACADEMIC_YEAR ||--o{ SEMESTER : contains
    SEMESTER ||--o{ DIVISION : splits
    SEMESTER ||--o{ SUBJECT : teaches
    SUBJECT ||--o{ SUBJECT_ALLOCATION : allocated
    DIVISION ||--o{ SUBJECT_ALLOCATION : receives
    FACULTY }o--o{ SUBJECT_ALLOCATION : pool
    DIVISION ||--o{ TIMETABLE : scheduled
    FACULTY ||--o{ TIMETABLE : teaches
    TIME_SLOT ||--o{ TIMETABLE : occupies
    TIMETABLE ||--o{ TIMETABLE_HISTORY : records
```

- References are stored as ObjectIds and resolved with `populate`, so screens show names while relationships stay keyed by ID.
- Partial unique indexes on active timetable rows cover faculty, room, laboratory and division for each day, slot and academic year.
- Users, departments and faculty are soft-deleted. Timetable entries are marked `CANCELLED`. Most other reference records are deleted permanently.
- Creating, updating, swapping, cancelling and generating entries writes to `TimetableHistory`.
- Multi-document operations do not use database transactions.

## Authentication and security

| Mechanism | Why it matters | Note |
|---|---|---|
| bcrypt password hashing (cost 10) | A database leak does not expose passwords directly | Applied by a model hook |
| Short-lived access token, longer refresh token | Limits how long a stolen access token works | Separate secrets; see the refresh defect below |
| Server-stored refresh tokens | Logout can revoke a session | Stored unhashed |
| Role middleware | Keeps management actions from faculty | Role names, not the permission matrix |
| Tenant filtering from token claims | Stops one college reading another's records | Writes are not fully protected |
| Forced password change | Temporary passwords should not live on | Enforced by the portals only |
| Hashed, expiring one-time code with five attempts | Verifies email ownership for password change | Code is generated with `Math.random` |
| Cryptographically random temporary passwords | Hard to guess initial credentials | Sent by email |
| Rate limit of 500 requests per 15 minutes | Slows abuse | In memory, per process; no stricter login limit |
| Helmet | Sets protective response headers | Content Security Policy is disabled |
| Groq key excluded from queries by default | Avoids returning a secret in API responses | Stored unencrypted |

The portals keep tokens in `localStorage`, so any cross-site scripting flaw would expose them. CORS currently accepts every origin with credentials. There is no HTTPS enforcement in the application; terminate TLS at the host or proxy.

This system has not had an independent security assessment.

## Timetable lifecycle

1. **Define the grid.** Working days and ordered time slots, including breaks.
2. **Allocate.** Assign each subject in a division to a pool of teachers.
3. **Generate.** `POST /timetable/generate`:
   - turns lecture hours into one-slot sessions and lab hours into two-slot blocks;
   - places longer blocks first, on a shuffled list of candidate day and slot positions;
   - keeps blocks from straddling a break;
   - respects existing bookings, unavailable slots and daily and weekly limits;
   - prefers a teacher with less of that subject that day and a lighter week, then preferred slots;
   - returns the number placed and every session it could not place.
4. **Review.** If a Groq key is configured, a short summary and suggestions are attached. A failure here does not fail generation.
5. **Adjust.** Add or cancel entries by hand. The API also offers update, swap and availability endpoints that the portal does not yet expose.
6. **Consume.** Teachers read their schedule; the calendar expands the weekly pattern over a month.

The generator is greedy and does not backtrack, so a valid arrangement can exist even when some sessions are reported as unplaced. Results differ between runs. `regenerate: true` cancels the division's current entries before building new ones.

## Subject allocation and faculty onboarding

A `SubjectAllocation` links a subject, semester, division and academic year to one to six teachers. The API checks that the subject and teachers belong to the organization, and a unique index prevents a second allocation for the same subject, division and year.

Self-registered faculty start as `PENDING` and cannot sign in. Approval activates the account, issues a new temporary password and emails it. Without SMTP settings, emails, including passwords, are **printed to the server log**. That is convenient locally and unsafe in any shared environment.

## Import and export

- **CSV export** from the Teacher Portal's workload view (department workload, faculty, subjects, semesters and divisions).
- **PDF export** is implemented as a print window but currently does not work: the browser reports that pop-ups are blocked.
- **Bulk import and file upload** are not implemented.

## Installation and environment setup

### Prerequisites

- Node.js and npm. The backend declares 24.x; the checks below were run on 22.24.
- MongoDB, local or hosted.
- Optional: an SMTP account and a Groq API key.

### Get the code

The four applications are stored as ZIP archives. Extract them in the repository root:

```bash
git clone <repository-url>
cd <repository-folder>
for archive in *.zip; do unzip -q "$archive"; done
```

### Configure the backend

```bash
cd Backend_AI_college_timetable_system-main
npm ci
```

Generate two different secrets by running this twice:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Create `.env` in the backend folder (the repository has no example file). Do not commit it.

```ini
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/college_timetable_system
JWT_ACCESS_SECRET=<first-generated-secret>
JWT_REFRESH_SECRET=<second-generated-secret>
PLATFORM_ADMIN_EMAIL=<your-admin-email>
PLATFORM_ADMIN_PASSWORD=<a-strong-password>
CLIENT_URL=http://localhost:5173
```

| Variable | Default | Purpose |
|---|---|---|
| `NODE_ENV` | `development` | Selects log format |
| `PORT` | `5000` | API port |
| `MONGO_URI` | local database | Connection string |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | insecure development values | Token signing. **Always set these**; the app starts without them |
| `JWT_ACCESS_EXPIRES`, `JWT_REFRESH_EXPIRES` | `15m`, `7d` | Token lifetimes |
| `PLATFORM_ADMIN_EMAIL`, `PLATFORM_ADMIN_PASSWORD` | built-in development values | Seeded super admin. **Always set these** |
| `CLIENT_URL` | `http://localhost:5173` | Links in email |
| `SUPER_ADMIN_PORTAL_URL`, `ORG_ADMIN_PORTAL_URL`, `TEACHER_PORTAL_URL` | local portal ports | Portal links |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | unset (port 587) | Outgoing email |
| `GROQ_API_KEY`, `GROQ_MODEL` | unset, `openai/gpt-oss-120b` | Optional insights |

### Initialize data and the first administrator

> **Warning:** `npm run seed` **deletes existing data** in its main collections before inserting demo data. Use it only on an empty or disposable database.

```bash
npm run seed
```

It creates the roles, the super admin, an approved demo college with sample faculty and entries, a pending college and a pending registration. Generated passwords are printed once to the terminal. There is no separate script to create only an administrator.

## Running the application

### 1. Backend

```bash
npm run dev        # development with reload
# or
npm run build
npm start          # compiled output
```

### 2. Point the portals at your API

- **Super Admin:** create `.env.local` in its folder containing `VITE_API_URL=http://localhost:5000/api/v1`.
- **Organization Admin and Teacher:** in `src/api/client.ts`, change the hardcoded base URL to `http://localhost:5000/api/v1` for local work. Do not commit that change by accident.

### 3. Portals (one terminal each, from the repository root)

```bash
cd org-admin-portal_AI_based_timetable_Company-main && npm install && npm run dev
```

```bash
cd CompanyAdmin_AI_base_timetable_Company-main && npm install && npm run dev
```

```bash
cd Teachersportal_AI_based_timetable_Company-main && npm install && npm run dev
```

Use `npm install` for the portals: the Super Admin lock file is out of date and `npm ci` fails there, and the other two have no lock file. For production, run `npm run build` in each folder and serve `dist/`; `npm run preview` previews it locally. Each includes a `vercel.json` rewrite for client-side routes.

No optional supporting services are required beyond MongoDB.

## API documentation

With the backend running:

- Swagger UI: `http://localhost:5000/api-docs`
- OpenAPI JSON: `http://localhost:5000/api-docs.json`
- Health check: `http://localhost:5000/health`

| Group (under `/api/v1`) | Purpose |
|---|---|
| `/public` | Organization and faculty registration, code lookup |
| `/auth` | Login, refresh, logout, profile, password change |
| `/organizations`, `/platform` | Super admin operations |
| `/departments`, `/buildings`, `/rooms`, `/labs`, `/academic-years`, `/semesters`, `/divisions`, `/subjects`, `/time-slots`, `/working-days`, `/holidays` | Reference data |
| `/faculty`, `/subject-allocations` | People and allocation |
| `/timetable` | Entries, generation, availability, swap, calendar |
| `/dashboard`, `/notifications` | Summaries and messages |

The OpenAPI document is maintained by hand in `src/config/swagger.ts` and does not cover every newer route; `src/routes/` is authoritative.

## Testing and verification

**There is no automated test suite** and no lint configuration. Results below are from a manual audit on 30 December 2026 (Node 22.24, MongoDB 8.0).

| Check | Result |
|---|---|
| Backend `typecheck` and `build` | Passed |
| Organization Admin and Teacher `typecheck` and `build` | Passed |
| Super Admin `npm ci` | Failed: lock file out of sync |
| Super Admin `typecheck` and `build` after `npm install` | Passed |
| Seed against a local database | Passed |
| Super admin, org admin and faculty login | Passed |
| Faculty blocked from creating a department | Passed (`403`) |
| Duplicate faculty booking in one slot | Rejected (`409`) |
| Cross-organization read of a department by ID | Blocked (`404`) |
| Timetable generation with allocations | Passed (8 sessions on demo data) |
| Visiting the portal routes in Chromium | No JavaScript errors or failed API calls observed |
| Token refresh, swap, validation errors, PDF export and others | **Failed**, listed below |

The browser check visited screens on seed data; it did not exercise every form. Email delivery, Groq insights, the Vercel deployment, load, accessibility and mobile layouts were **not tested**.

## Engineering challenges and technical decisions

**Several institutions in one database.** A shared database is simple to operate but makes every query a potential leak. The tenant ID comes from the signed token, and the CRUD factory applies it consistently for reads. Writes need the same discipline, including validating referenced IDs, which is still incomplete.

**Clashes under concurrency.** Checking before inserting gives a readable error, but two requests can both pass the check. Partial unique indexes make the database the final guard, and the error handler turns duplicate-key errors into `409`. Cancelled rows are excluded so their slots can be reused.

**Scheduling without delegating rules to a model.** Hard constraints need predictable code. A greedy placer handles assignment, and the language model is limited to explaining the result, so the feature still works with no API key.

**Practicals that span periods.** Slots are split into unbroken runs so a lab never crosses lunch. The stored entry records only its first slot, which leaves later slots unguarded. Storing every occupied slot is the next design step.

**Different audiences.** Three small applications keep navigation relevant to each role. The cost is three copies of the authentication and API client code, which have already drifted apart.

**Expiring sessions and parallel requests.** Each client queues requests while one refresh is in flight, which avoids a burst of refresh calls. This depends on the refresh endpoint, which currently fails.

**Readable screens, stable relationships.** Related documents are populated for display while ObjectIds remain the stored keys.

**Running as both server and function.** Exporting the Express app separately from `listen()` and caching the Mongoose connection supports both hosting models from one codebase.

## Known limitations and deployment considerations

### Fix before any real use

| Area | Behavior |
|---|---|
| Sessions | `POST /auth/refresh` returns `500`, so users are signed out when the access token expires |
| Tenant isolation | Ownership is not fully enforced on updates or referenced IDs |
| Suspension and password change | Existing access tokens keep working after suspension; refresh does not check account or organization status, and password change does not revoke sessions |
| Lab blocks | A teacher or lab can be booked again during the second period of a practical |
| Production defaults | Missing secrets and admin password fall back to values visible in source |

### Functional defects

| Area | Behavior |
|---|---|
| Validation | Invalid input returns `500` instead of `400`, including some expected generator errors |
| Swap | Returns a false conflict |
| Holidays | Manual entries can be created for a holiday date |
| Dashboard | The weekly overview is empty for organization users |
| Workload | Not rechecked on update; manual entry also ignores unavailable slots |
| Search | Unescaped input can cause `500` errors |
| PDF export | Does not open a usable document |

### Deployment

- Set all secrets and administrator credentials, and restrict CORS to known origins.
- Configure SMTP so credentials are not written to logs.
- Never run the seed script against a database you need.
- Use a shared rate-limit store when running more than one instance.
- Run `npm audit`; advisories were reported in all four applications on the audit date.
- Plan database backups and migrations; the repository provides neither.

## Future improvements

1. Fix the defects above, each with a regression test.
2. Add integration tests for authentication, tenant isolation and scheduling, and run them in CI.
3. Introduce a service layer and schema validation on every write.
4. Store all occupied slots per session and use transactions for swap and regeneration.
5. Move refresh tokens to `HttpOnly` cookies and hash them in the database.
6. Configure every portal through environment variables and share the API client.
7. Add timetable editing to the portal, working PDF export and bulk import.
8. Create notifications from approval and schedule events.

## Project structure

After extracting the archives:

```text
.
├── Backend_AI_college_timetable_system-main/          Express API
├── org-admin-portal_AI_based_timetable_Company-main/  Organization Admin Portal
├── CompanyAdmin_AI_base_timetable_Company-main/       Super Admin Portal
├── Teachersportal_AI_based_timetable_Company-main/    Teacher Portal
├── *.zip                                              Source archives
└── README.md
```

## Contributing

1. Create a branch from the default branch.
2. Keep each change focused and follow the existing folder layout.
3. Run `npm run typecheck` and `npm run build` in every application you touch.
4. Describe how you verified the change, and add tests where possible.
5. Never commit `.env` files, credentials or real institutional data.

## License

No license file is included. The Organization Admin Portal's README describes the project as private and proprietary unless the owner states otherwise. Contact the repository owner before reusing the code.
