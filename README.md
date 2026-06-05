# Hospital AI

Monorepo containing four front-end applications for an AI-assisted hospital management platform: a patient-facing app, a doctors' workspace, a hospital admin dashboard, and a superadmin console.

Each app is a standalone React 19 + TypeScript + Vite project. They are developed in their own GitHub repositories and included here as git submodules at the repository root so the full source can be browsed in one place.

## Live Demos

| App | URL | Credentials |
| --- | --- | --- |
| Patients | https://patients.hospital-ai.uz/login | Code: `1234` |
| Doctors | https://doctors.hospital-ai.uz/login | `demo@hospital.ai` / `demo123` |
| Hospital Dashboard (Clinic) | https://clinic.hospital-ai.uz/login | Press **Login** (no credentials required) |
| Superadmin | https://superadmin.hospital-ai.uz/login | `super@hospital.ai` / `super123` |

## Cloning

This repo uses git submodules. A plain `git clone` will leave the four app folders empty.

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/HasanboyZafarov/hospital-ai.git
```

Already cloned without `--recurse-submodules`? Initialize them:

```bash
git submodule update --init --recursive
```

Pull latest submodule commits later:

```bash
git submodule update --remote --merge
```

## Applications

| App | Folder | Dev Port | Repository |
| --- | --- | --- | --- |
| Patients | `hospital-ai-patients` | 3002 | https://github.com/HasanboyZafarov/hospital-ai-patients |
| Doctors | `hospital-ai-doctors` | 3001 | https://github.com/HasanboyZafarov/hospital-ai-doctors |
| Hospital Dashboard | `hospital-dashboard` | default (5173) | https://github.com/dovudbek7/hospital-dashboard |
| Superadmin | `hospital-ai-superadmin` | 3003 | https://github.com/HasanboyZafarov/hospital-ai-superadmin |

> Use the GitHub links above to view commit history. For the full source, open the matching folder at the repo root.

### Patients (`hospital-ai-patients`)
Patient-facing PWA / Telegram Mini App. Includes appointment flow, AI chat (markdown + GFM), i18n, and Telegram SDK integration.
Key deps: `@telegram-apps/sdk`, `react-markdown`, `remark-gfm`, `i18next`, `@tanstack/react-query`, `zustand`.

### Doctors (`hospital-ai-doctors`)
Doctor workspace for managing patients, appointments, and AI-assisted notes. Multi-language UI.
Key deps: `react-router-dom`, `@tanstack/react-query`, `i18next`, `zustand`, `axios`.

### Hospital Dashboard (`hospital-dashboard`)
Per-hospital admin dashboard. Analytics, charts, staff/patient management. Uses Tailwind 3 + shadcn-style primitives.
Key deps: `recharts`, `class-variance-authority`, `tailwind-merge`, `sonner`, `clsx`.

### Superadmin (`hospital-ai-superadmin`)
Top-level admin console for managing hospitals, plans, and global settings. Uses the React Compiler (Babel plugin).
Key deps: `babel-plugin-react-compiler`, `@tanstack/react-query`, `zustand`, `axios`.

## Tech Stack (shared)

- React 19 + TypeScript
- Vite 8
- Tailwind CSS (v4 for the three AI apps, v3 for `hospital-dashboard`)
- TanStack Query for server state
- Zustand for client state
- Axios for HTTP
- React Router v7
- ESLint + typescript-eslint

## Getting Started

Requirements: Node.js 20+ and npm. See [Cloning](#cloning) above to fetch submodule sources.

Run any app standalone:

```bash
cd hospital-ai-patients   # or any other app folder
npm install
npm run dev
```

Common scripts (all apps):

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Type-check + production build |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

Default dev ports: patients `3002`, doctors `3001`, superadmin `3003`, dashboard `5173`. Adjust in each app's `vite.config.ts` / `package.json` if a port is taken.

## Repository Layout

```
hospital-ai/
├── hospital-ai-patients/
├── hospital-ai-doctors/
├── hospital-ai-superadmin/
├── hospital-dashboard/
└── README.md
```

Each app has its own `README.md` and `frontend-*.md` design notes inside its folder.

## Deployment

All four apps ship a `vercel.json` and are deployed independently on Vercel.
