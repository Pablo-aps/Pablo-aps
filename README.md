<h1 align="center">Pablo</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=21&duration=2800&pause=1000&color=6E7681&center=true&vCenter=true&width=700&lines=Crypto+payments+infrastructure;Custody+%C2%B7+On%2FOff-ramp+%C2%B7+Card+issuing;Licensing%2C+compliance+and+the+rails+underneath;Idempotency%2C+reconciliation%2C+audit+trails" alt="" />
</p>

<p align="center">
  I build payment infrastructure for crypto — and carry the P&amp;L that comes with it.<br>
  Strategy, partnerships and regulatory perimeter on one side of the desk;<br>
  schema, services and deploys on the other.
</p>

<img src="https://raw.githubusercontent.com/mayhemantt/mayhemantt/Update/svg/Bottom_up.svg" width="100%" alt="" />

## Domain

| | |
|---|---|
| **Payments** | On/off-ramp, cross-border settlement, card issuing, BIN sponsorship, payment orchestration |
| **Custody** | Custodial and MPC wallet architecture, key management, treasury and reconciliation |
| **Regulation** | Licensing perimeter, AML/KYC design, sanctions screening, provider due diligence |
| **Markets** | CIS and cross-border corridors, stablecoin settlement, B2B gateway economics |

## How I work

I sit on both sides of the table. On one, I negotiate with providers and banks,
build the commercial model and decide what a given licence does and does not permit.
On the other, I design the schema, review the PRs and carry the pager when it breaks.

That combination is the point: most payment products fail not on code
and not on regulation, but on the gap between the two.

## Selected engineering decisions

- **Around 650 tests, and most of them are integration tests.** Backend suites run against a real database rather than mocks — auth, RBAC, step-up, lock-outs, races on single-use tokens. Unit tests are reserved for pure calculation, where they are actually worth their maintenance cost.
- **Idempotency barriers on every money path.** A stuck purchase is re-granted through the same delivery function the reconciler uses, so manual intervention and automatic recovery can never drift apart.
- **Inbound webhooks are journalled before they are acknowledged.** Events persist as pending before the 200 goes back and are marked done after processing; anything unfinished is replayed on restart. The earlier marker-based design silently lost operator replies when the process died between marker and delivery — that is how this one came to exist.
- **Domain definitions live in one module, never in routes.** Overdue, stalled, qualified are business rules. Copy them into handlers and the dashboard and the bot start reporting different numbers to the same team.
- **Bootstrap secrets are never passed as CLI arguments.** Arguments leak into shell history and into `ps`. They come from the environment or from an interactive hidden prompt.
- **Load tests report two separate capacities.** Intake and downstream delivery saturate at different points; a single number hides which one is the actual ceiling, and buying a bigger machine then fixes nothing.
- **Documented limitations sit in the same README as the features.** A system whose weak points are written down is a system someone can be handed.

<img src="https://raw.githubusercontent.com/mayhemantt/mayhemantt/Update/svg/Bottom_up.svg" width="100%" alt="" />

## Stack

<div align="center">

<sub><b>LANGUAGES &amp; RUNTIME</b></sub><br>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/ESM_Monorepo-1F2937?style=for-the-badge" alt="" />

<sub><b>FRONTEND</b></sub><br>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Tailwind_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/shadcn/ui-09090B?style=for-the-badge&logo=shadcnui&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Radix_UI-161618?style=for-the-badge&logo=radixui&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/i18next-26A69A?style=for-the-badge&logo=i18next&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Canvas_2D_Engine-1F2937?style=for-the-badge" alt="" />

<sub><b>BACKEND &amp; DATA</b></sub><br>
<img src="https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="" />

<sub><b>WEB3</b></sub><br>
<img src="https://img.shields.io/badge/TON-0098EA?style=for-the-badge&logo=ton&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/TON_Connect-0098EA?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/ton__proof_Auth-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Jettons-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/STON.fi_DEX-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/TRON-EF0027?style=for-the-badge&logo=tron&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/BNB_Chain-F0B90B?style=for-the-badge&logo=bnbchain&logoColor=black" alt="" />
<img src="https://img.shields.io/badge/Telegram_Mini_Apps-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="" />

<sub><b>SECURITY</b></sub><br>
<img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/TOTP_2FA-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/AES--256--GCM-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/scrypt-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/HMAC_Webhooks-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/CSP-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Rate_Limiting-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/fail2ban-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/RBAC-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Step--up_Auth-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Append--only_Audit-1F2937?style=for-the-badge" alt="" />

<sub><b>INFRASTRUCTURE</b></sub><br>
<img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/DigitalOcean-0080FF?style=for-the-badge&logo=digitalocean&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/systemd-30D475?style=for-the-badge&logo=systemd&logoColor=black" alt="" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Let's_Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="" />

<sub><b>TESTING &amp; QUALITY</b></sub><br>
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="" />
<img src="https://img.shields.io/badge/Load_Testing-1F2937?style=for-the-badge" alt="" />

<sub><b>PAYMENTS ENGINEERING</b></sub><br>
<img src="https://img.shields.io/badge/Idempotency_Barriers-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Reconciliation-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Durable_Event_Log-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Background_Workers-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/Webhook_Signing-1F2937?style=for-the-badge" alt="" />
<img src="https://img.shields.io/badge/AML_%2F_KYC-1F2937?style=for-the-badge" alt="" />

</div>

<div align="center">

<img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=Pablo-aps&hide_border=true&hide_title=true&bg_color=00000000&color=6E7681&line=0098EA&point=0098EA&area=true&area_color=0098EA" alt="" />

</div>

<img src="https://raw.githubusercontent.com/mayhemantt/mayhemantt/Update/svg/Bottom_up.svg" width="100%" alt="" />

<h3 align="center">Payment rails, licensing perimeter, custody architecture.</h3>
