# CI/CD Workflows

We use **GitHub Actions** for Continuous Integration and Continuous Deployment.

## Workflows

### 1. Continuous Integration (`ci.yml`)

Triggered on: `push` to `main`, `develop`, and all `pull_request`.

**Jobs:**

* **Build & Test**:
  * Sets up JDK 24.
  * Injects `google-services.json` from secrets.
  * Runs Unit Tests (`./gradlew testDebugUnitTest`).
  * Runs Lint Checks (`./gradlew lintDebug`).
  * Assembles the Debug APK.

### 2. Pro Backend Deployment (`deploy-pro-backend.yml`)

Triggered on: `push` to `main` or `develop` with changes in `pro-backend/`.

**Jobs:**

* **Deploy**:
  * Deploys the Cloudflare Worker to the appropriate environment (Staging or Production).
  * Injects `GOOGLE_APPLICATION_CREDENTIALS_JSON` secret.

### 3. Release (`release.yml`)

Triggered on: Pushing a tag (e.g., `v1.0.0`).

**Jobs:**

* **Release**:
  * Builds the Release APK.
  * Creates a GitHub Release with the APK attached.

### 4. Code Quality (`sonarqube.yml`)

Triggered on: `push` to `main` and `pull_request`.

**Jobs:**

* **Analysis**: Reports code quality metrics to SonarCloud.

### 5. Website Deployment (`deploy-website.yml`)

Triggered on: `push` to `main` with changes in `website/` folder.

**Jobs:**

* **Deploy**: Deploys the static landing page to GitHub Pages.

## Secrets & Variables

| Name | Type | Description |
|------|------|-------------|
| `CLOUDFLARE_API_TOKEN_PROD` | Secret | Cloudflare API Token for Production |
| `CLOUDFLARE_ACCOUNT_ID` | Secret | Cloudflare Account ID |
| `GOOGLE_APPLICATION_CREDENTIALS_JSON_PROD` | Secret | Google Service Account for Production |
| `FIREBASE_GOOGLE_SERVICES_JSON_DEBUG` | Secret | Debug google-services.json for Android |

---
_Note: We do not maintain an automated deployment for the community relay version as it is intended for manual self-hosting._
