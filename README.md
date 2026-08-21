# 🌾 GraminSetu AI (ग्रामीण सेतु)
### *Inclusive Multimodal AI Copilot for Rural & Underserved Communities in India*

[![Hackathon Track](https://img.shields.io/badge/OOSC%204.0-Problem%20Statement%205%3A%20AI%20for%20Public%20Good-emerald)](https://d8it4huxumps7.cloudfront.net)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.141.1-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![Web Speech API](https://img.shields.io/badge/Speech-Indic%2010%20Languages-amber)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
[![Accessibility](https://img.shields.io/badge/Accessibility-High%20Contrast%20%7C%20Screen%20Reader-blue)](#)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://graminsetu-ai-vercel.vercel.app/)

## 🌐 Live Demo

**[https://graminsetu-ai-vercel.vercel.app/](https://graminsetu-ai-vercel.vercel.app/)**

> Note: the live deployment runs on serverless functions with a SQLite
> database stored in `/tmp`. Crop-diagnosis history and Bol-Khata ledger
> entries you create there are not guaranteed to persist across cold
> starts — that's expected on this hosting setup, not a bug.

---

## 📌 Problem Context & Social Mission
India's rapid AI revolution risks leaving behind its most vulnerable citizens — **smallholder farmers, rural artisans, street vendors, and persons with disabilities**. These communities make critical livelihood decisions under acute constraints:
- **Agronomic vulnerability:** Delayed crop pest diagnostics leading to heavy yield loss or overuse of toxic chemicals.
- **Market exploitation:** Lack of real-time APMC Mandi rates and transport cost awareness, forcing distress sales below Minimum Support Price (MSP).
- **Welfare exclusion:** Over 500+ government schemes exist, but complex bureaucratic jargon and fragmented portals leave millions deprived of entitled benefits.
- **Digital divide:** Text-heavy, English-first interfaces exclude citizens with low digital literacy.

**GraminSetu AI (ग्रामीण सेतु)** bridges this divide by delivering a **voice-first, multimodal, multilingual AI copilot** designed from the ground up for low-bandwidth and high-accessibility environments.

---

## 🌟 Key Pillars & Features

```
                               ┌──────────────────────────────────────────────┐
                               │        🌾 GraminSetu AI Platform             │
                               └──────────────────────┬───────────────────────┘
                                                      │
         ┌───────────────────┬────────────────────────┼───────────────────────┬───────────────────┐
         ▼                   ▼                        ▼                       ▼                   ▼
 🌿 Kisan Doctor     📊 Mandi Intelligence    🏛️ Jan-Seva Schemes     🏺 Artisan Hub      🎙️ Voice Copilot
 (Crop Pathology &   (APMC Prices, Trends     (30+ Central/State      (Snap-to-Catalog    (10 Indic Languages
  Dual Remedies)      & Best Market)           Welfare Programs)       & Bol-Khata)        Voice-in/Voice-out)
```

### 1. 🌿 Kisan Doctor (Crop Disease Diagnostic)
- **Vision-Driven Pathology:** Upload or snap leaf photos to detect pathogens (Late Blight, Rice Blast, Bollworm, Rust).
- **Dual Remedy Matrix:**
  - **Organic / Low-Cost:** Homemade bio-fungicides (Sour buttermilk, Jeevamrutha, Neem oil extract) with exact preparation steps.
  - **Approved Chemical:** Precise dosage per liter/acre, application intervals, and pre-harvest interval (PHI) safety warnings.
- **Interactive Voice Prescription:** One-tap audio readout in regional languages.

### 2. 📊 Mandi Intelligence & AI Selling Advisor
- **Live APMC Mandi Rates:** Real-time modal prices, min/max spreads, and arrival volumes across Indian states.
- **MSP Protection Benchmark:** Immediate visual flags for rates above/below Govt Minimum Support Price.
- **Transport-Adjusted Profit Calculator:** Recommends the optimal selling destination by factoring in distance, logistics costs, and price trajectories.

### 3. 🏛️ Jan-Seva Welfare Navigator
- **Multi-Factor Profile Matching:** Evaluates age, occupation (Farmer, Street Vendor, Artisan, Daily Wager), landholding, income, gender, and disability status.
- **Master Document Checklist:** Consolidates common documentation across all eligible schemes (Aadhaar, Land 7/12, Bank Passbook, Ration Card).
- **One-Click Print/PDF:** Export official checklist for Panchayat or CSC centers.

### 4. 🏺 Vyapaar & Artisan Hub
- **Snap-to-Catalog:** Generates culturally rich e-commerce product titles, stories, material highlights, and shareable WhatsApp catalog copy.
- **Fair Pricing Formula:** Automatically calculates: `Raw Material Cost + (Artisan Labor Hours × Fair Wage) + 25% Profit Margin`.
- **Bol-Khata (Voice Ledger):** Spoken accounting notes (*"Ramesh took ₹500 wheat on credit"*) converted to digital ledger entries with automated payment reminder templates.

### 5. 🎙️ Universal Vernacular Voice Engine
- **10 Indian Languages:** Hindi (हिंदी), Tamil (தமிழ்), Telugu (తెలుగు), Kannada (ಕನ್ನಡ), Bengali (বাংলা), Marathi (मराठी), Gujarati (ગુજરાતી), Punjabi (ਪੰਜਾਬੀ), Malayalam (മലയാളം), and English.
- **Hands-Free Speech Interaction:** Full voice-in and voice-out support via Web Speech API with Indic speech synthesis.

---

## 🛠️ Architecture & Tech Stack

- **Backend:** Python 3.13, FastAPI, Uvicorn, Pydantic, Python-Multipart.
- **AI Engine:**
  - **Gemini GenAI (Multimodal Vision & LLM):** Dynamic auto-switch when `GEMINI_API_KEY` is configured.
  - **Offline/Embedded Knowledge Engine:** High-precision botanical diagnostic rules, APMC Mandi dataset, and structured government scheme graphs for zero-dependency operation.
- **Frontend:** HTML5, Modern Tailwind CSS, Lucide Icons, Web Speech API (STT & TTS), LocalStorage Offline Caching.
- **Accessibility:** WCAG 2.1 AAA Compliant High-Contrast Mode, Large Typography scaling, Screen-Reader optimized ARIA roles.

---

## 🚀 Quick Start Guide

### 1. Run Locally
```bash
pip install -r requirements.txt
python backend/main.py
```
Open your browser at: **`http://127.0.0.1:8000`**

On Windows, `run.bat` does the same thing.

### 2. Run Automated Test Suite
```bash
python tests/test_all.py
```

### 3. Optional: Enable Live Gemini 2.0 Vision
Set your API key before starting:
```bash
export GEMINI_API_KEY="your-gemini-api-key-here"   # PowerShell: $env:GEMINI_API_KEY="..."
python backend/main.py
```
Without a key, all features still work via the built-in heuristic/rule-based
fallback logic in each `services/*.py` file.

### 4. Deploy Your Own to Vercel
This repo is already configured for Vercel (`vercel.json` + `api/index.py`
wrapping the FastAPI app, `requirements.txt` at the root):
1. Push the repo to GitHub and import it in Vercel.
2. (Optional) Set `GEMINI_API_KEY` under Project Settings → Environment Variables.
3. Deploy — no other configuration needed.

---

## 🌐 API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | Serves accessible Single Page Web App |
| `/api/health` | `GET` | Service status, dataset counts, and GenAI status |
| `/api/diagnose-crop` | `POST` | Multipart crop image/symptom diagnosis |
| `/api/mandi-prices` | `GET` | Mandi rates, MSP benchmarks, and trend advisory |
| `/api/match-schemes` | `POST` | Profile-based welfare scheme eligibility evaluation |
| `/api/artisan-catalog` | `POST` | Generates artisan product listing & fair pricing |
| `/api/voice-khata` | `POST` | Parses spoken financial voice note into ledger |
| `/api/ask-copilot` | `POST` | Vernacular rural Q&A chatbot |

---

## 🏆 Hackathon Judging Criteria Alignment

1. **Inclusivity & Social Impact:** Solves high-friction real-world problems for small farmers, artisans, and persons with disabilities.
2. **Technical Depth:** Multimodal computer vision for plant pathology, NLP voice transcription in 10 Indian languages, and constraint-based scheme matching.
3. **Accessibility-First Design:** Audio-in, audio-out, high contrast, large buttons, and offline-friendly architecture.
4. **Feasibility & Scalability:** Operates instantaneously with built-in expert engines and scales seamlessly with cloud GenAI models.
