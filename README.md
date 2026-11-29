![CyberLab](assets/banner.gif)

# CyberLab

[![Live App](https://img.shields.io/badge/Live%20App-cyberlab27.pages.dev-22D3EE)](https://cyberlab27.pages.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An interactive cybersecurity and computer science learning environment — **333 lessons, 32 levels, 29 labs, 16 missions, 19 CTF challenges.**

**[Try the live app →](https://cyberlab27.pages.dev)**

---

## What is CyberLab?

CyberLab is a complete full-stack web application: a progressive web app (PWA) frontend hosted on Cloudflare Pages, a Cloudflare Workers API for accounts and progress sync, and a Cloudflare D1 database. This repository contains everything needed to run and deploy it — clone it, install, build, and deploy (see [SETUP.md](SETUP.md)).

## Features

- **333 Learning Lessons** — textbook-style lessons (topic → main point → definitions → worked example → exercises), each with a six-part "why" explanation panel
- **32 Progressive Levels** — Levels 0–31, from orientation and diagnostics through hacking tracks to CSE gap subjects (Data Structures, DBMS, Theory of Computation, Compiler Design, AI/ML basics)
- **Interactive Practical Labs** — hands-on labs with a live try-area beside the instructions; code genuinely runs: JavaScript natively in the browser, Python via Pyodide, and other languages (C, C++, Java, Go, Rust, Bash, TypeScript, SQL, PHP, C#, Kotlin, R) for real through the Judge0 CE public API. PowerShell and Julia have no free public runner, so those lessons show the exact local command instead of a fake run.
- **Security Missions and CTF Challenges** — case-file missions with hands-on practicals, and Capture The Flag challenges whose flags are validated server-side
- **Accounts & Progress Sync** — sign up / sign in, PBKDF2-hashed passwords, session tokens, XP, streaks and progress saved per account on any device
- **Password Reset by Email** — 6-digit code flow via the Brevo API (code stored only as a hash, 15-minute expiry, single use)
- **Six Languages** — English, Bangla, Spanish, German, Chinese and Hindi from a single language dropdown.
- **PWA** — installable, standalone, with an offline app shell
- **Polished Experience** — light animations across the app, sound effects (with a Settings toggle), and a Privacy & Policy section

## How it works

1. **Learn** — open a lesson and read it like a textbook chapter, with a live terminal / code playground beside the content.
2. **Practice** — do the lab, mission or terminal exercise for that lesson.
3. **Prove it** — pass the lesson quiz (≥ 70%) and the practical to complete the lesson. Lessons unlock strictly in order — opening or scrolling a lesson gives no completion or XP.
4. **Advance** — a checkpoint follows every 3–4 lessons; each level ends with a Level Final (quiz + practical/mission + short written task). Passing it unlocks the next level.
5. **Exception** — Level 4 Lesson 1 is a second open entry point; its final unlocks Level 5 onward.

---

## Technology Stack

- **TypeScript** — the application source language
- **React** — the frontend UI library
- **Bun** — install, typecheck and bundling toolchain
- **Tailwind CSS** — utility-first styling
- **Cloudflare Workers** — the API backend (`cloudflare/worker.js`)
- **Cloudflare D1** — the SQL database (8 tables, `cloudflare/schema.sql`)
- Frontend: a React single-page application (TypeScript source, bundled with Bun + Tailwind CSS) hosted on Cloudflare Pages
- `vendor/space-sdk` is a minimal local shim of the Muse platform SDK surface the client imports, so this repo builds standalone outside the Muse platform

## Architecture

```
┌────────────────────────────┐      HTTPS       ┌──────────────────────────┐      Binding "DB"      ┌─────────────────────┐
│  Cloudflare Pages          │ ───────────────▶ │  Cloudflare Worker       │ ─────────────────────▶ │  Cloudflare D1      │
│  PWA frontend (this repo's │  /auth/*         │  "cyberlab"              │  prepared statements   │  "cyberlab-db"      │
│  client/, built bundle)    │  /progress       │  cloudflare/worker.js    │                        │  8 tables           │
└────────────────────────────┘                  └──────────────────────────┘                        └─────────────────────┘
                                                           │
                                                           │  BREVO_API_KEY (Worker secret)
                                                           ▼
                                                  Brevo email API
                                                  (password-reset codes)
```

- **Pages frontend** — serves the app shell, lessons and playgrounds. All lesson content is in the bundle; the app also works offline from the PWA cache and keeps local progress in the browser.
- **Worker API** — handles sign up, sign in, sessions, progress load/save and password reset. Passwords are hashed with PBKDF2-HMAC-SHA256 (100,000 iterations, per-user salt); only SHA-256 hashes of session tokens and reset codes are stored. The 100,000-iteration count is a deliberate trade-off: it is chosen to stay inside the Cloudflare Workers free-tier CPU budget for a single request, because higher counts would push sign-ins toward the request timeout. CORS is a strict allowlist of the production Pages domains — never a wildcard.
- **D1 database** — `users`, `sessions`, `login_failures`, `progress_items`, `quiz_attempts`, `research_notes`, `password_resets`, `user_state`. Every query is scoped by the `user_id` taken from the session, never from the request body.
- **Code execution** — JavaScript runs natively in the browser, Python runs via Pyodide, and other languages run through Judge0 CE (ce.judge0.com, no key required). Code run in those languages is sent to Judge0 CE's servers and executed there — it does not stay on your device. No code is ever executed on CyberLab's own server.

## Project Structure

```
cyberlab/
├── README.md               ← this file
├── SETUP.md                ← full setup & deploy guide, step by step
├── .env.example            ← env variable names with empty placeholders
│                             (the real .env is never committed — see SETUP.md)
├── assets/
│   └── banner.gif          ← README hero banner (animated)
├── package.json            ← scripts: typecheck / build / build:pages
├── client/
│   ├── index.html          ← app entry page
│   ├── build.mjs           ← production build (bundle + stamped service worker)
│   ├── public/             ← PWA manifest, icons, service worker source, og-image.png (link preview)
│   └── src/                ← the full application source (lessons, labs,
│                             missions, CTF, terminal, playgrounds, i18n)
├── cloudflare/
│   ├── worker.js           ← the Worker API (auth, progress, password reset)
│   ├── schema.sql          ← D1 schema — all 8 tables
│   ├── wrangler.toml       ← Worker config (name "cyberlab", DB binding)
│   └── _headers            ← Pages security + PWA cache headers
├── server/                 ← reference implementation of the optional
│                             enrichment actions (CISA KEV / EPSS Threat Intel)
├── scripts/
│   └── make-pages.mjs      ← assembles the Pages deploy folder (pages-dist/)
└── vendor/space-sdk/       ← minimal local shim of the Muse platform SDK
                              surface the client imports, so the repo builds
                              standalone (see vendor/space-sdk/README.md)
```

## Getting Started

Full step-by-step instructions are in **[SETUP.md](SETUP.md)**. The short version:

```bash
git clone https://github.com/hossainabirdev/cyberlab.git
cd cyberlab
bun install
bun run typecheck     # TypeScript check — client + server
bun run build:pages   # builds the app and assembles pages-dist/
```

Then deploy in this order (each step is explained in SETUP.md):

1. **D1** — create the database and run `cloudflare/schema.sql`
2. **Worker** — deploy `cloudflare/worker.js`, bind it to D1 as `DB`, and set the `BREVO_API_KEY` secret
3. **Pages** — upload the contents of `pages-dist/`

> **No secrets live in this repository.** The Brevo API key is set only as a Cloudflare Worker secret (`BREVO_API_KEY`); the repo ships `.env.example` with variable names and empty placeholders only — there is no real `.env` file, no user data, and no build output in the repo.

## Development Approach

I build with an **AI-assisted development workflow**: I lead the planning, feature design, implementation, integration, testing and iteration, using AI tools to move faster — and I build by understanding the architecture and the code underneath, not by copying output I cannot explain. CyberLab was developed this way end to end: curriculum design, gating/unlock logic, the Worker API, the D1 schema, the CORS allowlist and the password-reset flow were each designed, tested against the live deployment, and iterated on step by step.

## License

This project is licensed under the MIT License — see the LICENSE file.
