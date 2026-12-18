# LifeOS — AI Business Advisor for Small Businesses

LifeOS turns a small business's raw sales, inventory and expense records into a daily dashboard, sales forecasts, alerts and an AI advisor that the owner can question in plain language. It is built for the shops, restaurants and salons that keep their numbers in a notebook or a spreadsheet and have no analyst.

It ships as a **web app** and a **mobile app** that share one backend.

## Features

- **Data ingestion.** Upload sales, inventory and expenses as CSV (a template is provided), or send them through the API.
- **Dashboard.** Revenue, top sellers and stock levels at a glance.
- **Forecasts.** Projected sales built from recent history and current stock, cached for 7 days.
- **Alerts and actions.** Low stock and unusual trends, each with a suggested next action.
- **AI insights and chat.** Ask "What should I restock this week?" and get an answer grounded in the business's own data (Google Gemini 2.5 Flash).
- **Voice briefing.** A spoken daily summary of how the business is doing.

## Tech stack

| Layer | Tools |
|---|---|
| Web | React Router 7, Vite, Tailwind CSS, Recharts |
| Mobile | Expo 54 (React Native), Expo Router |
| API | Route handlers in `apps/web/src/app/api` |
| Database | PostgreSQL (Neon serverless driver, Supabase also supported) |
| AI | Google Gemini 2.5 Flash |
| Hosting | Render (web and API) |

## Structure

```
apps/
├── web/      # Web dashboard + API routes
│   └── src/app/api/   # actions, alerts, business, chat, dashboard,
│                      # data-ingestion, forecasts, insights, voice-briefing
└── mobile/   # Expo app: Dashboard, AI Chat, Settings tabs
```

Data model: `businesses`, `sales`, `inventory`, `expenses`, `forecasts`, `insights`, `alerts`, `actions`, `voice_briefings`.

## Run locally

```bash
# Web + API
cd apps/web
npm install
npm run dev

# Mobile (in a second terminal)
cd apps/mobile
npm install
npx expo start
```

Set `DATABASE_URL` in `apps/web/.env`, and set `EXPO_PUBLIC_BASE_URL` in `apps/mobile/.env` to point at the web server. See [deployment_guide.md](deployment_guide.md) for deploying to production.

## Author

**Olimi Archangel**, Electrical Engineering, Kampala International University. Founder of [IRUGA](https://github.com/OLIMIARC/iruga).
