# Troubleshooting

Common issues and how to resolve them.

## 🛠 Build Issues

### "File google-services.json is missing"

**Fix**: You must provide your own Firebase configuration. Place the `google-services.json` file in `androidApp/src/debug/` and `androidApp/src/release/`.

### "JDK version mismatch"

**Fix**: Ensure you are using JDK 24. We recommend using `sdk use java 24-tem` (or your preferred distribution).

## 📡 Connectivity Issues

### "Can't connect to Overseerr"

1. Check if your Overseerr instance is accessible via browser on the same network.
2. Ensure you use the full URL including scheme (e.g., `https://`).
3. If using Docker, ensure you use your machine's **Local IP**, not `localhost`.

### "Notifications not arriving"

1. Verify the **Webhook Secret** matches between the app and Overseerr.
2. Check the relay logs: `npx wrangler tail` in the relay directory.
3. Ensure your device has "Notifications" permission granted.

## 📱 Runtime Issues

### App Crashes on Launch

**Fix**: Check Logcat in Android Studio for errors. Common causes include missing Firebase configuration or incompatible Android versions (Min SDK is 26).
