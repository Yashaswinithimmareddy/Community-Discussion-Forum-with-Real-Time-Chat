# PulseForum — Community Discussion Forum with Real-Time Chat

A modular, full-stack **Community Discussion Forum & Real-Time Chat** platform built with **Next.js (App Router + Tailwind + PWA)**, **NestJS + Prisma + PostgreSQL**, **Socket.IO + Redis Pub/Sub**, **Meilisearch**, and **BullMQ**.

## Architecture & Repository Layout

```text
├── apps/
│   ├── web/        # Next.js 15 App Router + Tailwind CSS + PWA (manifest + service worker)
│   ├── api/        # NestJS REST API + Prisma ORM + JWT Auth + Meilisearch + BullMQ Digest Worker
│   └── ws/         # Socket.IO Real-Time Gateway (Chat channels/DMs, Presence, Typing, Redis Adapter)
└── infra/
    └── docker-compose.yml  # PostgreSQL 16, Redis 7, Meilisearch, MinIO (S3), API, WS, Web
```

## Core Features

- **Auth & Roles (`/auth`, `/users`)**: JWT authentication (`bcryptjs` password hashing) with `ADMIN`, `MOD`, and `MEMBER` roles.
- **Forum Discussions (`/categories`, `/tags`, `/posts`, `/comments`, `/votes`)**: Markdown posts, categories & tags, threaded nested comments (`parentId`), up/down voting, bookmarks, and file uploads (`/files/upload`).
- **Real-Time Chat & Presence (`/rooms`, Socket.IO `:4001`)**: Public channels (`#general`, `#engineering`, `#showcase`), 1-on-1 DMs, live online presence, typing indicators, and attachment sharing with optional Redis Pub/Sub adapter.
- **Instant Search & Notifications (`/search/posts`, `/notify`)**: Meilisearch-backed search (with automatic in-memory fallback in `STORAGE_MODE=memory`), `@mention` / reply / DM notifications, and admin webhook registry (`/notify/webhooks`).
- **Moderation & Scheduled Jobs (`/moderation`, `/jobs`)**: Content flagging, heuristic toxicity auto-flagging, moderator review queue, member ban controls, rate limiting, and BullMQ daily 9:00 AM digest (`0 9 * * *`).

## Quick Start (Local Demo Mode — No Docker Required)

By default `.env.example` sets `STORAGE_MODE=memory`, which seeds demo users, categories, posts, comments, rooms, and messages automatically so you can run everything immediately:

### 1. Install Dependencies
```bash
npm --prefix apps/api install
npm --prefix apps/ws install
npm --prefix apps/web install
```

### 2. Start Services (3 terminals)
```bash
npm run dev:api   # NestJS REST API on http://localhost:3001
npm run dev:ws    # Socket.IO Gateway on http://localhost:4001
npm run dev:web   # Next.js App on http://localhost:3000
```

### Demo Accounts (Password: `password123`)
- **Admin**: `admin@community.dev` (`@alex_admin`)
- **Moderator**: `mod@community.dev` (`@maya_mod`)
- **Member**: `sam@community.dev` (`@sam_dev`)

## Production / Full Stack (Docker Compose)

```bash
cp .env.example .env
docker compose -f infra/docker-compose.yml up --build
```

- **Web PWA**: http://localhost:3000
- **NestJS API**: http://localhost:3001/health
- **Socket.IO WS**: http://localhost:4001/health
- **Meilisearch**: http://localhost:7700
- **MinIO Console**: http://localhost:9001

To seed PostgreSQL in Prisma mode:
```bash
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
```

## Running Tests

- **API Integration Tests (Jest + Supertest)**: `npm run test:api`
- **WebSocket Gateway Tests (Jest + socket.io-client)**: `npm run test:ws`
- **Playwright E2E Tests**: `npm run test:e2e`
