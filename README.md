# AuroinBot

## العربية

ملخّص
AuroinBot هو بوت مبني بـ Node.js (ملف الدخول: `index.js`) مخصص لأتمتة التفاعل داخل منصات المحادثة (مثل Discord أو Telegram) أو لأي غرض آخر يطبّق في الكود الموجود. يحتوي المستودع على إعدادات عبر `config.json` وتعتمد طريقة التشغيل على تعديل هذا الملف أو استخدام متغيرات بيئة.

ماذا يفعل المشروع؟
- يشغّل عملية البوت من `index.js`.
- يقرأ الإعدادات من `config.json`.
- يدير تفاعلات/أحداث الدردشة (التفاصيل الفعلية موجودة في الكود داخل `index.js`).

المتطلبات
- Node.js v14 أو أحدث
- npm

التثبيت (محلي)
1. استنساخ المستودع:
   git clone https://github.com/makari5/AuroinBot.git
2. ادخل المجلد:
   cd AuroinBot
3. تثبيت الحزم:
   npm install
4. إعداد الإعدادات:
   - افتح `config.json` وأدخل المفاتيح/التوكنات المطلوبة أو استخدم متغيرات بيئة.
   - تأكد أن ملفات مفاتيحك غير مُضافة إلى الريبو (.gitignore).

تشغيل
- لتشغيل محلي:
  node index.js

التهيئة والأمان
- لا تلتزم أي مفاتيح (API tokens) في المستودع العام.
- استخدم `.env` أو متغيرات بيئة لحفظ الأسرار.

المساهمة
- افتح Issues للأخطاء أو للميزات.
- أرسل Pull Requests مع وصف واضح للتغييرات.

ملف الترخيص
- أضف ملف LICENSE في الريبو (مثلاً MIT) أو حدّد نوع الترخيص هنا.

## English

Overview
AuroinBot is a Node.js chat bot (entry: `index.js`). It automates chat interactions and reads configuration from `config.json`. Adapt integration details depending on the implemented platform (Discord, Telegram, etc.).

What it does
- Runs the bot using `index.js`.
- Loads settings from `config.json`.
- Handles chat events (see code for specifics).

Requirements
- Node.js v14+
- npm

Install (local)
1. Clone:
   git clone https://github.com/makari5/AuroinBot.git
2. cd AuroinBot
3. Install deps:
   npm install
4. Configure:
   - Edit `config.json` or use environment variables for tokens.

Run
- node index.js

Security
- Do not commit secrets to this repository.
- Use .env or environment variables for credentials.

Contributing
- Open issues for bugs/feature requests.
- Submit PRs with clear descriptions and tests if applicable.

License
- Add LICENSE file (e.g., MIT) or state license here.
