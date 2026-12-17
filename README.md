# Bailgada Champion 3D - Android APK Project

This wraps your **Bailgada Sharyat** HTML5/Three.js game into a native Android WebView APK (`com.bailgada.sharyat`).

## Project Structure
- `app/src/main/assets/www/index.html` — Your Bailgada Champion 3D HTML game
- `app/src/main/java/com/bailgada/sharyat/MainActivity.java` — Fullscreen landscape WebView with hardware acceleration (for 3D WebGL), `localStorage` persistence, audio playback, and alert/confirm support
- `app/src/main/AndroidManifest.xml` — Permissions (`INTERNET` for Tailwind/Three.js/Google Fonts CDNs) and landscape orientation
- `.github/workflows/build-apk.yml` — Automated GitHub Actions workflow to compile `app-debug.apk` in the cloud

## Option 1: Build the APK in the Cloud (No Android Studio needed)
1. Push this folder to a GitHub repository.
2. Open the **Actions** tab on GitHub and run **Build Bailgada Sharyat APK** (or it runs automatically on push).
3. Download the **`Bailgada-Sharyat-debug-apk`** artifact containing `app-debug.apk` and install it on your Android phone.

## Option 2: Build Locally with Android Studio
1. Open `C:\Users\dell\.gemini\antigravity\scratch\bailgada-sharyat` in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
4. Find your APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Notes on Offline & Multiplayer
- **Offline / Solo Mode:** User login, coins, feed level, bull breed, and location save locally on the phone via `localStorage` (`domStorageEnabled`).
- **CDN Assets:** The HTML currently loads Tailwind CSS, Three.js (`r128`), and Google Fonts from online CDNs, so the phone needs internet access the first time or while playing unless those libraries are bundled locally inside `app/src/main/assets/www/`.
- **Multiplayer (`node server.js`):** Relative `/api/...` calls won't connect when loaded from `file:///android_asset/` unless `Auth` points to a hosted server URL (e.g., `https://your-server.com`).
