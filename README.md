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

### Career & Engineering Map

<p align="center">
  <img src="./assets/transit-map.svg" alt="Amir .h Dezyani — career network map" width="100%" />
</p>

---

### Engineering Focus

I work primarily on **Python / Django / FastAPI / PostgreSQL** backends where correctness, data integrity, and maintainability matter — and build complementary **Go**, **TypeScript / React**, and **Flutter** layers when taking products end-to-end.

- **Backend Rewrites & Data Migrations:** Led full backend rewrites from legacy codebases to `Django REST Framework` + `PostgreSQL`, including migrating **~500K users** while preserving chat histories and object-storage media links.
- **Database & Query Engineering:** Tackled N+1 bottlenecks, schema design, indexing, `select_related` / `prefetch_related`, lightweight pagination, `Redis` caching, `Celery` background jobs, and `PgBouncer` connection pooling.
- **External Integrations & Financial Workflows:** Built unified abstraction layers over inconsistent third-party inquiry/payment APIs (error mapping, health checks, timeouts, retries), wallet & refund flows, and append-only double-entry ledgers (`idempotency`, `reversals`, row locking).
- **Multi-Role & Product Systems:** Modeled rule-heavy domains including multi-tenant SaaS isolation, loyalty & referral engines, real-time `WebSocket` + `LiveKit` communication, and offline-first mobile architectures.

---

### Projects

<details open>
  <summary>
    <strong>hamlaneh · self-hosted team communication</strong> &nbsp;
    <img src="https://img.shields.io/badge/GO-00ADD8?style=flat-square" alt="Go" />
    <img src="https://img.shields.io/badge/REACT-0E7490?style=flat-square" alt="React" />
    <img src="https://img.shields.io/badge/LIVEKIT-6D28D9?style=flat-square" alt="LiveKit" />
    <img src="https://img.shields.io/badge/MLS_E2EE-B45309?style=flat-square" alt="MLS E2EE" />
    <img src="https://img.shields.io/badge/OPEN_SOURCE-059669?style=flat-square" alt="Open Source" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Open-source team communication platform built for full organizational data ownership and simple self-hosting.</strong></p>
        <p><code>WebSockets (Resync)</code> · <code>LiveKit + TURN</code> · <code>OpenMLS (WASM)</code> · <code>Tauri v2</code></p>
        <p>Channels, DMs, file sharing, audio/video conferencing, bilingual EN/FA RTL UI, Docker Compose &amp; SQLite home mode.</p>
        <p><strong>Repo:</strong> <a href="https://github.com/hamlaneh/hamlaneh">hamlaneh/hamlaneh</a></p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>ROLE</code></td><td><strong>Founder &amp; Solo Builder</strong></td></tr>
          <tr><td><code>STATUS</code></td><td>Developed &amp; Tested</td></tr>
          <tr><td><code>LICENSE</code></td><td>AGPL-3.0</td></tr>
          <tr><td><code>CORE</code></td><td>Go · React · PostgreSQL</td></tr>
        </table>
      </td>
    </tr>
  </table>

</details>

<details>
  <summary>
    <strong>HamBashgah · multi-tenant club SaaS</strong> &nbsp;
    <img src="https://img.shields.io/badge/PYTHON-1D4ED8?style=flat-square" alt="Python" />
    <img src="https://img.shields.io/badge/DJANGO_5.2-065F46?style=flat-square" alt="Django 5.2" />
    <img src="https://img.shields.io/badge/POSTGRESQL-334155?style=flat-square" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/PRIVATE_SAAS-7C3AED?style=flat-square" alt="Private SaaS" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Multi-tenant sports club management SaaS with Owner, Manager, Member, and Platform panels.</strong></p>
        <p><code>Club Tenant Isolation</code> · <code>Exclusion Constraints</code> · <code>Append-Only Ledger</code></p>
        <p>Concurrency-safe court scheduling via PostgreSQL row locks, capability-based RBAC, double-entry accounting, and Jalali calendar rules.</p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>ROLE</code></td><td><strong>Product Owner &amp; Builder</strong></td></tr>
          <tr><td><code>DOCS</code></td><td>18 Architecture ADRs</td></tr>
          <tr><td><code>STATUS</code></td><td>Private SaaS</td></tr>
          <tr><td><code>STACK</code></td><td>DRF · Redis · Celery</td></tr>
        </table>
      </td>
    </tr>
  </table>

