<p align="center">
  <img src="assets/header.svg" width="100%" alt="Kolia Derevianko, backend developer, Go and Node/TypeScript, Burgas, Bulgaria">
</p>

<p align="center">
  <b>Open to part-time work (about 18 hours a week, remote) and small backend tasks.</b>
</p>

<p align="center">
  <a href="mailto:kyderevyanko@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://t.me/kolia_derevianko"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://koliader.github.io/en/"><img src="https://img.shields.io/badge/Portfolio-0B5C74?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
</p>

## Experience

**Full-stack developer · [Abroads](https://abroads.biz/en)** · Jul 2023 – Apr 2025 · paid, remote

- Built the platform as its main backend developer, plus the frontend (NestJS, Next.js, TypeScript).
- Rewrote the backend from NestJS to a Go REST API (Gin, PostgreSQL, sqlc, JWT, Swagger).

**Tech lead, full-stack · [newl](https://newl-security.space)** · Nov – Dec 2026 · team of 5

- Led the team from a hackathon idea (LiberHack 2026) to a live website privacy scanner.
- Merged 114 pull requests in three weeks: most of the Next.js frontend and Go backend, plus request tracing and monitoring.

## Selected work

| Project | What it is |
|---|---|
| [tellmi](https://github.com/koliader/tellmi) | Blogging platform on Go microservices: REST gateway, gRPC, RabbitMQ with an outbox, Redis, OpenTelemetry, Kubernetes manifests, k6 load tests, CI. Next.js client. |
| [booking-api](https://github.com/koliader/booking-api) | Appointment booking REST API in Go. Two clients can't book the same slot, even at the same moment: PostgreSQL rejects the overlap. Tests, CI, OpenAPI. |
| [lead-flow](https://github.com/koliader/lead-flow) | n8n workflow for booking-api: each booking becomes a Google Sheets row and a Telegram message, with an AI draft reply to the client's comment. |
| [salon-demo](https://github.com/koliader/salon-demo) | Landing page with online booking for a fictional salon, built with Astro. [View the site](https://koliader.github.io/salon-demo/). |

How the last three fit together:

```mermaid
flowchart TD
    site["salon-demo<br/>booking form"] --> api["booking-api<br/>Go + PostgreSQL"]
    api -->|signed webhook| flow["lead-flow<br/>n8n"]
    flow --> sheet["Google Sheets"]
    flow --> tg["Telegram"]
```

## Open source

- **[Pull request to StaysUp/agentbus](https://github.com/StaysUp/agentbus/pull/569):** hide Slack app-level tokens in error text.

## Stack

**Languages**<br>
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)

**Backend and frontend**<br>
![Gin](https://img.shields.io/badge/Gin-008ECF?logo=gin&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)

**Data**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

**DevOps and automation**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?logo=opentelemetry&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)

## Work with me

- **Teams and startups:** part-time, about 18 hours a week, remote.
- **Agencies and studios:** backend on a per-task basis: APIs, integrations, bug fixing in Go services.
- **Small businesses:** a website with online booking and notifications ([the offer in Bulgarian](https://koliader.github.io/)).

Email or Telegram, I reply within a day.
