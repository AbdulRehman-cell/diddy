# Deploy This Static Site to Render — 5 Minute Guide

This project is a **plain static HTML/CSS/JS site**. There is no build step, no Node.js, no npm. It is served by a small pinned **nginx** Docker image.

## Prerequisites
- A [Render](https://render.com) account (free to sign up)
- This repo pushed to GitHub/GitLab

## Option A: Deploy via Render Dashboard (fastest, no CLI needed)

1. Push this repo to GitHub.
2. Go to https://dashboard.render.com → **New** → **Blueprint**.
3. Select your repo. Render will detect `render.yaml` automatically and configure the Docker web service.
4. Click **Apply** — Render builds the Dockerfile and deploys.
5. Your site is live at `https://<your-service-name>.onrender.com`.

## Option B: Deploy via 3 commands (local Docker test, then push)

```bash
# 1. Build the image locally to verify it works
docker build -t static-site:1.0.0 .

# 2. Run it and check the health endpoint
docker run -d -p 8080:8080 --name static-site static-site:1.0.0 && curl http://localhost:8080/healthz

# 3. Push to your git remote — Render auto-deploys on push (if connected via Blueprint/GitHub)
git push origin main
```

## Enabling CI/CD auto-deploy (GitHub Actions)

1. In Render Dashboard → your service → **Settings** → **Deploy Hook** → copy the URL.
2. In GitHub repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:
   - Name: `RENDER_DEPLOY_HOOK_URL`
   - Value: (paste the hook URL)
3. Every push to `main` now runs `.github/workflows/deploy.yml`, which builds, smoke-tests, then triggers Render deploy.

## Local development (no Docker)

Just open `index.html` in a browser, or serve it with any static server, e.g.:
```bash
python3 -m http.server 8080
```

## Troubleshooting
- **Health check fails**: confirm container is listening on port `8080` (matches `render.yaml` and `Dockerfile EXPOSE`).
- **404 on routes like `/about`**: nginx tries `about.html` automatically via `try_files`.
- **Blank page**: check `assets/` paths are relative and case-correct (Linux filesystem is case-sensitive).