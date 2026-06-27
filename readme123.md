# PixellyFan 🏟️

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.1.0-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TypeScript-5.0+-blue?style=for-the-badge&logo=typescript" />
  <img src="https://img.shields.io/badge/NestJS-10.0-red?style=for-the-badge&logo=nestjs" />
  <img src="https://img.shields.io/badge/PostgreSQL-15+-blue?style=for-the-badge&logo=postgresql" />
  <img src="https://img.shields.io/badge/Redis-7.0-orange?style=for-the-badge&logo=redis" />
  <img src="https://img.shields.io/badge/Socket.IO-4.7-010101?style=for-the-badge&logo=socket.io" />
  <img src="https://img.shields.io/badge/BullMQ-4.0-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Next.js-15.0-black?style=for-the-badge&logo=next.js" />
  <img src="https://img.shields.io/badge/Prisma-5.0-%232D3748?style=for-the-badge&logo=prisma" />
  <img src="https://img.shields.io/badge/Docker-24.0-blue?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge" />
</p>

<p align="center">
  <i>High-Concurrency Real-Time Fan Engagement Platform</i><br/>
  <b>Live Tug-of-War Engine • Event-Driven Architecture • Pixel Economy</b>
</p>

---

## 🚀 Introduction

**PixellyFan** is a next-generation sports-tech platform designed to transform passive football watching into active, real-time fan engagement. The core MVP features a **Live Tug-of-War** where fans "pull" a virtual rope for their favorite team during real matches (e.g., El Clásico, Derby).

Built for **extreme concurrency**, it uses an **Event-Driven Architecture** with NestJS, Redis (BullMQ), and WebSockets to handle "stadium-level" traffic spikes without lag.

### 🎯 Why PixellyFan?
- **Problem:** Sports apps are passive; fans just watch scores.
- **Solution:** A "Live Tug-of-War" synchronized with real match events.
- **Vision:** The "Duolingo for Sports Fans" — gamified, competitive, and social.

---

## ✨ Feature Highlights

| Feature | Description | Status |
| :--- | :--- | :--- |
| **Live Tug Engine** | 2-second BullMQ tick updating percentages with decay + noise. | ✅ Done |
| **WebSocket Real-time** | Socket.IO Gateway (`/tug`) with Auth, auto-reconnect, and room-based broadcast. | ✅ Done |
| **Pixel Wallet** | Append-only ledger (`PixelTransaction`) with idempotency keys. | ✅ Done |
| **Match System** | Admin CRUD, `OPEN -> LIVE -> FINISHED` state machine. | ✅ Done |
| **Leaderboards** | Per-match and global contributor rankings. | ✅ Done |
| **Admin Dashboard** | Force-close, reset percentages, manage users. | ✅ Done |
| **Referral System** | Viral growth via referral codes (+100 Pixels). | ✅ Done |
| **Tournament Engine** | Multi-match brackets. | 🚧 Planned |
| **Missions** | Daily challenges for XP. | 🚧 Planned |

---

## 🏗️ System Architecture

### C4 Context Diagram
```mermaid
C4Context
  title System Context Diagram for PixellyFan

  Person(fan, "Fan", "Uses the app to engage with live matches.")
  Person(admin, "Admin", "Manages matches and monitors engine.")
  
  System(pixellyfan, "PixellyFan Platform", "Real-time fan engagement system.")
  
  System_Ext(footballApi, "Football Data API", "Provides real match timelines.")
  System_Ext(cloudflare, "Cloudflare", "CDN, DDoS protection, WebSocket optimization.")

  Rel(fan, cloudflare, "HTTPS / WSS")
  Rel(cloudflare, pixellyfan, "Proxy to Backend")
  Rel(admin, pixellyfan, "Admin Panel Access")
  Rel(pixellyfan, footballApi, "Fetches match events (Optional)")
```

