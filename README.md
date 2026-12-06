<div align="center">

# 🏗️ Field Ledger (`Plan2Reality`) — SIH 2026

**Intelligent construction field operations, 3D site scene visualization, Critical Path Method (CPM) analysis, and evidence-backed project ledger.**

[![TanStack Start](https://img.shields.io/badge/TanStack-Start_%26_Router-FF4154?style=flat-square)](https://tanstack.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/3D-React_Three_Fiber-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://docs.pmnd.rs/react-three-fiber/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_Storage-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**Field Ledger (Plan2Reality)** bridges construction planning and on-site execution by synchronizing live field progress with 3D site visualization, CPM schedule analysis, conflict detection, automated evidence matching, and role-based operational audit trails.

## ✨ Capabilities

- **3D Site Visualization:** Interactive 3D rendering powered by `@react-three/fiber` and `@react-three/drei`.
- **Critical Path & Conflict Detection:** Real-time schedule tracking and milestone conflict checks.
- **Evidence & Audit Trails:** Automated field evidence matching and role-based operational logging.
- **Type-Safe Routing & State:** Built on TanStack Start, TanStack Router (`src/routeTree.gen.ts`), and TanStack React Query.

## 🛠️ Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, Radix UI, Lucide Icons, `cmdk`
- **3D Engine:** `@react-three/fiber`, `@react-three/drei`
- **Data & Backend:** Supabase (`supabase/migrations`, `supabase/config.toml`), TanStack React Query
- **Tooling:** Vite, ESLint, Prettier, Bun / npm compatible

## 🚀 Getting Started

```bash
npm install         # or bun install
cp .env.example .env
npm run dev
```

Build & preview:

```bash
npm run build
npm run preview
```

## 📂 Project Structure

```text
.
├── src/
│   ├── routes/         # File-based TanStack Router routes
│   ├── components/     # UI & 3D site components
│   ├── hooks/          # Custom React hooks
│   ├── integrations/   # Client integrations
│   └── lib/            # Shared utilities & domain logic
├── supabase/           # Database migrations & local config
└── vite.config.ts
```
