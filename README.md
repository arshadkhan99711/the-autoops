# The Autoops

> **Your AI Engineer That Never Sleeps.**  
> *Software Operations. On Autopilot.*

**The Autoops** is a full-stack, AI-powered autonomous software operations platform that monitors running infrastructure, detects failures, correlates logs and source code to isolate root causes, generates before-and-after code patches, verifies changes in a compilation sandbox, and gates production deployments behind authorized human approval.

---

## Key Features

- **Interactive 3D Home Topology (`Three.js` / WebGL)**
  - Real-time 3D cluster visualization on the landing page featuring **The Autoops Core**, multi-part service/database towers (`Edge Gateway`, `checkout-gateway`, `auth-edge-proxy`, `Primary Postgres`, `Redis & Queue`), curved data conduits with instanced packet streams, and fault/recovery shockwaves synchronized to a 4-stage autonomous pipeline.
  - Includes automatic fallback to a 2D Canvas/SVG topology when WebGL is unavailable and respects `prefers-reduced-motion`.
- **Authenticated Workspace Gate & Navigation**
  - All console views (Dashboard, Incident Detection, Root Cause AI, Automated Fixes, Incident History, Integrations, Security & Settings) require Firebase Authentication.
  - Signing out clears the active session and returns immediately to the public home screen; workspace navigation includes a persistent **Back** history stack and **Log Out** controls.
- **Operations Dashboard & Live Runtime Telemetry**
  - Displays system health, active vs. resolved incident counts, CPU/memory/API latency/error-rate visualizations, cluster topology, and recent activity logs, backed by live backend host metrics from `GET /api/telemetry/live`.
- **AI Incident Detection & Root Cause Analysis**
  - Filterable incident feed supporting **Critical**, **High**, **Medium**, and **Low** severities plus manual incident submission.
  - Server-side Gemini AI diagnostics (`POST /api/ai/analyze-incident`) inspecting stack traces, source code snippets, and historical incident patterns to output confidence-scored root causes, reasoning steps, and remediation guidance.
- **Automated Fixes, AST Verification & Honest Deployment**
  - Generates candidate patches (`POST /api/ai/generate-patch`) with side-by-side before/after code diffs.
  - Runs real server-side TypeScript/JavaScript syntax AST compilation (`esbuild.transform`), differential checks, and static security scans (`POST /api/ops/run-tests`).
  - Enforces **human approval** before rollout, supports rollbacks, generates post-mortem reports (`POST /api/ai/incident-report`), and distinguishes transparently between **live webhook deployments** (HTTP 2xx confirmed by a connected target) and **sandbox dry-run verification** when no external deployment target is connected.
- **Integrations Hub & Security**
  - Supports **GitHub, GitLab, Docker, Kubernetes, AWS, Google Cloud, Microsoft Azure, Slack, Datadog, and Prometheus**.
  - Server-side integration verification (`POST /api/integrations/verify`) enforces SSRF protection (blocking private, loopback, and metadata IP ranges) and seals tokens in AES-256-GCM envelopes.
  - Role-based access control (`viewer`, `operator`, `admin`), immutable audit trails, and hardened Firestore security rules.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, Motion (`motion/react`), Lucide Icons |
| **3D & Visualization** | Three.js (`OrbitControls`, `RoomEnvironment`, `InstancedMesh`), HTML5 2D Canvas |
| **Backend** | Express 4, `tsx`, Node.js, `esbuild` (sandbox AST verification), Google GenAI SDK (`@google/genai`) |
| **Auth & Database** | Firebase Authentication, Cloud Firestore, `@firebase/eslint-plugin-security-rules` |

---

## Project Structure

