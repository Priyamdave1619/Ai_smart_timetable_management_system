# AI-Powered Institution Timetable Management Platform

An enterprise-grade, **multi-tenant SaaS platform** that lets colleges, universities, and
training companies manage their entire academic structure — departments, faculty, subjects,
rooms/labs, and weekly timetables — from one system, with **AI-assisted timetable
generation** and post-generation insights.

The platform is split into **four independent repositories** (one backend API + three
frontend portals) that together form a single product.

| # | Repository (as uploaded) | Role | Tech |
|---|---------------------------|------|------|
| 1 | `Backend_AI_college_timetable_system` | REST API, database, auth, business logic, AI integration | Node.js, Express, TypeScript, MongoDB |
| 2 | `CompanyAdmin_AI_base_timetable_Company` | **Super Admin / Company Admin Portal** | React, Vite, TypeScript, Tailwind |
| 3 | `org-admin-portal_AI_based_timetable_Company` | **Organization (College) Admin Portal** | React, Vite, TypeScript, Tailwind |
| 4 | `Teachersportal_AI_based_timetable_Company` | **Faculty / Teacher Portal** | React, Vite, TypeScript, Tailwind |

---

## Table of contents

1. [Problem statement](#1-problem-statement)
2. [Solution](#2-solution)
3. [System architecture](#3-system-architecture)
4. [Tech stack](#4-tech-stack)
5. [Roles, tenancy & access model](#5-roles-tenancy--access-model)
6. [Core features](#6-core-features)
7. [Repository structure](#7-repository-structure)
8. [Prerequisites](#8-prerequisites)
9. [Getting started — Backend](#9-getting-started--backend)
10. [Admin account creation (seed command)](#10-admin-account-creation-seed-command)
11. [Getting started — Frontend portals](#11-getting-started--frontend-portals)
12. [Environment variables reference](#12-environment-variables-reference)
13. [Authentication & authorization flow](#13-authentication--authorization-flow)
14. [AI-assisted timetable generation](#14-ai-assisted-timetable-generation)
15. [API documentation (Swagger)](#15-api-documentation-swagger)
16. [Deployment](#16-deployment)
17. [Troubleshooting](#17-troubleshooting)

---

## 1. Problem statement

Academic timetabling is a problem every college, university, and training institute faces
every semester, and it is almost always solved badly:

- **It's manual and error-prone.** Timetables are built in Excel or on a whiteboard by one
  overworked coordinator, who has to mentally track every faculty member's availability,
  every room's capacity, every lab's equipment, and every division's subject load at once.
  A single clash — the same faculty member double-booked, or two divisions assigned the
  same lab — is discovered only when students or staff complain.
- **There is no single source of truth.** Departments keep their own spreadsheets. When a
  faculty member goes on leave or a room is closed for maintenance, nobody downstream
  (students, other departments, admin) finds out until it's too late.
- **Onboarding and approvals are ad-hoc.** A new faculty member's account, department
  assignment, and subject allocation are handled over email/WhatsApp with no audit trail
  and no consistent approval workflow.
- **Institutions can't self-serve.** Software vendors typically hand-hold every college
  through setup individually — there's no way for a college to sign up, get approved, and
  start configuring its own academic structure and admins without a platform operator
  doing it for them.
- **No visibility for the people actually affected.** Faculty have no single place to see
  their own weekly schedule, and there's no lightweight way for them to register or update
  their own profile without going through IT.

In short: timetabling today is manual, siloed per-department, error-prone, and doesn't
scale past a single college without a platform team doing everything by hand.

## 2. Solution

This platform solves the problem with a **multi-tenant SaaS architecture** where:

- **One backend serves unlimited organizations** (colleges/universities), with every
  record scoped to `organizationId` so one institution can never see another's data.
- **Colleges self-register** and a **Platform Super Admin** reviews and approves them —
  at which point an **Org Admin** account is created automatically and credentials are
  emailed to the college's primary contact. No manual database work required.
- **Org Admins/HODs build their academic structure** (departments, academic years,
  semesters, divisions, subjects, buildings, rooms, labs, time slots, working days,
  holidays) through a dedicated portal, then allocate subjects to faculty.
- **Faculty self-register** using their organization's unique code and are approved by
  their Org Admin/HOD — or the Org Admin can create faculty accounts directly.
- **Timetables can be generated automatically** from the subject-faculty allocations,
  with hard conflict checks (faculty double-booking, room/lab double-booking, faculty
  daily workload limits) — or built and edited manually with the same conflict
  protection. An optional **AI insights** pass (via Groq) reviews the generated
  timetable and surfaces workload imbalances, gaps, and suggestions in plain language.
- **Every persona gets its own portal**, scoped only to the APIs and data it needs:
  Super Admins get platform oversight, Org Admins/HODs get full academic control,
  and Faculty get a read-focused portal for their own schedule and profile — so nobody
  sees more than their role requires, and nobody has to learn a bloated all-in-one UI.

## 3. System architecture

```
                              ┌──────────────────────────────┐
                              │        MongoDB (Atlas)        │
                              │  Org-scoped collections for   │
                              │  every academic entity        │
                              └───────────────┬───────────────┘
                                              │
                              ┌───────────────▼───────────────┐
                              │   Backend API (Express + TS)   │
                              │   /api/v1  ·  JWT auth · RBAC  │
                              │   Groq AI integration          │
                              └───┬───────────┬───────────┬────┘
                                  │           │           │
                 REST/JSON        │           │           │        REST/JSON
                 (Bearer JWT)     │           │           │        (Bearer JWT)
                    ┌─────────────▼──┐   ┌────▼──────────┐   ┌─────▼───────────┐
                    │ Super Admin    │   │ Org Admin      │   │ Teacher Portal  │
                    │ Portal :5174   │   │ Portal :5173   │   │ :5175           │
                    │ (Company Admin)│   │ (HOD/Org Admin)│   │ (Faculty/HOD)   │
                    └────────────────┘   └────────────────┘   └─────────────────┘
```

- All three frontends are independent **Vite + React SPAs** that talk to the **same**
  backend over `/api/v1`, differentiated purely by the **role** encoded in the logged-in
  user's JWT — the backend enforces what each role can see and do; the frontends simply
  don't expose UI for actions the role isn't allowed to perform.
- The backend is a single Express app, deployable as a normal Node server **or** as a
  Vercel serverless function (`api/index.ts` wraps the same `app`).

## 4. Tech stack

**Backend**
- Node.js + TypeScript, Express 4
- MongoDB + Mongoose (multi-tenant, `organizationId`-scoped schemas)
- JWT (access + refresh tokens), bcrypt password hashing
- Zod request validation
- Helmet, CORS, rate limiting, Morgan logging
- Swagger / OpenAPI 3.0 (`swagger-jsdoc` + `swagger-ui-express`)
- Nodemailer (credential + OTP emails)
- Groq SDK (`openai/gpt-oss-120b`) for AI timetable insights

**Frontends (all three portals)**
- React 18 + TypeScript
- Vite build tooling
- Tailwind CSS
- React Router v6
- Axios (with silent access-token refresh interceptor)
- `lucide-react` icons; Org Admin portal additionally uses `react-hook-form` + `zod` for
  form validation, Super Admin portal additionally uses `framer-motion` for UI motion.

## 5. Roles, tenancy & access model

| Role | Scope | Created by |
|------|-------|------------|
| `SUPER_ADMIN` | Platform-wide, no `organizationId` | Seed script (bootstrap) |
| `ORG_ADMIN` | One organization | Auto-created when Super Admin approves the org |
| `HOD` | One organization/department, same rights as Org Admin | Created by Org Admin |
| `FACULTY` | One organization/department, self + read-mostly | Self-register (approved by Org Admin/HOD) or created directly by Org Admin |
| `VIEWER` | Platform-wide, read-only | Registered by Super Admin |
| `STUDENT` | Reserved role (defined in RBAC, not yet wired to a portal) | — |

**Tenant isolation** is enforced at the middleware/controller level: every request other
than `SUPER_ADMIN` routes must resolve to a real `organizationId`
(`requireOrganizationContext`), and list/detail queries are filtered by that
`organizationId` — so an Org Admin at College A can never read or modify College B's
departments, faculty, or timetables.

## 6. Core features

**Multi-tenant organization lifecycle**
- Self-service organization registration (`POST /public/register-organization`)
- Super Admin approve / reject / suspend / reactivate
- Org Admin account auto-provisioned with a securely generated password on approval

**Academic structure**
- Departments, buildings, academic years, semesters, divisions
- Subjects (lecture/practical hours, lab requirement flag)
- Subject → Faculty allocations (the input to auto-generation)

**Facilities**
- Rooms (capacity, projector/smart board/AC flags), Laboratories (systems, software list)
- Time slots (with `BREAK` slot type) and working days per organization
- Holidays

**People & access**
- Faculty self-registration by organization code, with Org Admin/HOD approval inbox
- Org Admin can create faculty directly (auto-approved)
- JWT access + refresh tokens, forced password change on first login, OTP-based
  password reset

**Timetable engine**
- Manual entry with conflict checks: faculty clash, room clash, lab clash, division clash
- Faculty daily workload limit enforcement
- **Auto-generate** a division's full week from its subject allocations
- Swap / cancel entries, timetable history snapshots
- Free faculty / room / lab lookup for a given slot
- Optional **Groq AI insights** pass after generation (workload balance, gaps, suggestions)

**Portals**
- **Super Admin (Company Admin) Portal** — platform stats, org approvals, per-org AI
  settings
- **Org Admin Portal** — full academic + facility CRUD, faculty approvals, timetable
  editor & generator
- **Teacher Portal** — self-registration, "my timetable" grid, profile, notifications

## 7. Repository structure

```
project-root/
├── Backend_AI_college_timetable_system/     # Express + TS + MongoDB API
│   ├── api/index.ts                         # Vercel serverless entry (wraps src/app.ts)
│   ├── src/
│   │   ├── app.ts                           # Express app, middleware, Swagger routes
│   │   ├── server.ts                        # Local dev entry (app.listen)
│   │   ├── config/                          # env, db connection, swagger spec
│   │   ├── controllers/                     # one per resource (auth, org, faculty, timetable...)
│   │   ├── middleware/                      # auth (JWT), rbac, error handler
│   │   ├── models/                          # Mongoose schemas (User, Organization, Faculty...)
│   │   ├── routes/                          # one router per resource, mounted in routes/index.ts
│   │   ├── seed/seed.ts                     # ⭐ admin + demo data bootstrap — see §10
│   │   └── utils/                           # JWT, password gen, email, AI client, timetable generator
│   └── package.json
│
├── CompanyAdmin_AI_base_timetable_Company/  # Super Admin Portal (React/Vite)  → :5174
├── org-admin-portal_AI_based_timetable_Company/  # Org Admin Portal (React/Vite) → :5173
├── Teachersportal_AI_based_timetable_Company/    # Teacher Portal (React/Vite)   → :5175
│   (each frontend follows the same shape: src/{api,pages,components,context,lib,utils})
│
└── README.md                                # this file
```

## 8. Prerequisites

- **Node.js 20.x or later** (backend `engines` pins `24.x`; 20+ works for local dev)
- **npm** (all four repos use npm scripts)
- **MongoDB** — a local instance (`mongodb://127.0.0.1:27017`) or a free
  [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- (Optional) A [Groq API key](https://console.groq.com) for AI timetable insights
- (Optional) SMTP credentials for real credential/OTP emails — without them, emails are
  simply skipped/logged and you can read generated passwords from the terminal instead

## 9. Getting started — Backend

```bash
cd Backend_AI_college_timetable_system

# 1. Install dependencies
npm install

# 2. Configure environment — create a .env file in the repo root
#    (see §12 for the full variable reference)
cat > .env << 'EOF'
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/college_timetable_system
JWT_ACCESS_SECRET=replace_with_a_long_random_string
JWT_REFRESH_SECRET=replace_with_a_different_long_random_string
CLIENT_URL=http://localhost:5173
PLATFORM_ADMIN_EMAIL=platform-admin@timetable.local
PLATFORM_ADMIN_PASSWORD=SuperAdmin@123
EOF

# 3. Seed the database — creates the Super Admin and demo org/users (see §10)
npm run seed

# 4. Start the API in dev mode (auto-reload)
npm run dev
# API now running at http://localhost:5000
# Swagger docs at   http://localhost:5000/api-docs
```

Other useful scripts:

```bash
npm run build       # tsc compile to dist/ (for a plain Node deployment)
npm start           # run the compiled dist/server.js
npm run typecheck   # tsc --noEmit
```

## 10. Admin account creation (seed command)

The backend does **not** ask you to manually insert an admin user into MongoDB. Instead,
it ships a seed script that bootstraps the entire platform from a clean database in one
command:

```bash
npm run seed
```

`src/seed/seed.ts` runs the following, in order:

1. **Wipes** all relevant collections (`Role`, `Permission`, `User`, `Organization`,
   `Department`, `Building`, `AcademicYear`, `Semester`, `Division`, `Subject`, `Room`,
   `Laboratory`, `TimeSlot`, `WorkingDay`, `Faculty`, `Timetable`) — safe to re-run any
   time in development.
2. **Creates permissions and roles**: `SUPER_ADMIN`, `ORG_ADMIN`, `HOD`, `FACULTY`,
   `STUDENT`, `VIEWER`, each wired to a `MODULE × ACTION` permission matrix
   (`Organization/Department/Faculty/Student/Subject/Room/Laboratory/Timetable/User` ×
   `CREATE/READ/UPDATE/DELETE/MANAGE`).
3. **Creates the platform Super Admin** — the one true "admin creation" step — using the
   `PLATFORM_ADMIN_EMAIL` / `PLATFORM_ADMIN_PASSWORD` environment variables (falling back
   to `platform-admin@timetable.local` / `SuperAdmin@123` if unset). This account has
   `organizationId: null` and the `SUPER_ADMIN` role, so it can log in to the **Super
   Admin (Company Admin) Portal** immediately.
4. **Creates a fully-populated demo organization** ("Greenfield Institute of Technology",
   status `APPROVED`) with:
   - An **Org Admin** user (password auto-generated with `generateSecurePassword()`,
     `mustChangePassword: true`)
   - A department, building, academic year, semester, division
   - A classroom and a laboratory
   - Two subjects
   - An **HOD** user + Faculty profile
   - An **active teaching Faculty** user + Faculty profile, with subjects allocated
   - Two sample timetable entries (so the timetable grid isn't empty on first login)
   - One **PENDING faculty registration**, so you can immediately demo the Org
     Admin/HOD approval inbox
5. **Creates a second organization** ("Riverside University", status `PENDING`), so you
   can immediately demo the Super Admin's organization-approval screen.
6. **Prints every generated credential to the terminal**, for example:

```
[seed] Done! Sample login credentials:
  Super Admin (Company)     -> platform-admin@timetable.local / SuperAdmin@123
  Org Admin (Greenfield)    -> priya.mehta@greenfield.edu / <generated>
  HOD (Greenfield / CE)     -> rajesh.kumar@greenfield.edu / <generated>
  Faculty (Greenfield/CE)   -> ananya.shah@greenfield.edu / <generated>
  Organization code for teacher self-registration demo: GREEN482
  Pending organization (for approval demo): Riverside University
  Pending faculty (for approval demo): vikram.desai@greenfield.edu
```

Copy the printed values — they're randomly generated per run and are your login for each
portal on first use.

**To seed against a hosted (Atlas) database** instead of local Mongo, just point
`MONGO_URI` at your Atlas connection string for that one command:

```bash
MONGO_URI="mongodb+srv://<user>:<pass>@<cluster>/college_timetable_system" npm run seed
```

> Any *additional* Org Admins beyond the seeded demo one are never created by hand —
> they're always the automatic result of Super Admin approving a self-registered
> organization (`POST /organizations/:id/approve`), which is itself only reachable by a
> user logged in with the `SUPER_ADMIN` role created above.

## 11. Getting started — Frontend portals

Each portal is a standalone Vite app. Repeat for all three:

```bash
cd org-admin-portal_AI_based_timetable_Company    # or CompanyAdmin_.../ or Teachersportal_.../
npm install
npm run dev
```

| Portal | Repo folder | Dev port | Login as |
|--------|-------------|----------|----------|
| Org Admin Portal | `org-admin-portal_AI_based_timetable_Company` | `5173` | `ORG_ADMIN` / `HOD` |
| Super Admin (Company Admin) Portal | `CompanyAdmin_AI_base_timetable_Company` | `5174` | `SUPER_ADMIN` |
| Teacher Portal | `Teachersportal_AI_based_timetable_Company` | `5175` | `FACULTY` / `HOD` |

By default, each portal's Axios client (`src/api/client.ts`) points at the **deployed**
backend (`https://ai-college-timetable-system.vercel.app/api/v1`), so the portals work
out of the box against production data without any local backend running. To point a
portal at your **local** backend instead:

- **Org Admin / Teacher portals** — edit `target` in `vite.config.ts`'s dev proxy (or the
  hardcoded `API_BASE` in `src/api/client.ts`) to `http://localhost:5000`.
- **Super Admin portal** — set `VITE_API_URL=http://localhost:5000/api/v1` in a `.env`
  file in that repo's root (it already reads `import.meta.env.VITE_API_URL` with the
  deployed URL as fallback).

## 12. Environment variables reference

### Backend (`Backend_AI_college_timetable_system/.env`)

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `NODE_ENV` | No | `development` | Enables verbose Morgan logging in dev |
| `PORT` | No | `5000` | Local server port |
| `MONGO_URI` | **Yes** (for real data) | `mongodb://127.0.0.1:27017/college_timetable_system` | MongoDB connection string |
| `JWT_ACCESS_SECRET` | **Yes** in production | dev fallback | Signs short-lived access tokens |
| `JWT_REFRESH_SECRET` | **Yes** in production | dev fallback | Signs longer-lived refresh tokens |
| `JWT_ACCESS_EXPIRES` | No | `15m` | Access token lifetime |
| `JWT_REFRESH_EXPIRES` | No | `7d` | Refresh token lifetime |
| `CLIENT_URL` | No | `http://localhost:5173` | Used in outgoing email links |
| `SUPER_ADMIN_PORTAL_URL` / `ORG_ADMIN_PORTAL_URL` / `TEACHER_PORTAL_URL` | No | localhost ports 5174/5173/5175 | Portal links referenced by backend emails |
| `PLATFORM_ADMIN_EMAIL` | No | `platform-admin@timetable.local` | Email for the seeded Super Admin |
| `PLATFORM_ADMIN_PASSWORD` | No | `SuperAdmin@123` | Password for the seeded Super Admin — **change this for anything beyond local dev** |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_SECURE` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | No | empty | Outgoing credential/OTP emails; safely no-op if unset |
| `GROQ_API_KEY` | No | empty | Platform-wide fallback key for AI timetable insights |
| `GROQ_MODEL` | No | `openai/gpt-oss-120b` | Groq model used for insights |

### Frontends

None of the three portals require a `.env` file to run — each ships with a working
default (`API_BASE`) pointing at the deployed backend. The only optional override is:

| Variable | Repo | Purpose |
|----------|------|---------|
| `VITE_API_URL` | Super Admin (Company Admin) Portal only | Overrides the backend base URL (`.../api/v1`) |

For the Org Admin and Teacher portals, override the backend target directly in
`vite.config.ts` (dev proxy) or `src/api/client.ts` (`API_BASE` constant) if you need to
point at something other than the deployed API.

## 13. Authentication & authorization flow

1. **Login** — `POST /api/v1/auth/login` with `{ email, password }`. The backend checks
   the user's `status` (rejects `PENDING_APPROVAL` / non-`ACTIVE`), checks the parent
   organization's `status` (rejects if not `APPROVED`), then issues a JWT **access token**
   (short-lived) and **refresh token** (long-lived), both carrying `{ userId, role,
   organizationId, departmentId }`.
2. **Every protected request** sends `Authorization: Bearer <accessToken>`. The
   `requireAuth` middleware verifies and decodes it onto `req.user`.
3. **Role checks** — `requireRole(...roles)` / `requireSuperAdmin` /
   `requireOrgManager` (Super Admin, Org Admin, or HOD) gate individual routes.
4. **Tenant checks** — `requireOrganizationContext` rejects any non-Super-Admin request
   whose token has no `organizationId`.
5. **Token refresh** — all three frontends run an Axios response interceptor: on a `401`,
   it calls `POST /auth/refresh` with the stored refresh token, retries the original
   request once, and otherwise clears storage and redirects to `/login`.
6. **Forced password change** — accounts created by the seed script or by an
   Org Admin/Super Admin are flagged `mustChangePassword: true`; the frontends route the
   user to a change-password screen before letting them into the app shell.

## 14. AI-assisted timetable generation

- `POST /timetable/generate` (Org Admin/HOD) builds a division's weekly grid from its
  `SubjectAllocation` records, filling available time slots while enforcing:
  - no faculty double-booking across the organization
  - no room/lab double-booking
  - no division double-booking
  - faculty daily workload ceilings
- After generation, an **optional** call to `src/utils/timetableAiInsights.ts` sends the
  resulting grid to **Groq** (`openai/gpt-oss-120b` by default) and returns a plain-language
  summary — workload imbalances, gaps in a division's day, or scheduling suggestions.
- The Groq key can be set **per-organization** (`PUT /organizations/:id/ai-settings`,
  Super Admin only, stored non-returned/`select: false` on the `Organization` document) or
  fall back to the platform-wide `GROQ_API_KEY` env var. If neither is set, generation
  still works — only the AI insights step is skipped.

## 15. API documentation (Swagger)

The backend serves interactive, "Try it out"-capable API docs directly:

| URL | Description |
|-----|--------------|
| `http://localhost:5000/api-docs` | Swagger UI |
| `http://localhost:5000/api-docs.json` | Raw OpenAPI 3.0 spec |
| `https://ai-college-timetable-system.vercel.app/api-docs` | Same, against the deployed API |

To test a protected endpoint in Swagger UI:

1. `Auth → POST /auth/login` with a seeded account (e.g. the Super Admin credentials from
   §10).
2. Copy `data.accessToken` from the response.
3. Click **Authorize**, enter `Bearer <accessToken>`.
4. Call any secured endpoint — the padlock stays authorized across calls.

OpenAPI source of truth: `src/config/swagger.ts`.

## 16. Deployment

The backend is designed to deploy on **Vercel as a serverless function**:

- `api/index.ts` exports the same Express `app` from `src/app.ts` — Vercel's `@vercel/node`
  runtime compiles it and its `src/` imports at build time, so there is **no `dist/`
  build step** (`vercel-build` is intentionally a no-op echo — see the repo's own
  `DEPLOY.md` for the full explanation if the build log looks unfamiliar).
- **Vercel project settings**: Root Directory = the backend folder; Framework Preset =
  *Other*; Build/Output = defaults; Node.js version 20.x.
- **Required environment variables in Vercel**: `MONGO_URI` (Atlas, not localhost),
  `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, plus the portal URLs and, optionally,
  `GROQ_API_KEY` / `SMTP_*`.
- Each frontend deploys independently as a static Vite build (`npm run build` → `dist/`)
  to Vercel, Netlify, or any static host — each repo already includes a `vercel.json`.
- To seed a freshly-deployed **Atlas** database, run the seed command locally against it
  once (§10) — the seed script is a one-off bootstrap, not something that runs on every
  deploy.

## 17. Troubleshooting

- **`npm run seed` connects but nothing is created** — check `MONGO_URI` actually points
  at the database you're inspecting; the script logs the connected database name on
  startup (`[seed] connected to <dbname>`).
- **Login fails with "Your organization's account is not currently active"** — the user's
  organization hasn't been approved yet (Super Admin must call `POST
  /organizations/:id/approve`), or it was suspended.
- **Login fails with "Your account is pending approval"** — a self-registered faculty
  account hasn't been approved by an Org Admin/HOD yet.
- **Swagger UI loads blank in production** — this is the CSP/static-asset issue already
  worked around in `app.ts` (CSP disabled + Swagger UI loaded from a CDN instead of
  `node_modules`); if you still see a blank page, check the browser console for a blocked
  CDN request.
- **A frontend portal can't reach your local backend** — confirm you changed the right
  place (`vite.config.ts` proxy target *or* `src/api/client.ts` `API_BASE`, depending on
  the portal — see §11) and that the backend is actually running on port `5000`.
