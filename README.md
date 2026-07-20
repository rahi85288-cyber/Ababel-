# ABABEL AI

A full-stack AI workspace powered by Groq LLaMA (lightning-fast chat) and Pollinations.ai (free image generation), with Supabase for authentication and persistent history.

---

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in your keys:

| Variable | Where to get it | Required? |
|---|---|---|
| `GROQ_API_KEY` | https://console.groq.com (free) | ✅ Yes |
| `VITE_SUPABASE_URL` | Supabase → Settings → API | For auth & history |
| `VITE_SUPABASE_ANON_KEY` | Supabase → Settings → API | For auth & history |

> **Image generation works without any API key** — it uses Pollinations.ai for free.

### 3. Set up Supabase (optional but recommended)

Run the SQL in `SUPABASE_SETUP.md` inside your Supabase SQL Editor to create the required tables.

### 4. Start the development servers

```bash
npm run dev
```

This starts:
- **Frontend** (Vite) → http://localhost:5173
- **API Server** (Express) → http://localhost:3001

---

## Project Structure

```
ababel-ai/
├── server/                   # Express API backend
│   ├── index.ts              # Server entry point
│   └── routes/
│       ├── chat.ts           # Groq LLaMA chat endpoint
│       └── images.ts         # Pollinations.ai image endpoint
├── src/                      # React frontend
│   ├── App.tsx               # Root component + routing
│   ├── index.css             # Brand tokens + Tailwind CSS
│   ├── lib/
│   │   ├── api.ts            # Fetch-based API client
│   │   ├── auth.tsx          # Supabase auth context
│   │   ├── db.ts             # Supabase database helpers
│   │   └── supabase.ts       # Supabase client
│   ├── components/
│   │   ├── layout/           # AppShell, Sidebar, ProtectedRoute
│   │   └── ui/               # 55 shadcn/ui components
│   ├── pages/
│   │   ├── landing/          # Public landing page
│   │   ├── auth/             # Login, Signup, Forgot/Reset password
│   │   ├── dashboard/        # Overview + stats
│   │   ├── chat/             # AI chat interface
│   │   ├── images/           # Image generation
│   │   ├── history/          # Chat + image history
│   │   └── settings/         # Profile settings
│   └── hooks/
│       ├── use-mobile.tsx    # Responsive breakpoint hook
│       └── use-toast.ts      # Toast hook
├── .env.example              # Environment variable template
├── index.html
├── package.json              # All dependencies — no workspace refs
├── tsconfig.json             # Frontend TypeScript config
├── tsconfig.server.json      # Server TypeScript config
└── vite.config.ts            # Vite config with API proxy
```

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/chat` | Send messages to Groq LLaMA |
| POST | `/api/images/generate` | Generate image via Pollinations.ai |
| GET | `/api/health` | Server health check |

### POST `/api/chat`

```json
{
  "messages": [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user", "content": "Hello!" }
  ]
}
```

Response: `{ "content": "Hello! How can I help you today?" }`

### POST `/api/images/generate`

```json
{ "prompt": "A neon cyberpunk city at night, ultra detailed" }
```

Response: `{ "imageUrl": "https://image.pollinations.ai/prompt/..." }`

---

## Production Build

```bash
npm run build    # Build frontend to dist/public/
npm start        # Start Express server (serves API + static frontend)
```

---

## Deploy to Vercel

1. Push this project to GitHub
2. Import the repo on Vercel
3. Set the **Build Command** to `npm run build`
4. Set the **Output Directory** to `dist/public`
5. Add environment variables in Vercel → Settings → Environment Variables
6. Deploy a separate backend (Railway, Render, Fly.io) for the Express server, or convert to Vercel serverless functions

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS v4 |
| Routing | Wouter |
| UI Components | shadcn/ui (Radix UI primitives) |
| State | TanStack React Query |
| Backend | Express.js, TypeScript, tsx |
| AI Chat | Groq SDK (LLaMA 3.3 70B) |
| Image Gen | Pollinations.ai (Flux model, free) |
| Auth & DB | Supabase |
| Markdown | react-markdown + rehype-highlight + remark-gfm |
