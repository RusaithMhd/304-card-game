# 304 Friends

A web-based adaptation of the Sri Lankan 304 card game with a multiplayer-oriented lobby and TypeScript game logic.

[Open the public lobby](https://304-card-game.vercel.app/)

## Overview

The application brings a traditional card game to the browser, with account entry, a lobby and game-oriented state. The repository includes tests focused on game logic and backend architecture. The lobby was accessible during review; online room creation, guest games, scoring and match synchronization still need functional testing.

## Technology

- Next.js 15, React 19, TypeScript and Tailwind CSS
- Supabase JavaScript client for data integration
- Zustand for state and Framer Motion for interaction
- Vitest for logic and integration-oriented tests

## Project structure

| Folder | Responsibility |
| --- | --- |
| `src/app/` | Application routes |
| `src/components/` | User interface |
| `src/lib/` | Shared game and integration utilities |
| `src/stores/` | State |
| `tests/` | Vitest suites |

## Getting started

Use a supported Node.js release compatible with the project lockfile. Configure an isolated Supabase project using the repository environment template, and review the SQL/data setup before running multiplayer workflows.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

PowerShell: `Copy-Item .env.example .env.local`.

Configure the public Supabase URL and anon key with correct database policies. If the server-only service-role key is needed, keep it exclusively on the server and never commit it or expose it in client-side code.

Open [localhost:3000](http://localhost:3000).

| Script | Purpose |
| --- | --- |
| `npm run test` | Run Vitest suites |
| `npm run test:watch` | Watch tests |
| `npm run build` | Build production application |
| `npm run start` | Serve a successful production build |

The manifest declares `npm run lint`; verify lint configuration before relying on the command, especially before any Next.js 16 upgrade.

## Validation checklist

- [ ] Correct game rules, scoring and invalid-move handling
- [ ] Room membership and state synchronization in two independent sessions
- [ ] Accessible email/password labels, named icon controls and keyboard interaction
- [ ] Responsive card layout at common mobile, tablet and desktop widths

Add authentic lobby and game screenshots after validation.

> Development status: repository structure and scripts are documented here. A clean build, full workflow test, accessibility audit and production deployment verification are still required.
