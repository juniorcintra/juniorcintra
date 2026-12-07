# Hi, I'm Sergio Cintra 👋
 
**Senior Full Stack Engineer · AI Automation & Agents · Integrations · Data & Dashboards**
 
I build software that takes manual work off people's plates and shows how the business is doing in real time: platform integrations, data pipelines, KPI dashboards and LLM automations running in production.
 
**6+ years** shipping with TypeScript (React/Next.js, Node/NestJS) and Java (Quarkus) · **Fluent in English**, experienced with US-based teams · **Open to remote and international roles**
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sergio-cintra-developer/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:junior.cintra.developer@gmail.com)
[![YouTube](https://img.shields.io/badge/DevFast-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/channel/UCy9DdDXjlk_YLKG_r3ViXOg)
 
---
 
## ⚡ What I'm doing now
 
- 🏦 **Software Engineer at Spassu**: internal systems for **Caixa Econômica Federal** (Java/Quarkus + Next.js/TypeScript)
- 🚗 **Co-founder and technical lead of VT3 Tech**: **VT3 Drive** (SaaS for vehicle dealerships, paying clients in production) and **MeuAgenda** (Acolhe for psychologists, Revisa for auto repair shops, in beta)
- 🤖 **Postgraduate in Applied AI Engineering** (360h): LLMs, RAG, agents and multi-agent systems, evals, AI governance
- 🎥 **DevFast**: content on software engineering, AI and developer productivity
 
---
 
## 🔭 Featured projects
 
### [DR Ops Hub](https://github.com/juniorcintra/dr-ops-hub)
Data and AI layer for a US direct-response (nutra) operation. The SQL computes the numbers and the LLM explains them.
- Checkout webhooks (ClickBank, Digistore24, Stripe) with HMAC verification and idempotency
- Hourly media-spend sync via n8n and a SQL KPI layer: CPA, ROAS, AOV, LTV, chargebacks
- Dashboard plus a daily AI briefing generated from the KPIs
 
`NestJS` `Next.js 16` `Postgres` `n8n` `Metabase` `OpenAI/Anthropic` `Docker`
 
### MeuAgenda: [Acolhe](https://meuacolhe.com.br) and [Revisa](https://revisaoficina.com.br) · VT3 Tech, in production (beta)
Scheduling and management platform for independent professionals and small businesses. Each niche is its own branded product, all running on one codebase, one API and one database.
- **Acolhe**, for psychologists: scheduling, patient records with encrypted clinical notes, public booking page, billing with session packages, Pix and PDF receipts
- **Revisa**, for auto repair shops: scheduling by bay, customers and vehicles by license plate, quotes approved via link, kanban work orders, and service reminders by time or mileage
- **Multi-product core**: brand, vocabulary and modules chosen by domain, with tenant isolation through PostgreSQL Row-Level Security
- **Automation**: Postgres-backed job queue for email and push reminders (LGPD consent), automatic billing when a session is completed, trial and subscription enforcement, and signed, idempotent payment webhooks
- **Subscriptions** live via AbacatePay (card and automatic Pix), in-app Pix generation (Central Bank BR Code standard), spreadsheet import for migrating from other systems, and an installable PWA with push notifications
- **Internal admin platform**: password + 2FA login, audited actions and KPIs across all products, so nobody needs direct database access
- **Engineering**: 155+ end-to-end API tests, Conventional Commits, and CI/CD with semantic-release, migrations on deploy and health checks
 
`Turborepo` `NestJS` `Prisma` `PostgreSQL` `Next.js 16` `React 19` `Tailwind 4` `Zod` `AWS EC2/S3` `Vercel` `GitHub Actions`
 
### VT3 Drive · VT3 Tech, in production
SaaS platform for vehicle dealerships, currently serving **[A2 Automóveis](https://www.a2automoveis.com.br/)** and **Gui Motos**, and built to onboard more dealerships as it grows.
- Public catalog with filters and reservations, plus a customer area
- Admin with KPI dashboard, leads, inventory and photo upload
- Scheduled job that expires reservations automatically
 
`Next.js 16` `NestJS 11` `Prisma` `PostgreSQL` `AWS S3` `Docker`
 
### [AI Review Summary Agent](https://github.com/juniorcintra/modulo-engajamento-sistema-avaliacao-produto)
Product review platform with an LLM agent that summarizes up to 200 reviews.
- Treats comments as data to resist prompt injection
- Caches summaries to keep LLM cost under control
- Built spec-driven, with AI-assisted development
 
`Next.js` `Mastra.ai` `OpenAI` `tRPC` `Zod` `Supabase`
 
---
 
## 📈 Selected results
 
- **+100% in Core Web Vitals** (LCP, CLS, TTI) on the e-commerce platform of Mistral, Brazil's leading wine retailer, as Tech Lead (Next.js 15, React 19)
- **~40% faster scheduling** on a resource-management platform (Carsystem)
- **~30% more efficient internal processes** after modernizing legacy systems at ABDI, the Brazilian Industrial Development Agency
- **Real-time transaction monitoring and fraud alerts** on a high-criticality banking system (FDTE)
 
---
 
## 🛠️ Tech stack
 
| Area | Tools |
| --- | --- |
| **AI & Automation** | OpenAI · Anthropic · Mastra.ai · n8n · Claude Code |
| **Backend** | TypeScript · Node.js · NestJS · Java · Quarkus · Spring Boot · Python · Laravel |
| **Frontend** | React · Next.js · React Native · Tailwind CSS · shadcn/ui · TanStack Query |
| **Data & BI** | PostgreSQL · MySQL · Supabase · Prisma · Apache Spark · Metabase |
| **Cloud & DevOps** | AWS · Docker · GitHub Actions · Nginx · Linux |
 
---
 
## 💼 Experience
 
| Period | Company | Role | Highlights |
| --- | --- | --- | --- |
| 2025 – now | **Spassu** / **Qintess** | Software Engineer | Critical internal systems for Caixa Econômica Federal (Java/Quarkus, Next.js) |
| 2025 | **Webeleven** | Tech Lead | Frontend lead on the Mistral e-commerce: architecture, code reviews, +100% Core Web Vitals |
| 2024 – 2025 | **Engesoftware** | Senior Full Stack Developer | Legacy modernization for ABDI (React, Next.js, Laravel, PostgreSQL) |
| 2024 | **Carsystem** | Senior Frontend Developer | Scheduling platform, ~40% faster scheduling |
| 2023 – 2024 | **Lingo For Me** (USA) | Frontend Developer | Full refactor of the React Native and React apps, shared Redux architecture |
| 2020 – 2024 | **D&D Group · Stoom · KotaKi · FDTE** | Frontend / Full Stack | Decision-support tools, e-commerce, retail apps, banking system with fraud monitoring |
| 2019 – 2020 | **City Connect · Foco · Zemis · Interagir** | Full Stack Developer | Custom web and mobile systems for clients such as Unimed and Procon |
 
Full details on [LinkedIn](https://www.linkedin.com/in/sergio-cintra-developer/).
 
---
 
## 🎓 Education
 
- **Postgraduate in Applied AI Engineering**, Coders University (in progress, expected 2027)
- **MBA in Full Stack Development**, Rocketseat + SIRIUS (2024–2025)
- **B.Sc. in Information Systems**, UGB (2017–2020)
- **IT Technician**, Colégio ICT (2013–2015)
 
---
 
## 📊 GitHub stats
 
![Profile details](./profile-summary-card-output/github_dark/0-profile-details.svg)
 
![Stats](./profile-summary-card-output/github_dark/3-stats.svg)
![Most commit language](./profile-summary-card-output/github_dark/2-most-commit-language.svg)
 
*Technology only creates value when it solves real problems. That's what I build for.*
 
