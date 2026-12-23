# 🗺️ LeadRadar LITE — Free Local Business Scraper for n8n (Zero Paid APIs)

[![n8n](https://img.shields.io/badge/n8n-v1.60%2B%20%7C%20v2.x-FF6D5A?style=flat-square)](https://n8n.io)
[![Zero API Cost](https://img.shields.io/badge/Scraping%20API%20Cost-%240%2Fmonth-22c55e?style=flat-square)](#)
[![USDT Auto-Delivery](https://img.shields.io/badge/Pro%20Version-USDT%20Instant%20Delivery-26A17B?style=flat-square)](#-upgrade-to-leadradar-pro-v10)

> 🇪🇸 **Español**: Extrae negocios locales de cualquier ciudad en n8n sin Google Maps API ni Apify.  
> 🇷🇺 **Русский**: Бесплатный парсер локального бизнеса для n8n без Google Maps API и Apify.  
> 🇬🇧 **English**: Scrape local businesses in any city inside n8n with $0 paid scraping APIs and export directly to Excel (`.xlsx`).

---

## ⚡ What's Included in This Free LITE Version

- `LeadRadar_Lite_Free.json` — Ready-to-import n8n workflow
- Uses 100% free **OpenStreetMap Nominatim + Overpass API**
- Extracts basic business list (Name, Category, Phone, Website, OSM Email, Google Maps link)
- Exports directly to `.xlsx` Excel file

### Quick Import
1. Download `LeadRadar_Lite_Free.json`.
2. Open n8n → `...` → **Import from File**.
3. Edit `01_Config_Lite` (`city`, `radius_meters`, `category`) and click **Execute workflow**.

---

## 🔥 Upgrade to LeadRadar PRO v1.0 (Production-Ready Edition)

OpenStreetMap tags alone miss **70%+ of real business emails and social links**.  
**LeadRadar PRO v1.0** automates the entire B2B prospecting pipeline from start to finish:

| Feature | 🆓 LITE (Free) | 🚀 PRO v1.0 ($19 USDT) |
| :--- | :---: | :---: |
| Zero Paid Scraping APIs (OSM + Overpass) | ✅ (1 category, max 20) | ✅ (Multi-category, up to 200/run + dedup) |
| **Automatic Website Crawler** (Homepage + `/contact` / `/contacto` / `/kontakty`) | ❌ | ✅ |
| **Clean Email Extractor** (filters `.png`, `wix`, `sentry` junk) | ❌ | ✅ |
| **WhatsApp, Telegram, Instagram & Facebook Extractor** | ❌ | ✅ |
| **Lead Scoring (0–100) + `NO_WEBSITE_HOT_WEBDEV_LEAD` Detector** | ❌ | ✅ |
| **AI Cold Email + WhatsApp/TG Pitch Generator** (OpenRouter / DeepSeek / Groq / **Local Ollama**) | ❌ | ✅ |
| **Google Maps + Yandex Maps Links** | Google only | ✅ Both |
| **1-Click Docker & Zero-Docker Launch Kit** + Full ES & RU Manuals | ❌ | ✅ |

### 👉 Get LeadRadar PRO v1.0 (Instant 24/7 Auto-Delivery)
- 🇪🇸 **Comprar con USDT (TRC20) — Entrega Automática 24/7**: https://leadradar-store.onrender.com/?lang=es
- 🇷🇺 **Купить за USDT (TRC20) — Моментальная автовыдача 24/7**: https://leadradar-store.onrender.com/?lang=ru

---

## 📺 Watch Full Demo Tutorial
- 🇪🇸 Tutorial YouTube (Español): https://youtu.be/8fRoxsE5eDc
- 🇷🇺 Видео-разбор YouTube (Русский): https://youtu.be/T0Z7hdmegxg

---

## 📣 Free Templates & Updates (Telegram)
- 🇷🇺 **Новые бесплатные шаблоны n8n, Ollama и разборы (Telegram)**: https://t.me/n8n_autoflow_ru
