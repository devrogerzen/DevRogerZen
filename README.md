<h1 align="center">Roger Jiménez</h1>
<h3 align="center">Senior Full Stack Developer · Generative AI, Integrations & Process Automation</h3>

<p align="center">
  <a href="https://www.devrogerzen.com"><img src="https://img.shields.io/badge/Portfolio-devrogerzen.com-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/devrogerzen/"><img src="https://img.shields.io/badge/LinkedIn-devrogerzen-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:devrogerzen@hotmail.com"><img src="https://img.shields.io/badge/Email-devrogerzen%40hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
</p>

20+ years in IT, from infrastructure and networking to full-stack development. I build production software that connects business systems: accounting and ERP integrations, e-commerce platforms, process automation and applied generative AI. Based in Buenos Aires, working remotely with teams in the US and Europe.

---

## What I build

- **Integrations and data pipelines:** ERP and accounting sync (Odoo), REST APIs, webhooks, queues and idempotent loads on serverless Azure.
- **Full-stack products:** Next.js and React on top of Node.js and TypeScript services, with PostgreSQL / Supabase.
- **Applied generative AI:** RAG, multi-agent systems with LangGraph, FastAPI services with observability, and Microsoft Copilot agents for business teams.
- **Process automation:** RPA with Power Automate Desktop, Power Query, VBA and n8n.

---

## Featured work

### Accounting sync · Propertyware → Odoo 19
*Real estate investment group (US and Europe) · in production · private code*

Daily sync that keeps Odoo as a complete, up-to-date mirror of the books of 120+ portfolios, from historical balances to today. It replaced manual data entry and enables role-based reporting for management and investors.

- Serverless architecture on **Azure Functions (TypeScript)**: timer trigger, Storage Queue worker and a distributed lock based on Blob Storage leases.
- **Idempotent** journal entries through the **Odoo JSON-2 API** with external IDs, field-by-field diffing and **all-or-nothing** loads per portfolio with rollback.
- Audit-safe by design: cancels instead of deleting, respects accounting lock dates, dry run by default and HTML run reports by email (Azure Communication Services).

`TypeScript` `Azure Functions` `Blob Storage` `Odoo` `REST APIs`

### Spanish cadastre bulk lookup
*Real estate investment group · in use · private code*

Tool that gets the official data of thousands of properties in Spain in a single run.

- Parses the official bulk XML and maps parent references, child references and construction units.
- Throttled crawler, calibrated by testing, that works within the limits of the public Catastro web services.
- Results in **Azure Cosmos DB** with stored procedures, an **Express** API and a **React + TanStack Table** front end with filters, Excel export and live progress through Server-Sent Events. Deployed on Azure App Service and Static Web Apps with GitHub Actions.

`React` `Node.js` `Express` `Azure Cosmos DB` `Azure`

### RogZen · multichannel management panel
*Management panel and headless store · private code*

A panel I designed and built that brings Mercado Libre, Mercado Pago, Tiendanube and Meta into one place:

- **Real profit:** every sale reconciled against Mercado Pago payouts (fees, shipping, installments and gross income tax), with margin by product and channel, cash flow and expenses.
- **Central stock:** one stock per SKU kept in sync between Tiendanube and Mercado Libre, with supplier purchases and product costs.
- **Sales and pricing:** Mercado Libre listings and promotions through the API, and a price simulator with the real fees.
- **Customers and marketing:** buyer questions and claims answered from the panel, Meta and store metrics, and an opportunity finder that tracks competitors on Mercado Libre.
- **Under the hood:** PostgreSQL on Supabase with an append-only raw layer, NUMERIC amounts and row-level security; OAuth 2.0 with single-use refresh tokens; HMAC-signed webhooks with a queue; pg_cron and GitHub Actions jobs with Telegram alerts.
- **Headless store** on the Tiendanube API, with draft-order checkout, server-side Meta Conversions API and structured data for search engines.

