# 🚀 Unified Tunnel Master — تحریم‌گذرِ سرور + خروج ترافیک کاربران VPN از خارج

گاهی سرورهای داخل ایران برای دسترسی به منابع کلیدی توسعه و زیرساخت، با محدودیت‌هایی مثل **تحریم، فیلترینگ، اختلال DNS/Route، و نرخ خطای بالا** روبه‌رو می‌شن. این پروژه یک راهکار **ساده، پایدار و Server-Friendly** ارائه می‌ده:

✅ **Route-All برای خودِ سرور** (تمام ترافیک سرور ایران از خارج عبور می‌کند)  
✅ **VPN-User Delivery (اختیاری)** (ترافیک کاربران VPN هم می‌تواند از خارج خارج شود)  
✅ **Anti-Lockout** (SSH و پورت‌های VPN مستقیم می‌مانند تا قفل نشوید)  
✅ پشتیبانی سیستم‌عامل‌ها: **Ubuntu 18.04 → 24.04** + **RHEL 8/9** + **AlmaLinux 8/9**  
✅ فایروال Native و پایدار: **UFW** روی اوبونتو و **firewalld** روی RHEL/Alma  
✅ منوی **Status & Connectivity Check** برای نمایش زیبا و واضح اتصال ✅/❌

---

## 🎯 این پروژه چه مشکلی را حل می‌کند؟

### 1) تحریم‌گذرِ سرور ایران (Server Egress via Outside)
وقتی این اسکریپت روی سرور ایران فعال شود، دسترسی سرور به سرویس‌ها و ریپازیتوری‌های مهم (که گاهی در ایران مشکل دارند) پایدارتر می‌شود، مثل:
- :contentReference[oaicite:0]{index=0} (web, API, raw)
- :contentReference[oaicite:1]{index=1} (registries & downloads)
- :contentReference[oaicite:2]{index=2} و :contentReference[oaicite:3]{index=3}
- میرورهای سیستم‌عامل و منابع DevOps و Cloud
- و همچنین تست دسترسی به پلتفرم‌های عمومی مثل :contentReference[oaicite:4]{index=4} و :contentReference[oaicite:5]{index=5} (برای بررسی وضعیت فیلتر/مسیر)

### 2) خروج ترافیک کاربران VPN از خارج (اختیاری)
اگر روی سرور ایران یک VPN Server دارید (مثل ocserv / WireGuard / OpenVPN / …)، اسکریپت می‌تواند به شکل انتخابی:
- ✅ فقط **خروجی خود سرور** را از خارج ببرد  
یا  
- ✅ علاوه بر سرور، **ترافیک اینترنت کاربران VPN** را هم از خارج خارج کند

> این اسکریپت VPN نصب نمی‌کند؛ فقط Routing/NAT/Tunnel را برای سناریوهای VPN آماده می‌کند.

---

## 🧠 ایده‌ی کلی چگونه کار می‌کند؟

این پروژه یک **SSH Tunnel از نوع TUN** بین دو سرور ایجاد می‌کند:
- یک سرور **IRAN** (داخل)
- یک سرور **REMOTE** (خارج)

سپس:
- در سمت IRAN، با **Policy Routing** همه چیز را به داخل تونل می‌فرستد (Route-All).
- در سمت REMOTE، با **NAT** ترافیک تونل را به اینترنت تبدیل می‌کند.
- برای جلوگیری از قطع دسترسی، SSH و پورت‌های VPN با **Mark/Rule** مستقیم نگه داشته می‌شوند (Anti-Lockout).
- سرویس **systemd** اتصال را پایدار نگه می‌دارد و در صورت قطعی، خودکار reconnect می‌کند.

---

## ✨ ویژگی‌ها

- 🔥 Route-All واقعی برای سرور ایران (apt, docker pull, curl, …)
- 🧯 Anti-Lockout برای SSH و پورت‌های VPN
- 🧱 NAT پایدار و Native:
  - Ubuntu: UFW + before.rules (Persistent)
  - RHEL/Alma: firewalld permanent direct rules
- 🧭 منوی مدیریتی با گزینه‌های Install / Setup / Restart / Status / Cleanup
- ✅ Status & Connectivity Check با نمایش زیبا و واضح اتصال (✔ / ✖)
- ⚙️ بهینه‌سازی SSH:
  - `Compression=no`
  - `Ciphers=chacha20-poly1305@openssh.com,aes128-gcm@openssh.com`
  - `IPQoS=throughput`

---

## ✅ پیش‌نیازها

- دو سرور لینوکسی:
  - 1) IRAN Server (داخل)
  - 2) REMOTE Server (خارج با اینترنت آزاد)
- دسترسی `root` یا `sudo`
- باز بودن SSH روی REMOTE (پورت 22 یا پورت سفارشی شما)
- فایروال:
  - Ubuntu: `ufw`
  - RHEL/Alma: `firewalld`

---

## ⚡ نصب و استفاده (خیلی ساده)

### 1) روی سرور REMOTE (خارج)
```bash
chmod +x tunnel_master_universal_v23_en.sh
sudo ./tunnel_master_universal_v23_en.sh