```text
.
├── index.html                      # Entry HTML, fonts (Outfit, Plus Jakarta Sans, JetBrains Mono), favicon
├── server.ts                       # Express + Vite middleware server & API endpoints
├── package.json                    # Scripts and dependencies
├── .env.example                    # Environment variable template
├── firebase-applet-config.json     # Firebase project and Firestore database configuration
├── firebase-blueprint.json         # Firestore entity schemas & collection definitions
├── firestore.rules                 # Production Firestore security rules (RBAC & field validation)
├── firestore.rules.test.ts         # Security rules test suite specification
├── security_spec.md                # Threat model and rules verification checklist
└── src/
    ├── App.tsx                     # Root workspace shell, Firebase Auth gate, history stack, state sync
    ├── index.css                   # Tailwind v4 configuration & 2D motion keyframes
    ├── types/ops.ts                # Shared TypeScript interfaces (Incident, AuditLogEntry, IntegrationItem, etc.)
    ├── data/sampleData.ts          # Baseline demo incidents, integrations, deployments, and audit records
    ├── lib/firebase.ts             # Firebase app/auth/Firestore initialization & error handling
    └── components/
        ├── LandingPage.tsx         # Public home page with 3D hero, pipeline sequencer, and capabilities
        ├── AutonomousOps3D.tsx     # Interactive Three.js 3D topology scene
        ├── AutonomousTopology2D.tsx# 2D Canvas/SVG topology (dashboard & WebGL fallback)
        ├── BrandLogo.tsx           # Geometric SVG logo mark for The Autoops
        ├── AuthModal.tsx           # Google Sign-In, email/password sign-up/login, password reset
        ├── DashboardView.tsx       # System health KPIs, cluster view, live metrics
        ├── TelemetryCharts.tsx     # Interactive CPU, memory, latency, and error-rate charts
        ├── IncidentsView.tsx       # Severity-filtered incident queue & creation form
        ├── RootCauseView.tsx       # AI Root Cause Analysis workspace
        ├── AutomatedFixesView.tsx  # Code patch diffing, AST test runner, human approval & rollout
        ├── HistoryView.tsx         # Searchable/filterable resolved incidents & deployment ledger
        ├── IntegrationsView.tsx    # External service connectors & encrypted credential setup
        ├── SettingsSecurityView.tsx# Profile preferences, RBAC roles, audit log viewer, sign-out
        └── ErrorBoundary.tsx       # React error boundary for Firestore and runtime faults
```

---

## Getting Started

### Prerequisites

- **Node.js** 20+ (with `npm` or `bun`)
- A **Gemini API key** (`GEMINI_API_KEY`) for AI root-cause analysis, patch generation, and post-mortem reports
- A configured **Firebase** project (Authentication + Cloud Firestore) matching `firebase-applet-config.json`

### Installation

```bash
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and configure the required values:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
APP_URL="http://localhost:3000"

# Optional: secret used to derive the server-side AES-256-GCM key for integration credentials
CREDENTIAL_ENCRYPTION_KEY="YOUR_SECRET_PASSPHRASE"

# Optional: defaults to 3000
PORT=3000
```

> **Note on Firebase Auth:** Google Sign-In works out of the box once authorized domains include your host. If using Email/Password sign-up or login, ensure the **Email/Password** provider is enabled in the Firebase Console under **Authentication > Sign-in method**.

### Running Locally

Start the development server (Express API + Vite middleware on port `3000`):

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Express + Vite development server via `tsx server.ts` on port `3000`. |
| `npm run build` | Builds the production frontend bundle into `dist/` with Vite. |
| `npm run start` | Runs `server.ts` serving API routes and static files from `dist/`. |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`). |
| `npm run preview` | Previews the built Vite bundle locally. |
| `npm run clean` | Removes `dist/` and compiled `server.js` artifacts. |

---

## Backend API Endpoints

| Method & Path | Purpose |
| --- | --- |
| `GET /api/telemetry/live` | Returns live Node.js host CPU %, memory %, heap usage, event loop lag, and uptime. |
| `POST /api/ai/analyze-incident` | Runs Gemini root-cause analysis over logs, code snippets, and historical incidents. |
| `POST /api/ai/generate-patch` | Generates a minimal before/after code fix and verification test assertions. |
| `POST /api/ai/incident-report` | Produces a structured post-mortem report grounded in actual verification state. |
| `POST /api/ops/run-tests` | Compiles candidate patches with `esbuild`, checks differential integrity, and scans for unsafe patterns. |
| `POST /api/integrations/verify` | Validates external integration URLs against SSRF rules, probes reachability, and encrypts credentials with AES-256-GCM. |
| `POST /api/ops/deploy` | Requires `approvalConfirmed: true`; dispatches a signed payload to a connected webhook or returns an honest `dry_run_only` verification result. |

---

## Security & Data Model

- **Firestore Rules & Blueprint:** Collections (`users`, `users/{uid}/private`, `admins`, `incidents`, `integrations`, `deployments`, `auditLogs`) are documented in `firebase-blueprint.json` and enforced by `firestore.rules` with owner scoping, field length limits, immutable audit logs, and admin overrides.
- **No Unverified Deployments:** `POST /api/ops/deploy` never marks a fix as `Deployed` unless a connected external endpoint returns an HTTP `2xx` response.
- **Server-Side Secrets:** `GEMINI_API_KEY` and `CREDENTIAL_ENCRYPTION_KEY` remain strictly server-side inside `server.ts`.

---

*Let AI handle the incidents. Let humans build the future.*
