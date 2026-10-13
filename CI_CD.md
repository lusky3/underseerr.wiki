# CI/CD Workflows

We use **GitHub Actions** for Continuous Integration and Continuous Deployment. Every workflow lives in `.github/workflows/`.

## Workflows

### 1. Android CI (`ci.yml`)

Triggered on: `push` and `pull_request` targeting `main`, `develop`, or `release/*`, except changes that only touch Markdown, `website/`, `docs/`, `LICENSE` or `SECURITY.md`.

**Jobs:**

* **Build & Test**:
  * Sets up JDK 21.
  * Injects `google-services.json` from secrets.
  * Runs unit tests with coverage (`./gradlew jacocoTestReport`).
  * Runs lint checks (`./gradlew lintDebug`).
  * Assembles the debug APK (`./gradlew assembleDebug`).

### 2. Code Coverage (`codecov.yml`)

Triggered on: `push` and `pull_request` targeting `main` (same path exclusions as Android CI).

**Jobs:**

* **Test & Coverage**: Runs `:androidApp:testDebugUnitTest` and `:androidApp:jacocoTestReport`, then uploads the report to Codecov.

### 3. Functions CI (`functions-ci.yml`)

Triggered on: `push` and `pull_request` targeting `main`, `develop`, or `release/*` that change `functions/**` or the workflow itself.

**Jobs:**

* **Functions - Lint, Build & Audit**:
  * Uses the Node.js version from `engines.node` in `functions/package.json` — the same field Firebase deploys from — so CI always tests the runtime that would ship.
  * `npm ci` (fails on an unresolvable lockfile).
  * `npm run lint:check` (ESLint without `--fix`; the `lint` script keeps `--fix` because it is the Firebase predeploy hook).
  * `npm run build` (`tsc`).
  * `npm audit --omit=dev --audit-level=critical`.

### 4. Security Scans

* **GitGuardian Scan (`gitguardian.yml`)**: secret scanning on `push` and `pull_request` targeting `main`.
* **Snyk Security (`snyk.yml`)**: dependency and code scanning on `push` and `pull_request` targeting `main` (same path exclusions as Android CI). Results are uploaded to GitHub code scanning.

### 5. Release (`release.yml`)

Triggered on:

* Pushing a tag matching `v*` (e.g. `v1.0.9`) — publishes a **full release**.
* Pushing to a `release/*` branch — publishes a **pre-release** tagged `<branch>-<short sha>`.
* A nightly schedule (00:00 UTC) — publishes a `nightly` **pre-release**, but only if APK-relevant files changed in the last 24 hours.
* Manual `workflow_dispatch`.

**Jobs:**

* **Build & Release**:
  * Runs `./gradlew verifyAppVersion`, which fails if `appVersionCode`/`appVersionName` in `gradle/libs.versions.toml` do not match the top entry of `AppChangelog.kt`.
  * Builds the signed release APK (`:androidApp:assembleRelease`).
  * Creates a Sentry release when Sentry secrets are configured.
  * Creates a GitHub Release with the APK attached and auto-generated release notes.

> Because pushing to `release/*` publishes a pre-release, use a different prefix (e.g. `chore/`) for branches that only prepare a release.

### 6. Pro Backend Deployment (`deploy-pro-backend.yml`)

Triggered on: `push` to `main`, `develop`, or `release/*` with changes in `pro-backend/`, or manual `workflow_dispatch` (choose `staging` or `production`).

**Jobs:**

* **check**: `npm ci` and a TypeScript type check (`tsc --noEmit`). Both deploy jobs depend on it.
* **deploy-staging**: on `main`/`develop` pushes, or a manual staging run. Injects the staging KV/D1 IDs and `GOOGLE_APPLICATION_CREDENTIALS_JSON`, then `wrangler deploy --env staging`.
* **deploy-production**: on `release/*` pushes, or a manual production run. Same steps against the production environment.

### 7. Website Deployment (`deploy-website.yml`)

Triggered on: `push` to `main` with changes in `website/`, or manual `workflow_dispatch`.

**Jobs:**

* **Deploy**: Deploys the static landing page to GitHub Pages.

### 8. Code Quality (`sonarqube.yml`) — paused

Triggered on: manual `workflow_dispatch` only. Automatic runs are disabled because the SonarQube Gradle plugin 7.2.x is incompatible with AGP 9.x (`Extension of type 'AppExtension' does not exist`); see the comment at the top of the workflow.

## Secrets & Variables

| Name | Used by | Description |
|------|---------|-------------|
| `FIREBASE_GOOGLE_SERVICES_JSON_DEBUG` | CI, Coverage, Snyk, SonarQube | Base64 debug `google-services.json` |
| `FIREBASE_GOOGLE_SERVICES_JSON_PROD` | Release | Base64 release `google-services.json` |
| `CLOUDFLARE_WORKER_ENDPOINT_STAGING` | CI, Snyk, SonarQube | Staging notification relay endpoint baked into debug builds |
| `ENCODED_KEYSTORE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` | Release | Release signing keystore (base64) and credentials |
| `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT`, `SENTRY_DSN` | Release | Sentry release creation and crash reporting |
| `CODECOV_TOKEN` | Coverage | Codecov upload |
| `SNYK_TOKEN` | Snyk | Snyk authentication |
| `GITGUARDIAN_API_KEY` | GitGuardian | GitGuardian authentication |
| `SONAR_TOKEN` | SonarQube | SonarCloud authentication |
| `CLOUDFLARE_ACCOUNT_ID` | Pro Backend | Cloudflare account |
| `CLOUDFLARE_API_TOKEN_STAGING`, `CLOUDFLARE_API_TOKEN_PROD` | Pro Backend | Cloudflare API tokens per environment |
| `CLOUDFLARE_UNDERSEERR_PRO_KV_ID_STAGING`, `..._KV_ID_PROD` | Pro Backend | KV namespace IDs injected into `wrangler.jsonc` |
| `CLOUDFLARE_UNDERSEERR_PRO_D1_ID_STAGING`, `..._D1_ID_PROD` | Pro Backend | D1 database IDs injected into `wrangler.jsonc` |
| `GOOGLE_APPLICATION_CREDENTIALS_JSON_STAGING`, `..._PROD` | Pro Backend | Google service account for each environment |

---
_Note: We do not maintain an automated deployment for the community relay (`notification-relay/`) or for `functions/`; both are intended for manual deployment._
