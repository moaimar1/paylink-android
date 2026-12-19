# PayLink USSD Demo - Android app (Capacitor)
Web app lives in `www/`. Build the APK either way:
1. GitHub: push this folder to a repo -> Actions tab -> "Build Android APK" -> download artifact `PayLink-debug-apk` (unzip, install app-debug.apk).
2. Android Studio: `npm install && npx cap sync android && npx cap open android`, then Build > Build APK(s).
After editing `www/index.html` run `npx cap sync android` again.
