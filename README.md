# 🧠 MediScope AI

AI-driven health platform prototype that transforms medical reports into clear explanations, general guidance, and doctor connections.

---

## 🚀 Overview

MediScope AI is a smart healthcare platform designed to help users understand their medical reports and take the right next step.

Instead of just showing numbers, the system:

* explains results clearly
* connects them with lifestyle factors
* provides safe, personalized guidance
* and enables direct doctor consultation

---

## 🚦 What Works Today

This is a prototype. The public demo has **no backend**, so parts of it are simulated:

| Feature | Public demo | Local setup with a Gemini key |
| --- | --- | --- |
| Report upload (image or PDF) | ✅ | ✅ |
| Report analysis | ⚠️ **Simulated**: the same example values for every file | ✅ Google Gemini reads the report |
| Lifestyle questions and concern level | ✅ Based on the simulated values | ✅ |
| Sign-in as patient or doctor | ⚠️ Simulated, no real accounts | ⚠️ Simulated |
| Doctor profiles and bookings | ⚠️ Kept in memory, lost on reload | ⚠️ Same |
| English, Türkçe, العربية | ✅ | ✅ |

If the analysis service can't be reached, the app **shows the simulated example instead of an error**, also in the local setup. Never read demo results as your own values.

---

## ❗ Problem

Medical reports are often:

* hard to understand for non-medical users
* full of complex terms
* disconnected from daily habits
* lacking clear next steps

This leads to:

* confusion
* unnecessary anxiety
* or ignoring important signals

---

## 💡 Solution

MediScope AI transforms raw medical data into:

* 🧠 **Clear Decisions**
* 📊 **Personalized Insights**
* ⚡ **Immediate Safe Actions**
* 👨‍⚕️ **Doctor Connection Options**

---

## 🔥 Key Features

### 🧾 Medical Report Analysis

* Upload lab reports (images or PDF)
* AI extracts and interprets data using Google Gemini (local setup; simulated in the public demo)

### 🧠 Decision Support System

* Concern Level (Low / Moderate / Higher)
* Clear explanation of what it means
* Personalized reasoning based on real values

### ⚡ Lifestyle Integration

* Sleep, stress, and activity analysis
* Correlation with clinical findings

### 🔍 Possible Contributors

* Identifies factors that may influence results
* Based on lifestyle + report data
* Clearly marked as non-diagnostic

### 🎯 Actionable Guidance

* What you can do now (safe actions)
* Condition-based (not generic)

### 👨‍⚕️ Doctor Platform

* Doctors can create and publish profiles
* Patients can:

  * search by specialty
  * view doctor listings
  * book appointments (clinic / video)

### 🌍 Multilingual Support

* English 🇬🇧
* Türkçe 🇹🇷
* العربية 🇸🇦 (with full RTL support)

---

## 👤 User Flows

### 🧑‍⚕️ Patient

1. Sign in as Patient
2. Choose:

   * Upload report
   * or Contact a doctor
3. View AI-generated results
4. Take action or book consultation

---

### 👨‍⚕️ Doctor

1. Sign in as Doctor
2. Create a public profile:

   * name
   * specialty
   * clinic location
   * consultation price
   * availability
3. Publish profile
4. Receive bookings

---

## 🧪 Tech Stack

* ⚛️ React + Vite
* 🎨 Tailwind CSS
* 🤖 Google Gemini API (AI Studio)
* 🌐 GitHub Pages (deployment)
* 🟢 Node.js server for the Gemini calls (`server.ts`)

---

## ⚙️ Installation & Configuration

Requires Node.js 20 or newer.

```bash
npm ci
npm run dev
```

The app opens on http://localhost:3000 and uses the simulated analysis.

For the real analysis:

1. Copy `.env.example` to `.env` and set `GEMINI_API_KEY`
2. Start the API with `npm run dev:api` (port 3001)
3. Start the app with `npm run dev` in a second terminal

| Variable | Needed for |
| --- | --- |
| `GEMINI_API_KEY` | Analysis with Gemini, on the server |
| `VITE_API_BASE_URL` | Address of the API when it runs on another host |

⚠️ **Never build the public site with `GEMINI_API_KEY` set.** `vite.config.ts` copies the value into the browser code, where everyone could read it.

---

## ✅ Testing

There are no automated tests yet. These checks passed on 27 December 2026:

```bash
npm run lint     # TypeScript check
npm run build    # production build
```

---

## 🔗 Live Demo

👉 https://faresfadly1.github.io/mediscope-ai/

---

## ⚠️ Important Note

This application is designed for:

* informational support
* awareness
* guidance

It does NOT replace professional medical diagnosis or treatment.

**Medical limitations**

* It is not a medical device and has not been clinically tested
* Gemini can misread a report or explain it wrongly. Always compare with the original report
* Reference ranges differ between laboratories, ages and conditions
* The concern level is a simple rule in the app, not a medical assessment
* In an emergency, call your local emergency number

---

## 🔐 Privacy

* **Public demo:** the file is not analysed. The browser still tries to send it to the app's own API address on GitHub Pages, gets an error and shows the example. Use a sample file, never a real report
* **Local setup with a key:** the full report image or PDF is sent to Google Gemini. Remove names and ID numbers first, and check Google's terms for health data
* The app has no database. Results, profiles and bookings are only in the browser's memory
* It has no real accounts, encryption, consent record or audit log. It is not ready for real patients

---

## 🎯 Vision

To build a healthcare experience where:

* users understand their health clearly
* decisions are simple and actionable
* and access to doctors is seamless
