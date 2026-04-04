# GCP Deployment Guide

This project uses a two-track CI/CD strategy:

- **GitHub Actions** runs tests on every push to `main` (fast feedback)
- **GCP Cloud Run** watches the repo and builds + deploys automatically from the Dockerfile whenever tests pass

---

## Prerequisites

- A GCP project with billing enabled
- Owner or Editor role on the project
- The GitHub repo connected to your GCP account (done during Cloud Run setup below)

---

## Step 1 — Enable Required GCP APIs

In the GCP console, navigate to **APIs & Services → Library** and enable:

- Cloud Run API
- Cloud Build API
- Cloud SQL Admin API
- Secret Manager API (optional, for storing secrets)

Or run in Cloud Shell:
```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com sqladmin.googleapis.com secretmanager.googleapis.com
```

---

## Step 2 — Create the Database (Cloud SQL)

1. Go to **Cloud SQL → Create Instance**
2. Choose **PostgreSQL**, version **16**
3. Instance ID: `portal-db`
4. Set a strong root password and save it
5. Region: choose one close to your users (e.g. `us-central1`)
6. Under **Connections**, enable **Private IP** (recommended) or keep **Public IP** with authorized networks
7. Click **Create Instance** — takes ~5 minutes

Once created:
1. Click **Databases → Create Database**: name it `portal_db`
2. Click **Users → Add User Account**: username `portal_user`, set a password

Note your **Connection Name** — it looks like `your-project-id:us-central1:portal-db`. You'll need this for Cloud Run.

---

## Step 3 — Deploy the Backend (Cloud Run)

1. Go to **Cloud Run → Create Service**
2. Select **"Continuously deploy from a repository"**
3. Click **Set Up with Cloud Build**:
   - Provider: **GitHub**
   - Authenticate and select your repository
   - Branch: `^main$` (regex — deploys on every push to main)
   - Build Type: **Dockerfile**
   - Source location: `/backend`
   - Dockerfile path: `Dockerfile`
4. Service name: `portal-backend`
5. Region: same as your Cloud SQL instance
6. Authentication: **Allow unauthenticated invocations** (the JWT layer handles auth)
7. Expand **Container, Connections, Security**:

   **Container tab:**
   - Container port: `8080`
   - Memory: `512 MiB` minimum, `1 GiB` recommended
   - CPU: `1`

   **Connections tab:**
   - Under **Cloud SQL connections**, click **Add Connection**
   - Select your `portal-db` instance
   - This creates a secure Unix socket — no password exposed in network traffic

   **Variables & Secrets tab — add these environment variables:**

   | Variable | Value |
   |----------|-------|
   | `SPRING_PROFILES_ACTIVE` | `gcp` |
   | `DB_HOST` | your Connection Name e.g. `your-project:us-central1:portal-db` |
   | `DB_NAME` | `portal_db` |
   | `DB_USER` | `portal_user` |
   | `DB_PASSWORD` | the password you set in Step 2 |
   | `JWT_SECRET` | a base64-encoded 32+ byte random string (see note below) |
   | `JWT_EXPIRY_MS` | `86400000` (24 hours) |

   > **Generating a JWT secret:**
   > ```bash
   > openssl rand -base64 32
   > ```

8. Click **Create**

Cloud Run will now trigger a build and deploy whenever you push to `main`. The first deploy takes ~3–4 minutes. Subsequent deploys are faster due to Docker layer caching.

**Verify the backend is running:**
```
https://your-backend-url/api/actuator/health
```
Should return `{"status":"UP"}`.

---

## Step 4 — Deploy the Frontend (Cloud Run)

Repeat Step 3 with these differences:

| Setting | Value |
|---------|-------|
| Source location | `/frontend` |
| Dockerfile path | `Dockerfile` |
| Service name | `portal-frontend` |
| Container port | `80` |
| Memory | `256 MiB` |

**Environment variable to add:**

| Variable | Value |
|----------|-------|
| `API_URL` | the URL of your backend Cloud Run service (e.g. `https://portal-backend-xyz-uc.a.run.app`) |

> **Important:** The frontend Dockerfile builds the Angular app at image-build time. The `apiUrl` in `environment.ts` is compiled into the bundle. If you need to change the backend URL after building, you must rebuild the image.
>
> For local development this is fine — `environment.ts` already points to `http://localhost:8080`. For GCP, either:
> - (Recommended) Use the nginx proxy: the `nginx.conf` already proxies `/api/` to `http://backend:8080` — works perfectly in `docker-compose` but not standalone Cloud Run
> - Or: set `apiUrl` in `environment.production.ts` to your Cloud Run backend URL before deploying

**Verify the frontend:**
Visit your frontend Cloud Run URL — the login page should load.

---

## Step 5 — Test End-to-End

1. Open the frontend URL
2. Log in as `admin@company.com` / `Password1!` (seed user)
3. Verify assets, requests, and dashboard load with real data
4. Check Cloud Run logs: **Cloud Run → portal-backend → Logs** — you should see structured JSON logs with `correlationId` on each request

---

## CI Pipeline (GitHub Actions)

The `.github/workflows/ci.yml` pipeline runs automatically on every push to `main` and every pull request:

| Job | What it does |
|-----|-------------|
| `backend-test` | Sets up Java 21, runs `./mvnw verify` (unit + integration tests), uploads test results and JAR as artifacts |
| `frontend-test` | Sets up Node 20, runs `ng test --browsers=ChromeHeadless`, runs production build, uploads `dist/` as artifact |

If either job fails, the push is still accepted to the repo but Cloud Run's build will also fail — you'll see the failure in both GitHub Actions and the Cloud Run build history.

To require CI to pass before merging PRs, go to **GitHub → Settings → Branches → Branch protection rules** and enable **"Require status checks to pass before merging"**, then select `backend-test` and `frontend-test`.

---

## Environment Variables Reference

| Variable | Used by | Description |
|----------|---------|-------------|
| `SPRING_PROFILES_ACTIVE` | Backend | Set to `gcp` on Cloud Run |
| `DB_HOST` | Backend | Cloud SQL connection name |
| `DB_NAME` | Backend | Database name (`portal_db`) |
| `DB_USER` | Backend | Database user (`portal_user`) |
| `DB_PASSWORD` | Backend | Database password |
| `JWT_SECRET` | Backend | Base64 secret, min 32 bytes |
| `JWT_EXPIRY_MS` | Backend | Token lifetime in ms (`86400000` = 24h) |

---

## Dockerfile Paths (for Cloud Run setup)

| Service | Source location | Dockerfile |
|---------|----------------|------------|
| Backend | `/backend` | `Dockerfile` |
| Frontend | `/frontend` | `Dockerfile` |
