# Setting Up Push Notifications

Underseerr supports native push notifications for Android. To enable this functionality without relying on a central server managed by the app developers, you can deploy your own lightweight notification backend.

This "Bring Your Own Backend" approach allows you to:

- Be in full control of your data.
- Utilize generous free tiers from cloud providers (often $0/month).
- Avoid relying on a 3rd party subscription service.

We recommend **Cloudflare Workers** as the easiest and most cost-effective method.

## 🚀 Two Versions Available

### 1. Hosted Relay (Underseerr Pro)

Located in `/pro-backend`. This includes features like subscription gating, D1 database support, and automated GitHub deployment via `.github/workflows/deploy-pro-backend.yml`.

### 2. Self-Hosted Relay (Community)

Located in `/notification-relay`. A lightweight version for individual users. Deployment is **manual** and does not use GitHub Actions by default.

## 🛠 Self-Hosting the Community Relay

Cloudflare Workers allow you to host the notification bridge for free (up to 100,000 requests/day).

### Prerequisites

1. **Cloudflare Account**: [Sign up here](https://dash.cloudflare.com/sign-up).
2. **Firebase Project**: You need a Firebase project to use Google's Cloud Messaging (FCM) service.
3. **Wrangler CLI**: Install via `npm install -g wrangler`.

### Step 1: Get Firebase Service Account

1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Select your project.
3. Go to **Project Settings -> Service accounts**.
4. Click **Generate new private key** and save the JSON file.

### Step 2: Prepare the Relay

1. Navigate to the `notification-relay` folder:

    ```bash
    cd notification-relay
    ```

2. Install dependencies:

    ```bash
    npm install
    ```

3. Update `wrangler.jsonc` with your specific configuration if needed.

### Step 3: Deploy

1. Login to Cloudflare:

    ```bash
    npx wrangler login
    ```

2. Deploy:

    ```bash
    npx wrangler deploy
    ```

3. **Set the Secret (Crucial):**

    ```bash
    npx wrangler secret put GOOGLE_APPLICATION_CREDENTIALS_JSON
    ```

    Paste the JSON content from your service account file when prompted.

### Step 4: Configure the App

1. Note your worker URL (e.g., `https://underseerr-notifications.your-name.workers.dev`).
2. Open **Underseerr** -> **Settings -> Notification Server**.
3. Enter your URL and tap **Save**.
4. (Optional) Generate a **Webhook Secret** in the app and add the `X-Underseerr-Secret` header in Overseerr Web Settings for extra security.
