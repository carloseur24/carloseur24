# Carlos Uzcátegui

Mid-senior software architect and AI agent specialist. I design the systems and the agent workflows that run them: the panel, the API, the bot, the deploy.

Venezuela. Laravel, React, TypeScript, Python.

[![roadmap.sh](https://roadmap.sh/card/wide/6651de42d6b907c7f7ba1bf4?variant=dark&roadmaps=%2Cprompt-engineering%2C68cf5e941a0296edefb25152)](https://roadmap.sh)

---

I started as a junior full-stack in 2023. My first portfolio said "23 months programming" and listed four client projects.

Four years later the list is shorter and the systems are bigger.

Today I architect **SCAEM**, emergency and operations software running in Venezuela, and build **Sonderbox**, the machine that turns ads into closed sales.

---

## Track record

The old portfolio needs no link. It is the backlog.

| Year | Where | What I did |
|---|---|---|
| 2023 | **Merkapp** (Panama) | Shopify + Sanity CMS for a delivery supermarket. Designed and customized the content workflow. |
| 2023 | **Design City** (Panama) | Next.js corporate site: hero, services, company, automated lead email. |
| 2023 | **Fenixsoft** | Astro + TypeScript storefront. Figma to responsive build, SEO included. |
| 2023 | **Invoicefy** | Next.js + NestJS + MongoDB. API, JWT auth, and PDF delivery notes. |
| Now | **SCAEM** | Architecture and delivery across the emergency platform below. |

---

## SCAEM

Emergency response and operations software for real incidents, not demos. One Nx monorepo, many apps, PHP and TypeScript, maintained in production.

| App | What it does |
|---|---|
| **Panic Button** (`bp.scaem.app`) | SOS alerts with real-time response |
| **SAR** (`sar.scaem.app`) | Remote video assistance between medical staff and patients |
| **Nexovial** (`nexovial.net`) | Vial emergency incident and service management |
| **SCAEM** (`scaem.app`) | Road network monitoring and incident reporting |
| **Location** (`location.scaem.app`) | Live Chatwoot location extraction on Google Maps |
| **Dashboard** (`dashboard.scaem.app`) | Admin control plane for the whole system |
| **Cobranza + CobranzaBot** | Collections, plus automated fiscal invoice emission with Playwright |
| **ScrapMap** | Traffic capture and congestion analysis (FastAPI, Playwright, OpenCV) |
| **QRNet / Carnets** | QR credentials, public forms, and dashboards |
| **DE Hub** | Expo app that opens the ecosystem in one place |

The stack is not the point. A panic button that does not work is not a product.

---

## Sonderbox

My side-hustle turned commercial system.

- **Meta Ads architectures** for product sales: IG bot funnels, ads that land on a buy page, and the tracking in between.
- **Appointment-setting bots** so leads get qualified and closed faster.
- **Microservices monorepo** (Nx + pnpm + Laravel): auth, exchange, mail, raffle, websockets.
- **FastCatalog** (`fastcatalog.sonderbox.cloud`): catalog and WhatsApp checkout for Fenixsoft.

I don't sell "growth". I build the machine and watch the numbers.

---

## Side projects

| Project | What it does | Stack |
|---|---|---|
| **[sonder-skills](https://github.com/aliance-team/sonder-skills)** | 80+ machine-parseable skills that make an agent plan, review, and ship without faking green. Markdown only, zero runtime dependencies. | Markdown |
| **[agent-evals](https://github.com/carloseur24/agent-evals)** | Sandboxed, scored regression tests for agents. Scores the trajectory and the artifact, never a single reply. | Node.js |
| **[ai-editing-workflow](https://github.com/carloseur24/ai-editing-workflow)** | Deterministic, agentic video editing and motion design pipeline. | Python, FFmpeg |
| **[invoicefy](https://github.com/carloseur24/invoicefy)** | Invoicing app, second build. The first one taught me what not to do. | Laravel, React |
| **[qrnet.app](https://github.com/carloseur24/qrnet.app)** | QR credentials, public forms, and dashboards. | Laravel, React |
| **[ganaconchacon.com](https://github.com/aliance-team/ganaconchacon.com)** / **[tony-rifas](https://github.com/aliance-team/tony-rifas)** | Raffle sales, payment verification, and ticket operations. | Astro, Supabase |
| **[promptify](https://github.com/carloseur24/promptify)** | Prompt audit tool: finds the weak part of a prompt and proposes the fix. | Python |
| **[whatsapp-microservice](https://github.com/aliance-team/whatsapp-microservice)** | Business-agnostic Laravel microservice boilerplate with OpenAPI validation. | Laravel |

Some are finished. Some are honest experiments. All of them are code I can open and explain.

---

## Stack

- **Backend:** PHP, Laravel, Node.js, NestJS, Python, FastAPI
- **Frontend:** React, Next.js, Inertia, TypeScript, Tailwind
- **Data:** MySQL, PostgreSQL, MongoDB, Redis
- **Infra:** Nx, pnpm, Docker, GitHub Actions, cPanel, Vercel
- **AI tooling:** OpenCode, agents, evals, MCP

---

## Contact

Portfolio: `carlosuzt.me` — new landing in progress. Until then, this README and the repos above are the portfolio.

If you want to build a system instead of a slide, write to me.

📩 carloseur24@gmail.com
