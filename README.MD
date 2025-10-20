# 💬 Dev Zone - The Cloudflare Chat App

A modern, lightweight chat application built entirely on **Cloudflare’s edge platform** — designed to support **1:1 chats**, **group messaging**, and **personal notes**, with **photo and file sharing** via R2.  
All realtime communication is powered by **Durable Objects**, ensuring global scalability without centralized servers.


## 🚀 Goal

This project aims to demonstrate how a **full chat experience** — messaging, file uploads, user presence, and live updates — can be achieved **entirely using Cloudflare services**.  
The focus is on simplicity, performance, and leveraging the distributed nature of Cloudflare’s edge network.

### Core Features
- ✅ 1:1 private chats  
- ✅ Group chat rooms  
- ✅ Personal notes (self-chat)  
- ✅ File & image sharing via R2  
- ✅ Realtime updates with Durable Objects  
- ✅ D1-backed persistent chat history  
- ✅ Fully serverless — no dedicated backend servers


## 🧱 Architecture Overview

The system is built using the following components:

| Layer | Technology | Purpose |
|-------|-------------|----------|
| **Frontend** | React (Vite + TypeScript) | User interface served via Cloudflare Pages |
| **Backend API** | Cloudflare Workers (Hono) | REST + WebSocket endpoints for authentication, chat, uploads |
| **Realtime Engine** | Durable Objects | Manages active room connections and message broadcast |
| **Database** | D1 | Stores users, rooms, memberships, and message history |
| **File Storage** | R2 | Stores uploaded photos, videos, and files |
| **Cache / Ephemeral Data** | Cloudflare KV | Optional: typing indicators, presence, short-lived tokens |


## 🗂 Directory Structure

```
dev-zone/
│
├─ ws/
│   ├─ web/              # React frontend (Vite + TypeScript)
│   ├─ worker/           # Cloudflare Worker backend (Hono)
│   └─ shared/           # Shared TypeScript types
│
├─ wrangler.toml         # Root configuration for Cloudflare
├─ package.json          # Root workspace definition
└─ README.md
```


## ⚙️ Local Development

Prerequisites
- Node.js 18+
- npm or pnpm
- Wrangler CLI
- Cloudflare account

### Step 1: Clone & Install
```bash 
git clone https://github.com/ashtacore/dev-zone.git
cd dev-zone
npm install
```

### Step 2: Configure Local Cloudflare DB & Storage
```bash
npx wrangler d1 create chat-db
npx wrangler d1 execute chat-db --file=./ws/worker/schema.sql
npx wrangler r2 bucket create chat-files
```

### Step 3: Start Development Servers
```bash
npm run dev
```

This runs:
- Frontend: `http://localhost:5173`
- Worker API: `http://localhost:8787`

Your React app will connect to the local API automatically.


## 🚀 Deployment

### Step 1: Deploy Backend
```bash 
npm run deploy --workspace worker
```

This deploys the Worker, Durable Objects, and database bindings to Cloudflare.

### Step 2: Deploy Frontend
Deploy via Cloudflare Pages:
- Build command: npm run build --workspace web
- Output directory: dist/web

Set environment variables for the API endpoint:

`VITE_API_URL=https://your-worker.yourdomain.workers.dev`

### License
MIT © 2025 Jay Runyan