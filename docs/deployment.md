# GCP Deployment (Cloud Run Continuous Deployment)

This deployment strategy allows you to test your code automatically in GitHub via GitHub Actions, but leaves the actual building and deployment of your Docker images completely to Google Cloud Platform automatically.

## 1. Continuous Integration (GitHub Actions)
Every time you push code to `main` (or open a pull request), the `.github/workflows/ci.yml` pipeline will automatically:
1. Spin up Java 21 and Node 20 testing environments.
2. Run your Backend JUnit tests.
3. Run your Frontend Karma tests.
If this pipeline passes, you know your repository is safe to trigger a GCP build!

## 2. Prepare the Database (GCP Dashboard)
1. Go to the **Cloud SQL** page on GCP.
2. Create a new **PostgreSQL** instance (version 16 recommended).
3. Save the connection details (IP address, and the password you configure).

## 3. Continuous Deployment (GCP Cloud Run)
Instead of building images manually, GCP can build them natively off your `Dockerfile` every time it sees a commit on GitHub!

### Deploying the Backend
1. Go to **Cloud Run** in the GCP dashboard.
2. Click **Create Service**.
3. Select **"Continuously deploy from a repository"**.
4. Click **Set Up Cloud Build**.
   - Authenticate with your GitHub account.
   - Select your repository (`tech-asset-portal`).
   - Branch: `^main$`
   - Build Type: **Dockerfile**
   - Source directory: `/backend`
   - Dockerfile location: `Dockerfile`
5. Service Name: `tech-asset-portal-backend`
6. Authentication: **Allow unauthenticated invocations**.
7. Expand **"Container, Connections, Security"**.
   - Under the **Connections** tab, find **Cloud SQL connections**. Select your database instance from the dropdown. *(This automatically creates a highly secure, private tunnel!)*
8. Under the **Variables & Secrets** tab, inject your variables:
   - `SPRING_PROFILES_ACTIVE`: `gcp`
   - `DB_HOST`: Set this to your Cloud SQL **Connection Name** (e.g., `your-project:us-central1:your-db-instance`). *Do NOT use the IP address.* 
   - `DB_PASSWORD`: Your database password
   - `DB_USER`: `portal_user` (or the user you created)
   - `JWT_SECRET`: Generate a safe, 32+ byte string
9. Click **Create**.
*Every time you push to `main`, Cloud Run will automatically clone your repo, build the Java image, and deploy a new revision.*

### Deploying the Frontend
Repeat the exact same process above for the Front End Application, with two tweaks:
1. Source directory: `/frontend`
2. Service Name: `tech-asset-portal-frontend`

*(Note: In a pure production layout, Firebase Hosting is standard for frontend SPAs, but Cloud Run Continuous Deployment handles Dockerfiles natively and beautifully for this as well!)*