### C4 Container Diagram
```mermaid
C4Container
  title Container Diagram for PixellyFan

  Person(fan, "Fan")
  
  System_Boundary(pixellyfan, "PixellyFan System") {
    Container(web_app, "Web Application", "Next.js 15", "Provides the UI for fans and admins.")
    Container(api, "API Application", "NestJS", "Handles REST API, Auth, and Orchestration.")
    Container(ws_gateway, "WebSocket Gateway", "Socket.IO", "Manages real-time bidirectional communication.")
    Container(engine_worker, "Engine Worker", "BullMQ / Redis", "Processes Tug-of-War 'Drift' every 2s.")
    ContainerDb(db, "Database", "PostgreSQL", "Stores users, matches, and transactions.")
    Container(queue, "Message Queue", "Redis / BullMQ", "Decouples event processing.")
  }

  Rel(fan, web_app, "HTTPS")
  Rel(web_app, api, "REST / WS")
  Rel(fan, ws_gateway, "WSS (Socket.IO)")
  Rel(ws_gateway, api, "Internal Events")
  Rel(api, db, "Prisma ORM")
  Rel(api, queue, "Emit Jobs")
  Rel(queue, engine_worker, "Consumes Jobs")
```

### Event Flow (Click to Broadcast)
```mermaid
sequenceDiagram
    participant User
    participant Frontend as Next.js Client
    participant WS as Socket.IO Gateway
    participant Service as TugService
    participant Worker as EngineWorker (BullMQ)
    participant Redis as Redis State
    participant AllClients as All Connected Fans

    User->>Frontend: Clicks "Team A"
    Frontend->>WS: emit('tug:contribute', {tugId, side, units})
    WS->>Service: onContribute()
    Service->>Redis: Update homeScore / awayScore
    Service->>AllClients: emit('tug:update', {homePercent, awayPercent})
    
    Note over Worker: Every 2 seconds
    Worker->>Redis: Read current scores
    Worker->>Worker: Apply Drift (Noise + Decay)
    Worker->>Redis: Update display state
    Worker->>AllClients: emit('tug:engine_tick', {displayHome, displayAway})
```

---

## 🛠️ Tech Stack & "Why"

| Technology | Why? |
| :--- | :--- |
| **NestJS** | Enterprise-grade structure (DDD), Dependency Injection, perfect for WebSockets. |
| **PostgreSQL** | ACID compliance for financial transactions (Pixels). |
| **Redis + BullMQ** | Offloading the "Engine" to a worker prevents the API from blocking during traffic spikes. |
| **Socket.IO** | Fallbacks for poor networks; rooms for efficient broadcasting. |
| **Prisma** | Type-safe database access, easy schema migrations. |
| **Next.js 15** | Server Components for SEO, App Router for modern UX. |
| **TailwindCSS** | Rapid UI development. |
| **Zustand** | Lightweight state management for WebSocket events. |

---

## 📂 Folder Structure (Backend - DDD)

```text
src/
├── modules/
│   ├── auth/          # JWT, Refresh Tokens, Guards
│   ├── users/         # Profiles, Referrals
│   ├── matches/       # Match CRUD, Admin management
│   ├── tug-of-war/    # THE CORE: Entity, Service, Engine Worker
│   ├── pixels/        # Wallet, Ledger, Idempotency
│   ├── leaderboards/  # Rankings, Sync Workers
│   ├── websockets/    # Gateways (tug.gateway.ts), Adapters
│   ├── xp/            # Leveling system, XP Ledger
│   └── ...
├── shared/
│   ├── infrastructure/ # PrismaService, RedisService, BullMQService
│   └── domain/        # Base entities, Value Objects
└── main.ts
```

---

## 🚀 Performance Benchmarks (Target)

| Metric | Target | Notes |
| :--- | :--- | :--- |
| **Concurrent Users** | 5,000+ | Optimized via Redis + Worker. |
| **WS Latency** | < 80ms | Client to Server to Broadcast. |
| **API Response** | < 120ms | P95 under load. |
| **Broadcast Tick** | < 2s | Engine tick every 2s. |
| **Redis Memory** | ~50MB | For 5k active connections. |

