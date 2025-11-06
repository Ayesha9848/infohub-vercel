# InfoHub — Next.js (Full-Stack) for Vercel

Single repo: Next.js pages router + API routes + Tailwind + lucide-react.

## Dev
```bash
npm install
npm run dev
# http://localhost:3000
```

## Deploy on Vercel
1. Push this folder to a GitHub repo.
2. Import into Vercel → Framework: **Next.js**.
3. No env vars required. Click **Deploy**.

## Endpoints
- `/api/weather?city=Hyderabad`
- `/api/rates` (INR → USD, EUR)
- `/api/quote`

## Notes
- Weather via Open-Meteo (no key).
- FX via exchangerate.host (no key).
- Tailwind ready in `styles/globals.css`.
