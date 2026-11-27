# Deployment (Render + Vercel)

This project deploys as two services:

- **Backend:** FastAPI on Render (`render.yaml`).
- **Frontend:** React/Vite on Vercel (`frontend/`).

## 1. Push the repository

Make sure `main` is pushed to GitHub. Render and Vercel both deploy from it.

## 2. Deploy the backend on Render

1. Sign in at https://render.com and choose **New → Blueprint**.
2. Connect the GitHub repository.
3. Render reads `render.yaml` and creates the `sevacare-api` web service.
4. When prompted for `CORS_ORIGINS`, enter the Vercel URL you will get in step 3,
   as a JSON list, for example:

   ```text
   ["https://sevacare.vercel.app"]
   ```

   You can leave it as `["http://localhost:5173"]` for now and update it later.
5. Deploy and wait for the health check to pass.

Your API will be at:

```text
https://sevacare-api.onrender.com/api/v1
```

Check it:

```text
https://sevacare-api.onrender.com/api/v1/health
```

### Free-plan limitation

Render's free web services have an ephemeral filesystem, so the SQLite database
is reset on every deploy or restart, and the service sleeps after 15 minutes of
inactivity (the first request afterwards is slow).

For persistent data, either:

- Upgrade the service to a paid plan and attach a disk:

  ```yaml
  plan: starter
  disk:
    name: sevacare-data
    mountPath: /var/data
    sizeGB: 1
  ```

  and set `DATABASE_URL` to `sqlite:////var/data/app.db`, or
- Use Render Postgres. Add `psycopg[binary]` to `backend/requirements.txt` and set
  `DATABASE_URL` to the Postgres connection string.

## 3. Deploy the frontend on Vercel

1. Sign in at https://vercel.com and choose **Add New → Project**.
2. Import the same GitHub repository.
3. Configure the project:
   - **Root Directory:** `frontend`
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Add an environment variable:

   ```text
   VITE_API_BASE_URL = https://sevacare-api.onrender.com/api/v1
   ```

5. Deploy. Your app will be at `https://<project>.vercel.app`.

`VITE_API_BASE_URL` is baked in at build time. If you change it, redeploy the
frontend.

## 4. Connect the two services

1. Copy the Vercel production URL.
2. In Render, open `sevacare-api` → **Environment**.
3. Set `CORS_ORIGINS` to a JSON list containing that URL:

   ```text
   ["https://sevacare.vercel.app"]
   ```

   To allow Vercel preview deployments too, add their URLs to the list.
4. Save; Render redeploys automatically.

## 5. Verify

- `https://sevacare-api.onrender.com/api/v1/health` returns `"status": "ok"`.
- Open the Vercel URL, register an account, and run a symptom check.
- Try the SMS demo from the header.

## Production notes

- `ENVIRONMENT=production` disables the demo pharmacist seed and the SMS outbox
  endpoint (`GET /api/v1/sms/outbox` returns 404).
- SMS still uses the mock provider; messages are not sent to real phones.
- There are no database migrations. Tables are created on startup, and the demo
  facility/medicine data is seeded only when those tables are empty.
- Never commit `.env` files. Set secrets only in the Render/Vercel dashboards.
