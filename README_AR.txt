Kanoon Digital Menu - Instagram URL correction

تم تصحيح رابط إنستغرام فقط من:
https://www.instagram.com/kanoorestaurant.ps/
إلى:
https://www.instagram.com/kanoonrestaurant.ps/

الملف المعدل الوحيد: app/data/restaurant.ts

التركيب:
1. فك الضغط.
2. انسخ مجلد app إلى جذر مشروع kanoonburger.github.io واختر Replace.
3. افحص رابط إنستغرام محليًا.
4. من PowerShell داخل مجلد المشروع:
   $env:GITHUB_PAGES="true"; npm run build:pages
5. بعد نجاح الفحص ارفع عبر VS Code Source Control -> Commit -> Sync Changes.

Commit: Fix Kanoon Instagram profile URL

لم نعدّل الأصناف أو الأسعار أو الصور أو بقية روابط التواصل.