---

## 🔒 Security Architecture

- **JWT (RS256):** Asymmetric keys for stateless auth.
- **Refresh Token Rotation:** Mitigates token theft.
- **Rate Limiting (ThrottlerGuard):** Protects against DDoS and brute-force.
- **Helmet.js:** Sets secure HTTP headers.
- **CORS:** Strict origin whitelisting.
- **Prisma:** Parameterized queries prevent SQL Injection.
- **XSS Protection:** Strict Content-Security-Policy.
- **RBAC:** Role-Based Access Control for Admin endpoints.

---

## 🐳 Infrastructure & Deployment

### Docker Architecture
```mermaid
graph TD
    A[Cloudflare] --> B[Nginx Reverse Proxy]
    B --> C[Next.js (Frontend)]
    B --> D[NestJS (Backend)]
    D --> E[(PostgreSQL)]
    D --> F[(Redis)]
    F --> G[BullMQ Workers]
```

### CI/CD Pipeline
```mermaid
graph LR
    A[Push to Main] --> B[GitHub Actions]
    B --> C[Backend Lint & Build]
    B --> D[Frontend Lint, Type-check & Build]
    B --> E[E2E Tests - Real Postgres/Redis]
    C --> F[Deploy to Staging]
    F --> G[Deploy to Production]
```

---

## 📊 Development Status

- [x] Authentication (JWT, Refresh)
- [x] Match System (CRUD)
- [x] Tug-of-War Engine (Drift + Noise)
- [x] Admin Panel (MVP)
- [x] Wallet (Pixel Ledger)
- [x] WebSocket Infrastructure
- [ ] Tournament Engine
- [ ] Missions System
- [ ] Boost/Cosmetics Store
- [ ] AI-Powered Match Recommendations

---

## 🛣️ Roadmap

- **Phase 1 (Current):** Mini MVP Launch (Tug-of-War, Wallet, Leaderboards).
- **Phase 2:** Tournament Mode, Seasons, Country Rankings.
- **Phase 3:** Prediction Markets, Treasury, Donations.
- **Phase 4:** Global Launch, Mobile App (React Native).

---

## 🤔 FAQ

**Q: Is the source code open source?**  
A: No. This repository serves as a **public architectural showcase** for the PixellyFan platform. To protect our competitive advantage and intellectual property during the critical pre-launch phase, the proprietary source code for the **Real-Time Engine**, **Orchestration Layer**, **Scalability Optimizations**, and **Core Business Logic** remains private.

We believe in "Security through Obscurity" for core algorithms, ensuring that the innovative "Drift Engine" and high-concurrency strategies remain exclusive to the PixellyFan team until the global MVP launch.

**Q: Can I contribute to the project?**  
A: While the core engine is proprietary, we are open to discussions regarding integrations, security audits, and strategic partnerships. Please refer to the Contact section.

**Q: How do you handle 5,000+ concurrent WebSocket connections?**  
A: We use a combination of Redis Adapter (for horizontal scaling), BullMQ (to offload heavy lifting to workers), and Cloudflare (for WebSocket optimization and DDoS protection).

**Q: What happens if the server crashes during a match?**  
A: All "Tug" states are persisted in PostgreSQL. The Redis state can be rebuilt from the DB on restart.

---

## 🤝 Contact

- **Project Link:** [Private Repository - Showcase Only]
- **Issues:** Contact the maintainers for access.

---

## 👨‍💻 Developed By

**Danial Ebrahimi** | Computer Engineering  
*Focusing on high-concurrency systems, multi-tenant architectures, and scalable web solutions.*

---

<p align="center">
  <i>Built with ❤️ by Danial Ebrahimi</i><br/>
  <i>© 2026 PixellyFan Engine. All internal source codes are proprietary.</i>
</p>
