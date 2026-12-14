# Smart Skools (Case Study & Architecture Showcase)

> **Note:** Production source code is hosted in a private repository for a commercial client. This repository documents the system architecture, engineering capabilities, and live dashboard screenshots.

![Smart Skools Super Admin Dashboard](./screenshots/admin-dashboard.png)

## Overview

**Smart Skools** is a multi-tenant operations, fleet telemetry, and live video SaaS platform built for institutions and independent educators. I designed and built the entire backend API, PostgreSQL schema, real-time infrastructure, VPS deployment pipeline, and all 6 web portals (with a collaborative Flutter developer building the mobile app against the OpenAPI spec).

---

## Dashboard Screenshots

### Super Admin Operations Portal
Centralized multi-tenant control panel featuring real-time attention alerts (overdue invoices, unread chats, system notifications), Radar Maps, Billing & Wallets, Content Approvals, Audit Logs, and BullMQ job monitoring.
![Super Admin Dashboard](./screenshots/admin-dashboard.png)

### Hierarchical RBAC & Delegation Matrix
Granular permission delegation across platform, country, and school scopes (contact info blurred for privacy).
![RBAC & Delegations](./screenshots/admin-team.png)

### Multi-Party Billing, Commissions & Wallet Settlements
Configurable platform commission rates (independent instructors vs. school courses), withdrawal thresholds, and manual ledger settlement controls.
![Payments & Wallets](./screenshots/admin-payments.png)

### Audit Log Retention & Security Maintenance
Automated BullMQ retention scheduling (business, security, and telemetry tiers) with explicit confirmation-phrase safeguards.
![Audit Maintenance](./screenshots/admin-audit.png)

### School Manager Portal & Modular Service Gating
Dedicated per-school dashboard managing students, teachers, buses, live tracking, academic levels, content approvals, competitions, and dynamic per-student subscription add-ons.
![School Manager Dashboard](./screenshots/school-dashboard.png)
![Modular Bus Tracking Subscription](./screenshots/school-trips.png)

### Real-Time GPS Fleet Tracking & Trip Replay
WebSocket GPS tracking on Google Maps with geo-fenced school radars, student pickup event timelines, automated Firebase FCM parent alerts, and 1x/2x/4x/8x historical trip replay.
![GPS Trip Replay](./screenshots/gps-trip-replay.png)

### Gamified Mental Math Engine (Student Portal)
Procedural multi-mode training and inter-school competition engine using a deterministic PRNG (Mulberry32) so shared seeds generate identical questions on client and server for cheat-proof grading.
![Mental Math Engine](./screenshots/student-mental-math.png)

### Multi-Country SaaS Pricing Estimator
Interactive subscription calculator supporting regional currencies and modular per-service pricing.
![Pricing Estimator](./screenshots/pricing.png)

---

## System Architecture

```mermaid
flowchart LR
    Web["TanStack Start Web App<br/>(6 Role Portals)"] -->|REST + OpenAPI / WebSockets| API["Hono.js API Server<br/>(Bun + TypeScript)"]
    Mobile["Flutter Mobile App<br/>(Student & Driver)"] -->|REST + OpenAPI / WebSockets| API
    API --> PG["PostgreSQL + Prisma<br/>(Multi-Tenant Schema & Audit Logs)"]
    API --> Redis["Redis<br/>(Caching & Rate Limiting)"]
    API --> BullMQ["BullMQ Workers<br/>(Notifications, Billing Crons, Archiving)"]
    API --> LiveKit["LiveKit WebRTC<br/>(Live Video Rooms + Excalidraw)"]
    API --> Maps["Google Maps + FCM<br/>(GPS Tracking & Push Alerts)"]
    API --> Pay["MepsPay + Internal Wallets<br/>(Subscriptions & Revenue Splitting)"]
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend (6 Portals)** | TypeScript, React 19, TanStack Start, TanStack Query, Tailwind CSS, Google Maps API, LiveKit Components, Excalidraw, Recharts, Framer Motion |
| **Backend & Real-Time** | Bun, Hono.js, Prisma, PostgreSQL, Redis, BullMQ, WebSockets, LiveKit Server SDK, OpenAPI, Zod, Better Auth, PDF-lib |
| **Integrations & Infra** | MepsPay, Firebase FCM, AWS S3, Resend, Docker, Coolify (VPS), Bun Test, Vitest |

---

## Author

**Ahmed Hamada** | Full-Stack Software Engineer
- Portfolio: [ahmed-hamada.dev](https://ahmed-hamada.dev)
- GitHub: [github.com/ahmed-hamada-dev](https://github.com/ahmed-hamada-dev)
- LinkedIn: [linkedin.com/in/ahmed-hamada-dev](https://linkedin.com/in/ahmed-hamada-dev)
