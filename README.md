# Offramp USDT

Web and mobile app for USDT off-ramp (exchange, withdrawals). Frontend (Vite + React) talks to a Node/Express backend; both use the same Supabase project.

## Running the app (frontend + backend)

From the **project root**:

```bash
npm install
npm run dev
```

This starts:

- **Backend** (Express) on `http://localhost:3000`
- **Frontend** (Vite) on `http://localhost:8081`

Open **http://localhost:8081** in your browser. The Vite dev server proxies `/api` to the backend, so the app works without extra config.

### Environment

- **Root `.env`** – used by the Vite frontend:
  - `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` – Supabase (same project as server)
  - `VITE_API_URL` – backend base URL (default `http://localhost:3000` for local dev)

- **`server/.env`** – used by the Express backend:
  - `SUPABASE_URL` – must match the frontend project (same as `VITE_SUPABASE_URL`)
  - `SUPABASE_SERVICE_ROLE_KEY` – from Supabase Dashboard → Project Settings → API (service_role key)
  - `PORT` – default 3000

Add your Supabase **service_role** key in `server/.env` so the backend can access the database. Without it, the server still runs but uses mock fallbacks.

## Mobile app (React Native / Expo)

The mobile app is a WebView that loads the same web app.

1. Start the web app: from root run `npm run dev` (backend on 3000, frontend on 8081).
2. In `mobile/App.js`, `WEB_APP_URL` is set to:
   - **Local:** `http://10.0.2.2:8081` (Android emulator) or `http://localhost:8081` (iOS simulator)
   - **Production:** set `PRODUCTION_URL` to your deployed web app URL and `IS_PRODUCTION = true`.

Run the mobile app from the `mobile/` folder (e.g. `npx expo start`). It will load the web app from the URL above.

## Admin panel

- URL: `http://localhost:8081/admin/login`
- Demo credentials: username `admin`, password `admin123` (if your backend/admin auth is set up for that).

---

## Hosting the backend on Vercel

The backend is set up to run as a Vercel serverless function via `api/index.js`, which loads the Express app from `server/index.js`. All `/api/*` requests are handled by that function.

### 1. Deploy

- Connect the repo to [Vercel](https://vercel.com) (Import Git Repository).
- **Root Directory:** leave as the repo root (so both `api/` and `server/` are included).
- **Build:** If you deploy only the backend, you can set Build Command to `echo "No build"` and Output Directory to `.`. If you deploy frontend and backend together, keep your existing Vite build (e.g. Build Command: `npm run build`, Output Directory: `dist`).

### 2. Environment variables

In the Vercel project: **Settings → Environment Variables**. Add the same vars your backend uses (from `server/.env`), for example:

| Variable | Description |
|----------|-------------|
| `SUPABASE_URL` | Same as frontend (e.g. `https://xxxx.supabase.co`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key from Supabase Dashboard → Project Settings → API |
| `PORT` | Optional; not used in serverless |
| `TRON_PRO_API_KEY` | If you use TRON API |
| `ENCRYPTION_KEY` | If used by server |
| Any other vars read by `server/` (payout, KYC, etc.) | As in `server/.env` |

Apply these to **Production** (and optionally Preview) and redeploy.

### 3. Point the frontend at the deployed API

After deploy, your API base URL is `https://<your-vercel-project>.vercel.app`.

- **If frontend is on the same Vercel project:** use relative URLs (e.g. `fetch('/api/...')`) so no change is needed.
- **If frontend is elsewhere (e.g. another domain or local):** set `VITE_API_URL=https://<your-vercel-project>.vercel.app` in the frontend’s build environment (e.g. Vercel env for the frontend app, or `.env` for local) and rebuild.

### 4. Notes

- The server already skips `app.listen()` and background workers when `process.env.VERCEL` is set, so it behaves correctly as a serverless function.
- Long-running or heavy work may need a higher **Function max duration** (e.g. in `vercel.json` under `functions["api/index.js"]`; free tier limits apply).
- For file uploads or large payloads, check [Vercel’s request body limits](https://vercel.com/docs/functions/config).
