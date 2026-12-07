<div align="center">

# Amir .h Dezyani

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=620&lines=Software+Engineer+%26+Product+Builder;Python+%2F+Django+%2F+FastAPI+%2F+PostgreSQL;Data+Migrations+%26+Financial+Workflows;Building+Reliable+End-to-End+Products" />
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=1000&color=0284C7&center=true&vCenter=true&width=620&lines=Software+Engineer+%26+Product+Builder;Python+%2F+Django+%2F+FastAPI+%2F+PostgreSQL;Data+Migrations+%26+Financial+Workflows;Building+Reliable+End-to-End+Products" />
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=620&lines=Software+Engineer+%26+Product+Builder;Python+%2F+Django+%2F+FastAPI+%2F+PostgreSQL;Data+Migrations+%26+Financial+Workflows;Building+Reliable+End-to-End+Products" alt="Typing SVG" />
</picture>

<br />

<p>
  <a href="mailto:amirhdezyani@gmail.com">
    <img src="https://img.shields.io/badge/Email-amirhdezyani%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Location-Iran-1E293B?style=flat-square" alt="Location: Iran" />
  <img src="https://img.shields.io/badge/Available_for_Hire-Yes-0E7490?style=flat-square" alt="Available for Hire" />
</p>

</div>

---

### Engineering Focus

I work primarily on **Python / Django / FastAPI / PostgreSQL** backends where correctness, data integrity, and maintainability matter — and build complementary **Go**, **TypeScript / React**, and **Flutter** layers when taking products end-to-end.

- **Backend Rewrites & Data Migrations:** Led full backend rewrites from legacy codebases to `Django REST Framework` + `PostgreSQL`, including migrating **~500K users** while preserving chat histories and object-storage media links.
- **Database & Query Engineering:** Tackled N+1 bottlenecks, schema design, indexing, `select_related` / `prefetch_related`, lightweight pagination, `Redis` caching, `Celery` background jobs, and `PgBouncer` connection pooling.
- **External Integrations & Financial Workflows:** Built unified abstraction layers over inconsistent third-party inquiry/payment APIs (error mapping, health checks, timeouts, retries), wallet & refund flows, and append-only double-entry ledgers (`idempotency`, `reversals`, row locking).
- **Multi-Role & Product Systems:** Modeled rule-heavy domains including multi-tenant SaaS isolation, loyalty & referral engines, real-time `WebSocket` + `LiveKit` communication, and offline-first mobile architectures.

---

### Projects

