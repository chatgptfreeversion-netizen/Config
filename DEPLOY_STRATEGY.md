# 📄 سند راهبردی استقرار و ساخت کانفیگ (NetBox Project)

> **هشدار:** این سند مخصوص ساخت کانفیگ‌های VLESS با هسته‌ی FoxCloud است. تمام مراحل باید مو‌به‌مو اجرا شوند.

---

## 🛠️ مرحله ۱: پیش‌نیازهای حیاتی (قبل از شروع)

قبل از دست زدن به کد، این دو قلم جنس باید آماده باشد:

### ۱. شکار آی‌پی تمیز (Clean IP)
باید آی‌پی‌های تمیز کلودفلر را جداگانه اسکن کرده باشید.
- **فرمت:** `IP:Port`
- **مثال:** `104.16.245.107:443`

### ۲. تولید UUID جدید و معتبر
برای هر شخص (یا هر پروژه جدید)، باید یک UUID جدید بسازید تا ترافیک‌ها تداخل نکنند و امنیت حفظ شود.
برای اینکه خطا نگیرید، **حتماً** از دستور زیر در ترمینال VS Code (پاورشل) استفاده کنید تا یک کد استاندارد به شما بدهد:

```powershell
[guid]::NewGuid()
خروجی این دستور (مثلاً a1b2c3d4-...) را کپی کنید.

👤 مرحله ۲: تعیین هویت (اکانت کلودفلر)
آیا می‌خواهید روی اکانت خودتان بسازید یا اکانت دوستتان؟

حالت الف) اگر روی اکانت جدید (دوستتان) است:

ابتدا از اکانت فعلی خارج شوید:

PowerShell
npx wrangler logout
وارد اکانت جدید شوید (مرورگر باز می‌شود، با ایمیل دوستتان تایید کنید):

PowerShell
npx wrangler login
حالت ب) اگر روی اکانت خودتان است:

نیازی به لاگین مجدد نیست (مگر اینکه قبلاً خارج شده باشید).

⚙️ مرحله ۳: تنظیمات هسته (Configuration)
فایل wrangler.toml را در VS Code باز کنید و فقط بخش [vars] را ویرایش کنید.

الگوی دقیق:

Ini, TOML
# ... خطوط بالا دست نخورند ...

[vars]
# UUID جدیدی که در مرحله ۱ تولید کردید را اینجا بگذارید
UUID = "اینجا-کد-جدید-را-پیست-کنید"

# آی‌پی‌های تمیزی که شکار کردید را اینجا بگذارید (با ویرگول جدا شوند)
PROXY_IP = "IP1:443,IP2:443"
نکته حیاتی: به هیچ وجه ساختار کوتیشن‌ها ("") و ویرگول‌ها را تغییر ندهید.

🚀 مرحله ۴: پرتاب به فضا (Deploy)
در ترمینال، دستور زیر را اجرا کنید تا ورکر روی شبکه کلودفلر سوار شود:

PowerShell
npm run deploy
پس از اتمام موفقیت‌آمیز:

ترمینال یک آدرس به شما می‌دهد.

مثال: https://foxcloud.username.workers.dev

بخش foxcloud.username.workers.dev را کپی کنید. این همان Address Domain یا SNI شماست.

📦 مرحله ۵: ساخت کانفیگ نهایی (NetBoxConfig)
حالا باید لینک VLESS را به صورت دستی و دقیق طبق فرمول زیر بسازید و برای کلاینت بفرستید.

اجزای تشکیل دهنده:
UUID: همان کدی که در wrangler.toml گذاشتید.

CleanIP: یکی از آی‌پی‌های تمیز (مثلاً 104.16.245.107).

AddressDomain: آدرسی که در مرحله ۴ از ترمینال گرفتید (بدون https://).

Name: نام کانفیگ باید NetBoxConfig باشد.

📐 الگوی طلایی ساخت کانفیگ (VLESS URL):
Plaintext
vless://{UUID}@{CleanIP}:443?encryption=none&security=tls&sni={AddressDomain}&fp=chrome&type=ws&host={AddressDomain}&path=%2F%3Fed%3D2048#{Name}
📝 مثال عملی (برای کپی و جایگذاری):
فرض کنید:

UUID: 9226509a-1275-4340-9512-325091763191

CleanIP: 104.16.245.107

AddressDomain: foxcloud.alefgembusiness.workers.dev

Name: NetBoxConfig

لینک نهایی:

Plaintext
vless://9226509a-1275-4340-9512-325091763191@104.16.245.107:443?encryption=none&security=tls&sni=foxcloud.alefgembusiness.workers.dev&fp=chrome&type=ws&host=foxcloud.alefgembusiness.workers.dev&path=%2F%3Fed%3D2048#NetBoxConfig
✅ چک‌لیست نهایی
[ ] آیا npx wrangler login با ایمیل درست انجام شد؟

[ ] آیا UUID در فایل کانفیگ و لینک نهایی یکسان است؟

[ ] آیا AddressDomain در لینک نهایی (قسمت SNI و Host) دقیقاً همان چیزی است که ترمینال داد؟

[ ] آیا نام کانفیگ NetBoxConfig است؟

پایان عملیات.

ورکری که قبلا ساختم و کار می کرد این هست : 
برای نمونه که بدونی قرار هست چی بسازیم : 
vless://08dad8a6-8a6c-4424-9d63-62f3a9bf7f4f@104.16.245.107:443?encryption=none&security=tls&sni=foxcloud.alefgembusiness.workers.dev&fp=chrome&type=ws&host=foxcloud.alefgembusiness.workers.dev&path=%2F%3Fed%3D2048#FoxCloud-Official