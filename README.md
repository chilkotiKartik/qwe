<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Overview"/>

<a href="https://github.com/chilkotikartik/qwe"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=Overview%20%E2%80%94%20React%20%C2%B7%20TypeScript%20%C2%B7%20Tailwind%20CSS%3BField%20Ledger%20%28Plan2Reality%29%20bridges%20construction%20planning%20and%20on-site%20execution%20by%20synchroni...%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="Overview animated summary"/></a>

<img src="https://img.shields.io/badge/React-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="React"/> <img src="https://img.shields.io/badge/TypeScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="TypeScript"/> <img src="https://img.shields.io/badge/Tailwind%20CSS-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Tailwind CSS"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Overview

**Field Ledger (Plan2Reality)** bridges construction planning and on-site execution by synchronizing live field progress with 3D site visualization, CPM schedule analysis, conflict detection, automated evidence matching, and role-based operational audit trails.

## Capabilities

- **3D Site Visualization:** Interactive 3D rendering powered by `@react-three/fiber` and `@react-three/drei`.
- **Critical Path & Conflict Detection:** Real-time schedule tracking and milestone conflict checks.
- **Evidence & Audit Trails:** Automated field evidence matching and role-based operational logging.
- **Type-Safe Routing & State:** Built on TanStack Start, TanStack Router (`src/routeTree.gen.ts`), and TanStack React Query.

## Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, Radix UI, Lucide Icons, `cmdk`
- **3D Engine:** `@react-three/fiber`, `@react-three/drei`
- **Data & Backend:** Supabase (`supabase/migrations`, `supabase/config.toml`), TanStack React Query
- **Tooling:** Vite, ESLint, Prettier, Bun / npm compatible

## Getting Started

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

## Project Structure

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

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=OVERVIEW%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
