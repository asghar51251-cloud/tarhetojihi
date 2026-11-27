# ساخت APK

## روش ۱: بدون نصب چیزی (GitHub Actions)
1. یک مخزن (repository) جدید در github.com بسازید و کل این پوشه را در آن آپلود کنید.
2. تب Actions ← Build Android APK ← Run workflow.
3. بعد از ~۵ دقیقه، فایل `app-debug-apk` را از بخش Artifacts دانلود کنید (داخلش app-debug.apk است).

## روش ۲: روی کامپیوتر خودتان
نیازمند: Node 18+، JDK 17، Android Studio (یا Android SDK)
```
npm install
npm run build
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug      # ویندوز: gradlew.bat assembleDebug
```
خروجی: `android/app/build/outputs/apk/debug/app-debug.apk`
