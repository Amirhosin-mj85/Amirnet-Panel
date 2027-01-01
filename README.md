# 🌐 پنل امیرنت — Amirnet Panel

پنل شخصی و کامل مدیریت اشتراک و کانفیگ، روی **Cloudflare Workers + D1**؛
بدون سرور و بدون هزینه‌ی میزبانی جدا. ساخته‌شده برای **امیرحسین محمدجانی**.

A personal, serverless proxy subscription panel running entirely on
Cloudflare Workers and D1 — no VPS needed.

## ✨ امکانات

- 🔐 ورود مدیر با رمز (Secret کلودفلر) و نشست امن
- 👥 مدیریت کاربر: ساخت، ویرایش، حذف، فعال/غیرفعال، ریست مصرف
- 📊 محدودیت حجم (گیگابایت) و مدت (روز) برای هر کاربر، با فعال‌سازی از اولین اتصال
- 🔗 لینک اشتراک (Subscription) برای Hiddify، v2rayNG، Streisand و…
- ⚡️ کانفیگ **VLESS** و **Trojan** روی WebSocket + TLS
- 🧑‍💻 صفحه وضعیت اختصاصی هر کاربر با QR و لینک اشتراک
- 🌍 آی‌پی تمیز کلودفلر، SNI سفارشی و Fingerprint مرورگر
- 💾 پشتیبان‌گیری و بازیابی JSON از همه کاربران و تنظیمات
- 📱 رابط فارسی، راست‌چین، تیره و سازگار با موبایل

## 🚀 راه‌اندازی روی کلودفلر

### روش ۱: دکمه استقرار

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Amirhosin-mj85/Amirnet-Panel)

بعد از استقرار، در داشبورد کلودفلر این دو کار را انجام دهید:

1. یک دیتابیس **D1** بسازید و آن را با نام بایندینگ `DB` به ورکر وصل کنید
   (Workers & Pages ← ورکر شما ← Settings ← Bindings ← Add ← D1 database).
2. متغیر `ADMIN_PASSWORD` را به‌صورت **Secret** اضافه کنید
   (Settings ← Variables and Secrets) و رمز دلخواه پنل را بگذارید.

سپس آدرس ورکر (`https://amirnet-panel.<your-subdomain>.workers.dev`) را باز کنید،
با رمز مدیر وارد شوید و کاربر بسازید. جدول‌های دیتابیس خودکار ساخته می‌شوند.

### روش ۲: با Wrangler

```bash
git clone https://github.com/Amirhosin-mj85/Amirnet-Panel.git
cd Amirnet-Panel
npm install
npx wrangler login
npx wrangler d1 create amirnet-db        # database_id چاپ‌شده را در wrangler.toml بگذارید
npx wrangler secret put ADMIN_PASSWORD   # رمز مدیر پنل
npm run deploy
```

## 🧭 استفاده

1. وارد پنل شوید و «کاربر جدید» بسازید؛ حجم و مدت را مشخص کنید.
2. «کپی اشتراک» را بزنید و لینک را در برنامه‌ی کاربر وارد کنید.
3. لینک «وضعیت» را به خود کاربر بدهید تا مصرف و اعتبارش را ببیند.
4. در «تنظیمات» می‌توانید آی‌پی‌های تمیز کلودفلر، SNI و Fingerprint را عوض کنید؛
   کانفیگ‌های اشتراک خودکار به‌روز می‌شوند.

## 🗂 ساختار پروژه

```
Amirnet-Panel/
├── src/worker.js    # کل پنل: رابط کاربری، API، اشتراک و هسته پروکسی
├── schema.sql       # ساختار دیتابیس D1
├── wrangler.toml    # تنظیمات استقرار کلودفلر
└── package.json
```

## ⚠️ نکته

این پروژه برای استفاده شخصی ساخته شده است. از آن مطابق قوانین محل زندگی‌تان
و شرایط استفاده‌ی کلودفلر و گیت‌هاب استفاده کنید.

## 📄 مجوز

MIT — © Amirhosin Mohammadjani
