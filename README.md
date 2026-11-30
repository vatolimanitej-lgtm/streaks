# Streaks – daily streak counter (Android APK)

1. Create a new GitHub repo and upload everything in this folder (keep the .github folder).
2. Open the repo's Actions tab → "Build APK" runs automatically (or click Run workflow).
3. When it finishes (about 5 min), open the run and download the `streaks-apk` artifact. Unzip it to get app-debug.apk.
4. Copy the APK to your phone, tap it, and allow "Install unknown apps" if asked.

Build locally instead: npm install && npx cap add android && npx cap sync android && npx cap open android (Android Studio → Build → Build APK).