`Next.js` `TypeScript` `PostgreSQL` `Supabase` `Tailwind CSS` `Vercel`

### [Colibrí Intelligence](https://github.com/DevRogerZen/codetest-AI-final) · multi-agent AI system
*Final project of AI Engineering (Coderhouse) · public repo*

- **LangGraph** supervisor with specialist agents and a deterministic validator.
- **Hybrid RAG** (BM25 + vector search fused with RRF) over ChromaDB, with source verification and "I don't know" when the knowledge base is not enough.
- **FastAPI** with Pydantic contracts, SSE streaming, a Redis queue with workers, **human-in-the-loop** approval for costly actions and conversation memory that survives restarts.
- Observability with **Arize Phoenix / OpenTelemetry** (latency, tokens and cost per answer), six services in Docker Compose and an automated test suite with pytest.

`Python` `LangGraph` `LangChain` `FastAPI` `Redis` `ChromaDB` `Docker`

### [Banking microservices ecosystem](https://github.com/DevRogerZen/Bank-MicroserviciosApi)
*Final activity of the FinTech diploma, UTN-BA · public repo*

Spring Boot microservices with **Eureka** service discovery, a Git-backed **Config Server** and **OpenFeign** clients; JPA with MySQL, OpenAPI documentation and CI with GitHub Actions.

`Java` `Spring Boot` `Spring Cloud` `MySQL` `GitHub Actions`

### Real estate automation bots · RPA
*Real estate investment group (US and Spain) · in production since 2024 · private code*

Power Automate Desktop bots that keep track of 1,000+ properties without manual checks.

- **Tax status, Wayne County (Michigan):** address search on the county portal, tax data by fiscal year, special statuses (foreclosed, delinquent, paid) and the taxpayer or LLC behind each property, written straight to Excel.
- **Market tracking, Zillow (Detroit):** reads the listing links from an Excel workbook on SharePoint, opens each one in Edge and records price, status, price cuts, days on Zillow, views and saves, time-stamped. Zillow's CSS class names are auto-generated and change, so every field is anchored on stable `data-testid` attributes instead of the recorder's text-bound selectors. Optional fields such as price cuts fall back to empty instead of failing the batch.
- **Electricity contracts (Spain):** walks every contract and its invoice tables on the energy provider's customer portal and consolidates everything in one Excel workbook.
- **Resilient runs:** configurable timeouts with browser re-attach, regex normalization of portal data and error blocks that skip a missing record instead of stopping the batch.

`Power Automate Desktop` `RPA` `Web scraping` `Excel` `SharePoint` `Regex`

---

## Tech stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Frontend and mobile**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Styled Components](https://img.shields.io/badge/Styled_Components-DB7093?style=for-the-badge&logo=styledcomponents&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)

**Backend and APIs**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase&logoColor=white)
![Azure Cosmos DB](https://img.shields.io/badge/Azure_Cosmos_DB-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

**Cloud and DevOps**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD?style=for-the-badge&logo=azurefunctions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Testing and tools**

![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

**AI**

![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic Claude](https://img.shields.io/badge/Anthropic_Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-555555?style=for-the-badge&logoColor=white)
![Microsoft Copilot](https://img.shields.io/badge/Microsoft_Copilot-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

**Automation and business systems**

![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logo=zapier&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo-714B67?style=for-the-badge&logo=odoo&logoColor=white)
![Excel / VBA](https://img.shields.io/badge/Excel_/_VBA-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![WooCommerce](https://img.shields.io/badge/WooCommerce-96588A?style=for-the-badge&logo=woocommerce&logoColor=white)

---

I also write about front-end architecture on my [blog](https://www.devrogerzen.com/blog): Atomic Design in React, Storybook, testing with Vitest and React Testing Library, and PWAs (in Spanish).

## Open to opportunities

Full-time roles or long-term contracts, remote, with teams building serious software in fintech, real estate tech, e-commerce or applied AI.
