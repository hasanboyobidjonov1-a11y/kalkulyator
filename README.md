# Kalkulyator (Android APK)

HTML kalkulyator WebView ichiga oʻralgan oddiy Android ilova. APK GitHub Actions orqali avtomatik yigʻiladi.

## APK olish

1. GitHubʻda yangi repozitoriy oching (masalan, `kalkulyator-apk`).
2. Shu papkadagi hamma fayllarni (`.github` papkasi bilan) repozitoriyga yuklang:

   ```
   git init
   git add .
   git commit -m "Kalkulyator"
   git branch -M main
   git remote add origin https://github.com/FOYDALANUVCHI/kalkulyator-apk.git
   git push -u origin main
   ```

3. Repozitoriyda **Actions** boʻlimiga oʻting. **Build APK** jarayoni avtomatik boshlanadi (yoki **Run workflow** tugmasini bosing).
4. Jarayon tugagach, ochilgan sahifaning pastidagi **Artifacts** boʻlimidan `kalkulyator-apk` faylini yuklab oling, zip ichidan `app-debug.apk` chiqadi.
5. Telefonga koʻchirib, oʻrnating (kerak boʻlsa, "nomaʼlum manbalardan oʻrnatish"ga ruxsat bering).

## Kalkulyatorni oʻzgartirish

Dastur kodi: `app/src/main/assets/index.html`. Uni tahrirlab push qilsangiz, yangi APK yigʻiladi.

## Eslatma

Bu debug APK: telefonga oʻrnatish uchun yetarli. Google Play uchun imzolangan release (AAB) kerak boʻladi.