<details>
  <summary><strong>Hamlaneh</strong> · <code>go · react · websockets · livekit · mls e2ee</code></summary>

  Open-source (`AGPL-3.0`), self-hosted team communication platform built for lightweight deployment and full organizational data ownership, supporting channels, DMs, file sharing, `LiveKit` + `TURN` audio/video calls, `MLS` (`OpenMLS`) E2EE, and bilingual EN/FA RTL support *(developed & tested)*.

  **Stack:** Go, React, TypeScript, Tauri v2, PostgreSQL, SQLite, WebSockets, LiveKit, TURN, OpenMLS (WASM)<br />
  **Repo:** [hamlaneh/hamlaneh](https://github.com/hamlaneh/hamlaneh)

</details>

<details>
  <summary><strong>HamBashgah (Private SaaS)</strong> · <code>python · django 5.2 · postgresql · multi-tenant</code></summary>

  Multi-tenant sports club management SaaS (`Owner`, `Manager`, `Member`, `Platform` panels) with strict `Club` tenant isolation, concurrency-safe court scheduling via PostgreSQL row locks & exclusion constraints, an append-only double-entry financial ledger, and 18 ADRs.

  **Stack:** Python 3.13, Django 5.2 LTS, DRF, PostgreSQL 16, Redis, Celery, Docker, OpenAPI<br />
  **Status:** Private SaaS product

</details>

<details>
  <summary><strong>xui-shop</strong> · <code>go · react · sqlite · telegram bot · usdt</code></summary>

  Single-binary `3x-ui` VPN sales automation featuring a Telegram storefront bot, automated on-chain USDT payment verification (`TRC-20` / `BEP-20`), instant link/QR provisioning, and a bilingual RTL/EN operator dashboard.

  **Stack:** Go, React, TypeScript, Vite, SQLite, Docker<br />
  **Repo:** [AmirDezyani/xui-shop](https://github.com/AmirDezyani/xui-shop)

</details>

<details>
  <summary><strong>More Open Source &amp; Personal Builds</strong> · <em>wp-custom-admin · UnicTunnel · Hamyaad · Bots</em></summary>

  - **[wp-custom-admin](https://github.com/AmirDezyani/wp-custom-admin)** — Zero-build white-label WordPress admin & login plugin (`PHP 7.4+`, CSS custom properties, role-based menus, EN/`fa_IR` RTL, `PHPUnit`).
  - **[UnicTunnel](https://github.com/UnicTunnel)** — Lightweight `Go` VPS SSH-tunnel panel (`Unic-Tunnel-Panel`, pure-Go `SQLite`) paired with a `Flutter` desktop client (`Unic-Tunnel-App`, `sing-box` TUN sidecar).
  - **Hamyaad** *(Private EdTech · In Progress)* — Offline-first postgraduate computer engineering exam-prep and adaptive study planning app (`Flutter`, `Dart`, `Riverpod`, `SQLite / Drift`, planned `Go` backend).
  - **Social Bots & Mini Apps** *(Private)* — Containerized geospatial discovery bots, Telegram/Bale Mini Apps & admin dashboards (`FastAPI`, `SQLAlchemy 2.0`, `AsyncPG`, `GeoAlchemy2`, `MinIO`, `aiogram 3`, `grammY`, `Prisma`, `React/TS`).

</details>

---

### Company & Production Projects

<details>
  <summary><strong>Social &amp; Matchmaking Platform Rewrite</strong> · <code>company project · django · postgresql · ~500k users</code></summary>

  Full backend rewrite from legacy JavaScript to Django REST Framework and PostgreSQL for an active platform with ~500K users. Migrated accounts, chat histories, and object-storage media links; eliminated N+1 bottlenecks, built lightweight pagination, and scaled with Redis, Celery, and PgBouncer.

  **Stack:** Python, Django REST Framework, PostgreSQL, Redis, Celery, PgBouncer, Object Storage, Docker

</details>

<details>
  <summary><strong>Vehicle Transactions &amp; Online Contracts</strong> · <code>company project · apis · wallets · integrations</code></summary>

  Main backend and infrastructure ownership for an online vehicle transaction and digital contract platform. Redesigned `v3` APIs, unified 3 external inquiry providers behind an abstraction layer (error mapping, health checks, timeout/retry), built multi-gateway payments, traceable Wallet/Refund flows, Redis OTP, GlitchTip monitoring, and frontend CI/CD.

  **Stack:** Python, Django, DRF, PostgreSQL, Redis, External Inquiry & Payment APIs, GlitchTip, CI/CD

</details>

<details>
  <summary><strong>Mining &amp; Heavy-Freight Logistics Marketplace</strong> · <code>company project · multi-role · loyalty &amp; referrals</code></summary>

  Sole backend implementation from business specifications to server deployment for a multi-role marketplace connecting heavy-truck drivers, fleet owners, mine owners, and brokers—featuring trip/tonnage-based driver loyalty rewards and multi-tier referral logic.

  **Stack:** Relational Data Modeling, Multi-Role Access & Workflow Engine, Loyalty & Referral Systems

</details>

<details>
  <summary><strong>Real-Time Matching &amp; Vertical Platforms</strong> · <code>company project · greenfield · cross-domain</code></summary>

  Built a greenfield backend from scratch for user discovery, matching, and voice/video communication; also contributed backend features to online course e-learning, medical appointment booking, AI chatbot fine-tuning, and lottery/reward platforms.

  **Stack:** Python, Django, REST APIs, Matchmaking & Media Communication Workflows

</details>

---

### Core Stack

| Layer | Technologies |
| :--- | :--- |
| **Primary Backend & Data** | `Python` · `Django` · `Django REST Framework` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Redis` · `Celery` · `REST / OpenAPI` |
| **Systems, Real-Time & Infra** | `Go` · `WebSockets` · `Docker` · `Nginx` · `PgBouncer` · `Linux` · `GitHub Actions` |
| **Product & Client** | `TypeScript` · `React` · `Flutter` · `Dart` · `SQLite` · `PHP` |

<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cdjango%2Cfastapi%2Cpostgres%2Credis%2Cgo%2Cts%2Creact&perline=8&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py%2Cdjango%2Cfastapi%2Cpostgres%2Credis%2Cgo%2Cts%2Creact&perline=8&theme=light" />
    <img src="https://skillicons.dev/icons?i=py,django,fastapi,postgres,redis,go,ts,react&perline=8&theme=dark" alt="Primary Stack Icons" />
  </picture>
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=flutter%2Cdart%2Csqlite%2Cdocker%2Cnginx%2Clinux%2Cgithubactions%2Cgit&perline=8&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=flutter%2Cdart%2Csqlite%2Cdocker%2Cnginx%2Clinux%2Cgithubactions%2Cgit&perline=8&theme=light" />
    <img src="https://skillicons.dev/icons?i=flutter,dart,sqlite,docker,nginx,linux,githubactions,git&perline=8&theme=dark" alt="Client & Infra Stack Icons" />
  </picture>
</div>

---

### Get in Touch

- **Email:** [amirhdezyani@gmail.com](mailto:amirhdezyani@gmail.com)
- **GitHub:** [@AmirDezyani](https://github.com/AmirDezyani)
