# Self-Management Platform Frontend

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Clerk](https://img.shields.io/badge/Auth-Clerk_Orgs-6C47FF)

Multi-tenant web frontend for healthcare self-management operations — built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS 4**, powered by the companion FastAPI backend [`bayronrc/selfmanagement_application_api`](https://github.com/bayronrc/selfmanagement_application_api).

---

## Architecture

```mermaid
flowchart LR
    User["Authenticated User<br/>(Active Clerk Org)"]
    UI["Next.js 16 App Router<br/>(React 19 + TanStack Table)"]
    API["FastAPI Backend<br/>(selfmanagement_application_api)"]
    DB[("PostgreSQL 17")]

    User --> UI
    UI -->|"Bearer JWT (org_id, role)"| API
    API --> DB
```

### Key Modules

- **Multi-Organization Auth:** Clerk authentication with active organization context and role-aware navigation.
- **Clinical Order Batches:** Excel ingestion, preview tables (`@tanstack/react-table`), and batch upload to FastAPI.
- **RIPS & CUV Validation:** Upload and paginated tracking of Colombian RIPS (Res. 0948) and CUV validation files.
- **Notifications:** Real-time-ready inbox with unread counters and mark-as-read actions.

---

## Getting Started

### 1. Configure environment variables

```bash
cp .env.example .env.local
```

### 2. Install dependencies & run

```bash
npm ci
npm run dev
```

Open `http://localhost:3000`.

### 3. Type Check

```bash
npm run typecheck
```

---

## Author

**Bayron Rosero** — Backend Engineer (Python & TypeScript)
- Portfolio: [bayronrc.vercel.app](https://bayronrc.vercel.app)
- LinkedIn: [linkedin.com/in/bayron](https://www.linkedin.com/in/bayron/)
- GitHub: [@bayronrc](https://github.com/bayronrc)
