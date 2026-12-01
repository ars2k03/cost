# ChakriAI — Production Architecture & Cost Breakdown

> **Exchange Rate:** `1 USD = ৳130 BDT`

---

## 1. Service & Latest Pricing Overview

| ক্যাটাগরি | লেটেস্ট সার্ভিস / মডেল | ফ্রি টিয়ার / যা থাকছে | সঠিক খরচ (USD & BDT) |
| :--- | :--- | :--- | :--- |
| **VPS (৬টি অ্যাপ + Redis + Coolify)** | **Contabo `Cloud VPS 6`** | 6 vCPU, 12 GB RAM, 200GB SSD / 100GB NVMe, Unlimited Traffic, No Setup Fee | • **বেস (EU):** 1-mo `$9.00/মাস` (`$7.20/মাস` ২৪-মাসে)<br>• **Singapore:** *Out of stock* *(India +`$4.60` = **`$13.60/মাস`** বা প্রায় **৳১,৭৬৮**; অথবা Vultr Singapore 8GB = **`$40.00/মাস`** বা **৳৫,২০০**)* |
| **Database + File Storage** | **Supabase Pro** *(Singapore)* | 8 GB DB + **100 GB Storage** + 250 GB Egress + 250 GB Cached Egress + `$10` Compute credit | **`$25.00 / মাস`** *(প্রায় **৳৩,২৫০**)* *(অতিরিক্ত DB `$0.125/GB`, Storage `$0.0213/GB`)* |
| **Email** | **Resend** | • **Free:** ৩,০০০ ইমেইল/মাস (১০০/দিন)<br>• **Pro:** ৫০,০০০ ইমেইল/মাস (দৈনিক লিমিট নেই) | • **Free:** **`$0`**<br>• **Pro:** **`$20.00 / মাস`** *(প্রায় **৳২,৬০০**; ওভারেজ `$0.90/1k`)* |
| **LLM & Vision** | **Gemini 4 Hydrogen** | AI Studio / Vertex AI (Context Caching Read: `$0.075 / 1M`) | • **Input:** **`$1.50 / 1M` টোকেন** *(Regional: `$1.65`)*<br>• **Output:** **`$7.50 / 1M` টোকেন**<br>• *(১ মিনিট ইন্টারভিউয়ে প্রায় `$0.0041` বা প্রায় **৳০.৫৩**)* |
| **Voice STT (Latest)** | **Google Cloud STT v2 (`Chirp 3`)** | V2-তে ফ্রি টিয়ার নেই *(V1-এ ০–৬০ মিনিট ফ্রি)* | • **Standard / লাইভ:** **`$0.016 / মিনিট`** *(প্রায় **৳২.০৮/মিনিট**)*<br>• **Batch:** **`$0.003 / মিনিট`** |
| **Voice TTS (Latest)** | **Gemini 3.8 Flash TTS** *(অথবা Cloud TTS `Chirp 3: HD`)* | • **Gemini 3.8 Flash TTS:** ফ্রি টিয়ার নেই (`25 tokens = 1s`)<br>• **Chirp 3: HD:** ০–১M অক্ষর/মাস ফ্রি | • **Gemini 3.8 Flash TTS:** `$1.00/1M` text in, **`$18.00/1M` audio out** = **`$0.027 / মিনিট`** *(প্রায় **৳৩.৫১/মিনিট**)*<br>• **Chirp 3: HD:** **`$30.00 / 1M অক্ষর`** *(প্রায় `$0.027/মিনিট` বা প্রায় **৳৩.৫১**)* |
| **Web Search** | **Gemini `google_search` Grounding** | **৫,০০০ কোয়েরি/মাস ফ্রি** (Gemini 3+ মডেলে) | **`$14.00 / ১,০০০ কোয়েরি`** *(প্রায় **৳১,৮২০**)* |
| **Maps & Location** | **Google Maps Platform** | • **Essentials:** ১০,০০০ কল/SKU/মাস ফ্রি<br>• **Pro:** ৫,০০০ কল/SKU/মাস ফ্রি | • **Geocoding:** `$5.00 / 1k` • **Autocomplete:** `$2.80 / 1k`<br>• **Details Pro:** `$17.00 / 1k` • **Search Pro:** `$32.00 / 1k` |
| **SMS OTP** | **বাংলাদেশি SMS গেটওয়ে** *(BulkSMSBD / AlphaSMS / SSLWireless)* | নেই (প্রিপেইড প্যাকেজ; Masking একবার ~৳৫০০ সেটআপ ফি) | • **Masking (ব্র্যান্ড নাম):** **৳০.৪৮ – ৳০.৬৪ / SMS** |

---

## 2. Monthly Production Cost Estimate (100 Active Users)

### 2.1 Fixed Base Cost (Monthly)

| Item | Service / Plan | Cost (USD) | Cost (BDT) |
| :--- | :--- | :--- | :--- |
| **VPS (6 Apps + Redis + Coolify)** | Contabo `Cloud VPS 6` (India) | ~$13.60 – $15.00 | ~৳1,768 – ৳1,950 |
| **Database + File Storage** | Supabase Pro (8 GB DB, 100 GB Storage) | $25.00 | ৳3,250 |
| **Buffer / Miscellaneous** | Add-ons / Tax / Currency Buffer | ~$5.00 – $6.40 | ~৳650 – ৳832 |
| **Subtotal (Without Resend Pro)** | Resend Free (3,000 emails/mo) | **$45.00** | **৳5,850** |
| **Email (Optional Pro)** | Resend Pro (50,000 emails/mo) | +$20.00 | +৳2,600 |
| **Subtotal (With Resend Pro)** | — | **$65.00** | **৳8,450** |

---

### 2.2 Variable Cost (100 Users / Month)

* **Assumptions:**
  * **Voice Interview:** 100 users × 10 min each = **1,000 minutes** (50% user STT + 50% AI TTS)
  * **Other LLM (CV / Chat / Agent):** ~1M input tokens + ~0.3M output tokens (`Gemini 4 Hydrogen`)
  * **SMS OTP:** ~200 Masking SMS (`~৳0.55 / SMS`)
  * **Web Search & Maps:** Within free monthly quotas (`<5,000` Search, `<5,000–10,000` Maps)

| Category | Model / Service | Usage | Rate | Cost (USD) | Cost (BDT) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Voice Interview (STT + TTS + LLM)** | Cloud STT `Chirp 3` + Gemini 3.8 Flash TTS + Gemini 4 Hydrogen | 1,000 min | ~$0.0256 / min | $25.60 | ~৳3,328 |
| **Other LLM (CV / Chat / Agent)** | Gemini 4 Hydrogen | 1M in + 0.3M out | $1.50/1M in, $7.50/1M out | $3.75 | ~৳488 |
| **SMS OTP** | Local BD Gateway (Masking) | 200 SMS | ~৳0.55 / SMS | ~$0.85 | ~৳110 |
| **Web Search & Maps** | Gemini Search Grounding + Google Maps | Within free tier | Free quota | $0.00 | ৳0 |
| **Total Variable Cost** | — | — | — | **~$30.20** | **~৳3,926** |

---

### 2.3 Grand Total (100 Users / Month)

| Setup | Fixed Cost | Variable Cost | Total (USD) | Total (BDT) |
| :--- | :--- | :--- | :--- | :--- |
| **Without Resend Pro** (Resend Free) | $45.00 | $30.20 | **~$75.20 / mo** | **~৳9,776 / mo** |
| **With Resend Pro** ($20/mo) | $65.00 | $30.20 | **~$95.20 / mo** | **~৳12,376 / mo** |
