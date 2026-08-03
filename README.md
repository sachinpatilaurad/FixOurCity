# FixOurCity — Civic Defect Reporting & Municipal Operations Platform

> FixOurCity is a production-grade, enterprise civic issue reporting and municipal workflow management platform built using Node.js, Express, MongoDB, React 19, Vite, and Tailwind CSS v4.

---

## 🌟 Architecture Overview

```
                                  ┌──────────────────────────────┐
                                  │   FixOurCity Web Frontend    │
                                  │   (React 19 + Vite + Tailwind)│
                                  └──────────────┬───────────────┘
                                                 │
                                                 ▼
                                  ┌──────────────────────────────┐
                                  │   REST API Gateway & RBAC    │
                                  │   (Express.js + JWT Interceptor)
                                  └──────────────┬───────────────┘
                                                 │
            ┌──────────────────┬─────────────────┼──────────────────┬──────────────────┐
            ▼                  ▼                 ▼                  ▼                  ▼
     ┌──────────────┐   ┌──────────────┐  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
     │ Auth Module  │   │ Issue Module │  │ Workflow Engine│  │ Assignment   │   │ Authority &  │
     │ JWT / Refresh│   │ 2DSphere GIS │  │ State Machine│   │ Work Orders  │   │ Admin Module │
     └──────────────┘   └──────────────┘  └──────────────┘   └──────────────┘   └──────────────┘
                                                 │
                                                 ▼
                                  ┌──────────────────────────────┐
                                  │ MongoDB / In-Memory Database │
                                  │ Dual-Mode Fallback Engine    │
                                  └──────────────────────────────┘
```

---

## 👥 Supported Roles & Workflows

1. **Guest User:** Explore public city defect GIS map, upvote reported issues, view platform statistics.
2. **Citizen:** Submit 30-second defect reports with GPS location and photo evidence, track ticket resolution timeline (`Reported` ➔ `Assigned` ➔ `In Progress` ➔ `Resolved`).
3. **Municipal Authority:** Triage incoming ward reports, verify issue legitimacy, adjust SLA priority tiers, dispatch work orders to empaneled contractors, inspect completion photo proof, and approve ticket closure.
4. **Empaneled Contractor:** View assigned field work orders, accept/start repair work, pause/resume for material delays, upload post-repair evidence photos, and track SLA performance rating.
5. **Administrator:** System governance, user directory role assignments, category SLA hour definitions, platform configuration, and immutable audit log streams.

---

## 🚀 Quick Start & Installation

### Prerequisites
- Node.js v18+
- npm v9+
- Docker & Docker Compose (Optional for containerized deployment)

### 1. Running Locally with Docker Compose

```bash
docker-compose up --build
```
- Access Frontend: `http://localhost:3000`
- Access Backend API: `http://localhost:5000`

---

### 2. Manual Local Development Setup

#### Backend Engine (Port 5000)
```bash
cd server
npm install
node src/index.js
```

#### Frontend Client (Port 3000)
```bash
cd client
npm install
npm run dev
```

---

## 🛡️ Production Verification & Quality Assurance

- **Code Splitting:** React `lazy()` & `Suspense` route chunking reduces initial bundle size to **< 340kB**.
- **Automated Verification:** Verified via zero-error production build (`npm run build`).

---

© 2026 FixOurCity Civic Operations Engine.