</details>

<details>
  <summary>
    <strong>xui-shop · 3x-ui sales automation</strong> &nbsp;
    <img src="https://img.shields.io/badge/GO-00ADD8?style=flat-square" alt="Go" />
    <img src="https://img.shields.io/badge/REACT-0E7490?style=flat-square" alt="React" />
    <img src="https://img.shields.io/badge/SQLITE-334155?style=flat-square" alt="SQLite" />
    <img src="https://img.shields.io/badge/USDT_PAY-B45309?style=flat-square" alt="USDT" />
    <img src="https://img.shields.io/badge/PINNED-059669?style=flat-square" alt="Pinned" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Single-binary 3x-ui automation combining a Telegram storefront bot with a bilingual operator dashboard.</strong></p>
        <p><code>On-Chain USDT (TRC-20 / BEP-20)</code> · <code>Auto Provisioning</code> · <code>Docker</code></p>
        <p><strong>Repo:</strong> <a href="https://github.com/AmirDezyani/xui-shop">AmirDezyani/xui-shop</a></p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>ROLE</code></td><td><strong>Creator</strong></td></tr>
          <tr><td><code>DEPLOY</code></td><td>Single Binary / Docker</td></tr>
          <tr><td><code>UI</code></td><td>EN &amp; Persian RTL</td></tr>
          <tr><td><code>STACK</code></td><td>Go · React · TS · SQLite</td></tr>
        </table>
      </td>
    </tr>
  </table>

</details>

