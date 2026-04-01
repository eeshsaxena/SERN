# Golf Charity Subscription Platform

A full-stack MERN-style subscription platform where golfers subscribe, enter monthly draws, and contribute to charities.

## Tech Stack

- **Frontend:** React 18 + Vite → deployed on **Vercel**
- **Backend:** Node.js + Express → deployed on **Render**
- **Database:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth (JWT)
- **Payments:** Stripe (+ built-in Demo Gateway for development)

## Features

- 🏌️ Monthly draw system (random & score-weighted algorithmic modes)
- 🏆 Prize calculator (40%/35%/25% split for 5/4/3 match)
- 💳 Stripe subscription payments (£20/month or £200/year)
- 💚 Charity contribution system (min 10% per billing cycle)
- 🔐 Role-based access (subscriber / admin)
- 📊 Admin analytics dashboard

## Environment Variables

### Client (`client/.env`)
```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_API_URL=https://your-render-app.onrender.com/api
VITE_STRIPE_PUBLISHABLE_KEY=
```

### Server (`server/.env`)
```
PORT=5000
CLIENT_URL=https://your-vercel-app.vercel.app
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
```

## Setup

1. Run `supabase/schema.sql` in your Supabase SQL editor
2. `cd server && npm install && npm run dev`
3. `cd client && npm install && npm run dev`
