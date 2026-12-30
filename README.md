<p align="center">
  <img src="images/cover.jpg" alt="VetCare AI — Bilingual Dog Care Handbook, Vet Clinic Finder & Health Records" width="100%">
</p>

<h1 align="center">VetCare AI</h1>

<p align="center">
  <strong>Bilingual (EN / 繁中) Interactive Dog Care Handbook, Taiwan Vet Clinic Finder &amp; Health Record Companion</strong>
</p>

<p align="center">
  <a href="https://poppyyyy2002.github.io/VetCare-AI/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-5d688a?style=flat-square" alt="Live Demo">
  </a>
  <img src="https://img.shields.io/badge/Language-EN%20%7C%20%E7%B9%81%E4%B8%AD-7a5a58?style=flat-square" alt="Bilingual EN / 繁中">
  <img src="https://img.shields.io/badge/Data-2%2C079%2B%20TW%20Vet%20Clinics-b87b6a?style=flat-square" alt="Taiwan Vet Clinics Open Data">
  <img src="https://img.shields.io/badge/Architecture-Local--First-4f6d5a?style=flat-square" alt="Local-First">
</p>

---

## Overview

**VetCare AI** is a zero-dependency, Local-First bilingual web application built to guide first-time dog owners from day-one home preparation to ongoing health tracking and emergency readiness. All personal records stay securely on the user's device via `localStorage` and `FileReader API`, requiring no account or sign-in.

> **Live Demo:** [poppyyyy2002.github.io/VetCare-AI](https://poppyyyy2002.github.io/VetCare-AI/)  
> **Companion App:** [AI-Powered Dog Care Assistant](https://poppyyyy2002.github.io/AI-Powered-Dog-Care-Assistant/)

---

## Key Features

- **4-Stage Guided Care Flow**  
  Organized chronologically with a floating quick-navigation bone menu (`#floatingNav`):
  1. **Setup** — Dog Profile & 6-Category Starter Checklist (`Food`, `Sleep`, `Hygiene`, `Medical`, `Walking`, `Home Safety`).
  2. **Daily Care & Diet** — Printable single-page Daily Routine, auto-highlighted Activity & Rest Guide, Diet & Water Calculator, and 3-tab Dog Kibble Guide (`By Type`, `By Origin`, `By Food Form`).
  3. **Medical & Health** — 24hr Emergency Vet Finder, searchable Taiwan Vet Clinic Directory, Vet Visit Diary with bone ratings, Deworming Log synced with a full medication reference table, and Medical Checkup Records (PDF/image upload + doctor notes).
  4. **Logs, Training & Q&A** — Expense & Weight Tracker, 3 core Training Tips with 6 curated YouTube videos, and a 30-question categorized Q&A library.

- **Taiwan Licensed Vet Clinic Finder (GIS)**  
  Powered by official open data from Taiwan's Ministry of Agriculture (`UnitId=078`), covering **2,079 licensed clinics** across 22 cities and 368 districts. Supports instant district/keyword filtering, **OpenStreetMap Nominatim** geocoding, **Haversine distance sorting**, and one-click Google Maps lookup.

- **Custom Bilingual Engine (`EN` / `繁中`)**  
  Lightweight attribute-driven localization (`data-i18n`, `data-i18n-html`, `data-i18n-placeholder`) defaulting to English on load with instant Traditional Chinese switching.

- **Local-First Persistence & Print Optimization**  
  Structured `localStorage` (`dogData_*`) automatically persists profiles, checklists, logs, diaries, and routines. Custom `@media print` layouts export clean single-page daily routines and full caretaker guides.

- **AI-Powered Care Extensions**  
  Designed for Serverless Worker proxy integration with multimodal LLM & RAG workflows: health report OCR summaries, personalized care Q&A, symptom risk triage, and tailored routine/diet-transition plans.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **State & Storage** | `localStorage`, `FileReader API` (Local-First) |
| **GIS & Open Data** | Ministry of Agriculture Open Data (`UnitId=078`), OpenStreetMap Nominatim API, Haversine Distance |
| **Design & Icons** | Google Fonts (`Fredoka`, `Poppins`), Inline SVG & CSS Mask Icons, Responsive `@media print` |
| **AI Integration** | Cloudflare Workers Proxy, Multimodal LLM API / RAG |
| **Hosting** | GitHub Pages |

---

## Project Structure

```text
VetCare-AI/
├── data/
│   └── vets_tw.js          # 2,079 licensed Taiwan veterinary clinics & district coordinates
├── images/
│   ├── cover.jpg           # README hero banner
│   ├── diet.jpg            # Checklist — Food
│   ├── home-safety.jpg     # Checklist — Home Safety
│   ├── hygiene.jpg         # Checklist — Hygiene
│   ├── medical.jpg         # Checklist — Medical
│   ├── sleep.jpg           # Checklist — Sleep
│   └── walking.jpg         # Checklist — Walking
├── index.html              # Single-file interactive web app (EN / 繁中)
└── README.md
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/poppyyyy2002/VetCare-AI.git
   ```
2. Open `index.html` directly in any modern browser—no build step or package installation required.

---

## Credits

Made by **Poppy H.**  
Veterinary clinic directory data sourced from Taiwan's Ministry of Agriculture Open Data Platform (`UnitId=078`).