<details>
  <summary>
    <strong>more builds · wp-custom-admin · UnicTunnel · Hamyaad · bots</strong> &nbsp;
    <img src="https://img.shields.io/badge/ARCHIVE_%26_MORE-475569?style=flat-square" alt="More Builds" />
  </summary>

  - **[wp-custom-admin](https://github.com/AmirDezyani/wp-custom-admin)** *(Open Source · PHP)* — Zero-build white-label WordPress admin &amp; login plugin with CSS variables, role-based menus, EN/`fa_IR` RTL, and `PHPUnit` tests.
  - **[UnicTunnel](https://github.com/UnicTunnel)** *(Open Source · Go &amp; Flutter)* — Lightweight `Go` VPS SSH-tunnel panel (`Unic-Tunnel-Panel`) paired with a `Flutter` desktop client (`Unic-Tunnel-App`, `sing-box` TUN sidecar).
  - **Hamyaad** *(Private EdTech · In Progress)* — Offline-first postgraduate computer engineering exam-prep &amp; adaptive study planner (`Flutter`, `Dart`, `Riverpod`, `SQLite / Drift`, planned `Go` backend).
  - **Social Bots &amp; Mini Apps** *(Private)* — Geospatial discovery bots, Telegram/Bale Mini Apps &amp; admin panels (`FastAPI`, `SQLAlchemy 2.0`, `AsyncPG`, `GeoAlchemy2`, `MinIO`, `aiogram 3`, `grammY`, `Prisma`, `React/TS`).

</details>

---

### Company & Production Projects

<details open>
  <summary>
    <strong>Social &amp; Matchmaking Platform Rewrite</strong> &nbsp;
    <img src="https://img.shields.io/badge/DJANGO_DRF-065F46?style=flat-square" alt="Django DRF" />
    <img src="https://img.shields.io/badge/POSTGRESQL-334155?style=flat-square" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/REDIS_%2B_CELERY-991B1B?style=flat-square" alt="Redis and Celery" />
    <img src="https://img.shields.io/badge/COMPANY_PROJECT-0E7490?style=flat-square" alt="Company Project" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Full backend rewrite from legacy JavaScript to Django REST Framework &amp; PostgreSQL for an active platform.</strong></p>
        <p><code>~500K Users Migrated</code> · <code>N+1 Elimination</code> · <code>Object Storage</code> · <code>PgBouncer</code></p>
        <p>Migrated user accounts, chat history, and media links without data loss; optimized heavy feeds with indexing, <code>select_related</code> / <code>prefetch_related</code>, and lightweight pagination.</p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>TYPE</code></td><td><strong>Company Project · Prod</strong></td></tr>
          <tr><td><code>OWNERSHIP</code></td><td>Full Backend</td></tr>
          <tr><td><code>MIGRATION</code></td><td>~500K Users + Media</td></tr>
          <tr><td><code>STACK</code></td><td>DRF · Postgres · Redis</td></tr>
        </table>
      </td>
    </tr>
  </table>

</details>

<details>
  <summary>
    <strong>Vehicle Transactions &amp; Online Contracts</strong> &nbsp;
    <img src="https://img.shields.io/badge/API_V3-1D4ED8?style=flat-square" alt="API v3" />
    <img src="https://img.shields.io/badge/3_PROVIDERS-6D28D9?style=flat-square" alt="3 Providers" />
    <img src="https://img.shields.io/badge/WALLET_%26_REFUND-B45309?style=flat-square" alt="Wallet and Refund" />
    <img src="https://img.shields.io/badge/COMPANY_PROJECT-0E7490?style=flat-square" alt="Company Project" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Main backend &amp; core infrastructure ownership for an online vehicle transaction and contract platform.</strong></p>
        <p><code>Provider Abstraction</code> · <code>Health Monitoring</code> · <code>Redis OTP</code> · <code>GlitchTip &amp; CI/CD</code></p>
        <p>Unified 3 external inquiry providers (error mapping, timeouts, retries), built multi-gateway payments and traceable Wallet/Refund workflows.</p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>TYPE</code></td><td><strong>Company Project · Prod</strong></td></tr>
          <tr><td><code>OWNERSHIP</code></td><td>Main Backend &amp; Infra</td></tr>
          <tr><td><code>INTEGRATIONS</code></td><td>3 Providers + Gateways</td></tr>
          <tr><td><code>STACK</code></td><td>Django · DRF · Redis</td></tr>
        </table>
      </td>
    </tr>
  </table>

</details>

<details>
  <summary>
    <strong>Mining &amp; Heavy-Freight Logistics Marketplace</strong> &nbsp;
    <img src="https://img.shields.io/badge/MULTI--ROLE-1D4ED8?style=flat-square" alt="Multi-Role" />
    <img src="https://img.shields.io/badge/LOYALTY_%26_REFERRAL-B45309?style=flat-square" alt="Loyalty and Referral" />
    <img src="https://img.shields.io/badge/COMPANY_PROJECT-0E7490?style=flat-square" alt="Company Project" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Sole backend implementation connecting heavy-truck drivers, fleet owners, mines, and brokers.</strong></p>
        <p><code>Trip &amp; Tonnage Rules</code> · <code>Multi-Tier Referrals</code> · <code>Role Permissions</code></p>
        <p>Translated domain specifications into relational models, workflow state transitions, and rule-based driver reward calculations.</p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>TYPE</code></td><td><strong>Company Project</strong></td></tr>
          <tr><td><code>OWNERSHIP</code></td><td>Solo Backend</td></tr>
          <tr><td><code>DOMAIN</code></td><td>Logistics &amp; Mining</td></tr>
          <tr><td><code>FEATURES</code></td><td>Loyalty + Referral Engine</td></tr>
        </table>
      </td>
    </tr>
  </table>

</details>

<details>
  <summary>
    <strong>Real-Time Matching &amp; Vertical Platforms</strong> &nbsp;
    <img src="https://img.shields.io/badge/GREENFIELD-059669?style=flat-square" alt="Greenfield" />
    <img src="https://img.shields.io/badge/CROSS--DOMAIN-475569?style=flat-square" alt="Cross-Domain" />
    <img src="https://img.shields.io/badge/COMPANY_PROJECT-0E7490?style=flat-square" alt="Company Project" />
  </summary>

  <table>
    <tr>
      <td width="60%" valign="top">
        <p><strong>Greenfield backend for discovery, matching, and voice/video calling, plus cross-product contributions.</strong></p>
        <p><code>E-Learning Courses</code> · <code>Medical Booking</code> · <code>AI Chatbot</code> · <code>Lottery &amp; Rewards</code></p>
      </td>
      <td width="40%" valign="top">
        <table>
          <tr><td><code>TYPE</code></td><td><strong>Company Project</strong></td></tr>
          <tr><td><code>OWNERSHIP</code></td><td>Full Backend (Match App)</td></tr>
          <tr><td><code>SCOPE</code></td><td>Greenfield + Feature Work</td></tr>
        </table>
      </td>
    </tr>
  </table>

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
