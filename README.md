# R10 Diamond Launch — Android APK Project

## Option 1: Build the APK automatically on GitHub (No Android Studio needed) - Currently Bluetooth Not Working in APK 
1. Create a new repository on GitHub and upload all files from this folder (including `.github/workflows/build-apk.yml`).
2. Open the **Actions** tab on GitHub and wait ~2 minutes for **Build Android Debug APK** to finish.
3. Download the `r10-diamond-launch-debug-apk` artifact, unzip `app-debug.apk`, and install it on your Android phone (enable *Install unknown apps* if prompted).

## Option 2: Build locally with Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Then click **Build > Build Bundle(s) / APK(s) > Build APK(s)** in Android Studio.

## Option 3: Instant Android Install with Live Web Bluetooth (Recommended for Garmin R10)
Because Android's built-in `WebView` does not expose `navigator.bluetooth`, the fastest way to get full-screen app behavior **plus** direct Web Bluetooth pairing to the Garmin Approach R10 is to host the `www/` folder on GitHub Pages, Netlify, or Vercel (HTTPS) and open it in **Chrome for Android**, then tap **Menu (⋮) → Install app / Add to Home screen**.
If you build a standalone Capacitor APK and want native BLE inside the WebView, swap `navigator.bluetooth` calls in `www/index.html` to use the included `@capacitor-community/bluetooth-le` plugin (`BleClient.requestDevice` / `BleClient.startNotifications` on service `6a4e2800-667b-11e3-949a-0800200c9a66`).
