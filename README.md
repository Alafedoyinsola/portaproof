# PortaProof

**A milestone tracker for hackathon builders, designed to grow into verifiable on-chain milestones on Portaldot.**

PortaProof lets you record what you've built as you go: add milestones, move them from planned to done, and see your progress at a glance. The current release is a browser-only dashboard. Portaldot V3 testnet integration for on-chain milestone verification is the next step and is **not implemented yet**.

## Features

- Add milestones with a title and a short description of what you accomplished.
- Track each milestone as **Planned**, **In progress** or **Completed**.
- Delete milestones you no longer need.
- See totals at a glance: all milestones, completed milestones and completion percentage.
- Data persists in your browser's local storage (key `portaproof-milestones`). A few example milestones load on first visit.

## Tech stack

React 19, TypeScript and Vite 8, with plain CSS. No backend, wallet or environment variables are needed.

## Run locally

Requires Node.js 20.19+ or 22.12+ (the Vite 8 minimum).

```bash
git clone https://github.com/Alafedoyinsola/portaproof.git
cd portaproof
npm install
npm run dev          # http://localhost:5173
```

| Command | Purpose |
|---|---|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | ESLint |

## Project structure

```text
src/
├── App.tsx      # Milestone state, local-storage persistence, dashboard and form
├── App.css      # Dashboard styling
├── index.css    # Global styles
└── main.tsx     # React entry point
```

## Status and roadmap

| Area | Status |
|---|---|
| Milestone dashboard with local persistence | Working |
| Portaldot V3 testnet connection | Planned |
| On-chain milestone records and verification | Planned |

Milestones currently live only in the browser where they were created. Clearing site data removes them, and they are not shared across devices.

## License

No license has been chosen yet, so all rights are reserved by default.
