# Markdown Studio

Markdown Studio is a full-stack web-based Markdown editor with live GitHub Flavored Markdown (GFM) preview, customizable typography and light/dark themes, undo/redo history, local document persistence, and server-side A4 PDF export via Puppeteer.

- **Live Deployment**: [https://markdown-studio.onrender.com/](https://markdown-studio.onrender.com/)
- **Repository**: [https://github.com/itsdewendra/markdown-studio](https://github.com/itsdewendra/markdown-studio)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Configuration and Environment Variables](#configuration-and-environment-variables)
- [Build, Run, and Test](#build-run-and-test)
- [Docker Deployment](#docker-deployment)
- [Security and Privacy](#security-and-privacy)
- [Screenshots](#screenshots)

---

## Overview

The application serves both a React 19 + Vite frontend and an Express PDF rendering backend from a single Node.js service (`api/index.ts`). In development, Express mounts Vite in middleware mode; in production (such as Render via `Dockerfile`), it serves the compiled `dist/` static bundle alongside `/api/health` and `/api/export-pdf`.

---

## Architecture

```mermaid
flowchart LR
    Browser["React 19 Editor UI (src/App.tsx)"] -->|"LocalStorage + Undo/Redo"| State["useLocalStorage & useHistory"]
    Browser -->|"POST /api/export-pdf (HTML + Theme + Styles)"| Express["Express Server (api/index.ts :3000)"]
    Express -->|"Dev Mode"| ViteDev["Vite Middleware"]
    Express -->|"Production / Render"| Dist["Static Bundle (dist/)"]
    Express -->|"HTML -> A4 PDF Buffer"| Puppeteer["Puppeteer / @sparticuz/chromium"]
```

### Project Structure

```text
markdown-studio/
|-- api/index.ts                # Express server, Vite middleware, /api/health, /api/export-pdf
|-- app/applet/                 # Endpoint health and Puppeteer verification scripts
|-- src/
|   |-- App.tsx                 # Main editor shell, document state, export triggers
|   |-- main.tsx                # React DOM mount
|   |-- types.ts                # Document and PreviewStyles interfaces
|   |-- components/             # Editor, Preview, Sidebar, Topbar, and Radix UI primitives
|   |-- hooks/                  # use-history.ts and use-local-storage.ts
|   `-- lib/utils.ts            # Tailwind class merging helpers
|-- Dockerfile                  # Node 20 container image with Chromium dependencies for Render
|-- vercel.json                 # Optional Vercel rewrite configuration for /api/(.*)
|-- vite.config.ts              # Vite + Tailwind v4 configuration
`-- .env.example                # Environment variable template
```

---

## Features

- **Real-Time Markdown & GFM Preview**: Renders headings, tables, task lists, blockquotes, and syntax-highlighted code blocks via `react-markdown`, `remark-gfm`, and `react-syntax-highlighter`.
- **High-Fidelity PDF Export**: Sends styled HTML to `POST /api/export-pdf`, rendering print-background A4 PDF documents in headless Chromium (`puppeteer` locally/Render or `puppeteer-core` + `@sparticuz/chromium` when `VERCEL` is set).
- **Document Management & History**: Multi-document sidebar persisted in browser `localStorage` (`md-documents`, `md-current-doc`, `md-theme`, `md-styles`) with undo/redo stacks.
- **Customizable Themes and Typography**: Toggle light and dark themes and customize font families and base sizes for both live preview and exported PDFs.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 19, TypeScript (`~5.8.2`), Vite 6, Tailwind CSS v4 (`@tailwindcss/vite`), Radix UI, Motion, Lucide React |
| Markdown & Export | `react-markdown`, `remark-gfm`, `react-syntax-highlighter`, `html2pdf.js`, Puppeteer (`^24.41.0`) |
| Backend | Node.js, Express (`^4.21.2`), `tsx` (`^4.21.0`) |

---

## Prerequisites

- **Node.js**: `v20+` LTS recommended (`Dockerfile` targets `node:20-slim`)
- **npm**: `v10+`
- **Chromium**: Downloaded by Puppeteer for local/Docker PDF generation

---

## Configuration and Environment Variables

Copy `.env.example` to `.env` if setting optional runtime configuration:

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `PORT` | Optional | `3000` | HTTP server bind port in `api/index.ts`. |
| `NODE_ENV` | Optional | `development` | Set to `production` to serve built `dist/` assets instead of Vite dev middleware. |
| `RENDER` | Optional | - | Set to `true` on Render to serve static `dist/` assets. |
| `GEMINI_API_KEY` | Optional | - | Placeholder defined in `.env.example` and `vite.config.ts` (not used by active editor/export routes). |
| `APP_URL` | Optional | - | Public application URL referenced in `.env.example`. |

---

## Build, Run, and Test

```bash
git clone https://github.com/itsdewendra/markdown-studio.git
cd markdown-studio
npm install
```

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Express + Vite development server on `http://localhost:3000`. |
| `npm run lint` | Run TypeScript typechecking (`tsc --noEmit`). |
| `npm run build` | Build production frontend assets into `dist/` (`vite build`). |
| `npm start` | Start the Express server via `tsx api/index.ts`. |

---

## Docker Deployment

The repository includes a `Dockerfile` configured for Render (`node:20-slim`, Chromium shared libraries, `npx puppeteer browsers install chrome`, `npm run build`, exposing port `3000`).

---

## Security and Privacy

- Document drafts, theme preferences, and style configurations are stored locally in browser `localStorage`.
- Do not commit `.env` files containing credentials; `.gitignore` ignores `.env` and `.env.*` while preserving `.env.example`.
