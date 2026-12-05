# 📍 Huduma Ramani

> **An Intelligent, Geospatial Community Resource Discovery & Hybrid Recommendation Engine for Kenyan Informal Settlements**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Django REST Framework](https://img.shields.io/badge/Django_REST-6.1%20%7C%203.18-092E20.svg?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Next.js 16](https://img.shields.io/badge/Next.js-16.3-black.svg?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React Native Expo](https://img.shields.io/badge/React_Native-Expo_~57.0-blue.svg?logo=expo&logoColor=white)](https://expo.dev/)
[![Python 3.12](https://img.shields.io/badge/Python-3.12+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Django REST Framework](https://img.shields.io/badge/Django_REST-6.1_%7C_3.18-092E20.svg?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Next.js 16](https://img.shields.io/badge/Next.js-16.3.6-black.svg?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React Native Expo](https://img.shields.io/badge/React_Native-Expo_~58.0-blue.svg?logo=expo&logoColor=white)](https://expo.dev/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E.svg?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)

---

## 📌 Overview

**Huduma Ramani** is an open-source, multi-tier platform built to eliminate extreme information asymmetry and fragmented service delivery across Nairobi's informal settlements—specifically **Kibera** and **Mathare**. 
**Huduma Ramani** is an open-source, multi-tier platform built to reduce information asymmetry and fragmented service delivery across Nairobi's informal settlements—specifically **Kibera** and **Mathare**.

Due to the absence of formal street addressing and centralized digital directories, vital grassroots initiatives (such as healthcare clinics, legal aid desks, scholarships, and vocational mentorship) are typically hidden behind physical noticeboards and word-of-mouth networks. **Huduma Ramani** bridges this divide through an interactive, offline-resilient map and a **safety-constrained hybrid recommendation engine** that matches vulnerable residents with verified community welfare opportunities.
Due to the absence of formal street addressing and centralized digital directories, vital grassroots initiatives (such as healthcare clinics, legal aid desks, bursaries/education, and vocational mentorship) are often hidden behind physical noticeboards and word-of-mouth networks. **Huduma Ramani** bridges this divide through an interactive, offline-resilient map, an end-to-end appointment intake workflow, and a **safety-constrained hybrid recommendation engine** that matches residents with verified community providers.

---

## 🚀 Key Features

* **🗺️ Open Cartography & Proximity Navigation:**
  * Interactive OpenStreetMap engine using Leaflet.js within a sandboxed `react-native-webview`.
* **🗺️ Open Cartography & Proximity Navigation**
  * Interactive OpenStreetMap engine using Leaflet.js inside `react-native-webview`.
  * Instant boundary switching between **Kibera** (`-1.3142, 36.7865`) and **Mathare** (`-1.2612, 36.8521`).
  * Custom pins with Glovo-inspired styling (#FFC244 border and gold-star indicators for top recommendations).
* **🧠 Constrained Hybrid Recommendation Engine:**
  * **Content-Based Filtering:** TF-IDF n-gram vectorization (`ngram_range=(1, 2)`) with Cosine Similarity over service descriptions.
  * **Collaborative Filtering:** Non-Negative Matrix Factorization (NMF, $k=2$) over user interaction matrices to detect co-utilization trends.
  * **Bayesian Quality Smoothing:** Prior-adjusted rating estimation preventing unvetted or artificially inflated listings from outranking verified providers.
  * **Safety Constraint:** Configured with weights $\alpha = 0.2$, $\beta = 0.4$, $\gamma = 0.4$ under the strict rule $\gamma \ge \alpha$ and $\gamma \ge \beta$ to prioritize resident safety.
* **📱 Cross-Platform Resident Mobile App:**
  * Built on React Native and Expo SDK 57 with high-contrast accessibility.
  * Dynamic LAN/Wi-Fi host IP extraction in `api.ts` for rapid local testing.
  * Offline fallback handling bundled with cached records (`MOCK_SERVICES`) during network blackouts.
* **💻 Web Provider Portal:**
  * Next.js 16 App Router interface styled with Tailwind CSS v4.
  * Live listing management (CRUD) for verified community-based organizations (CBOs) and NGOs (e.g., eMentoring Africa).
  * Built-in SVG demand analytics tracking impressions, click-through rates, and community ratings.
  * Custom pins with high-contrast styling (`#FFC244` border and gold-star indicators for top ML recommendations).
* **🧠 Safety-Constrained Hybrid Recommendation Engine**
  * **Content-Based Filtering:** TF-IDF vectorization (`ngram_range=(1, 2)`, `min_df=2`) with Cosine Similarity over service titles, categories, descriptions, and target audiences.
  * **Collaborative Filtering:** Non-Negative Matrix Factorization (NMF, $k=2$) over implicit resident interaction matrices to capture co-utilization patterns.
  * **Bayesian Quality Smoothing:** Prior-adjusted rating calculation ($m = 5$, global prior $C \approx 4.2$) preventing facilities with only 1–2 unverified ratings from outranking established providers.
  * **Safety Constraint:** Tuned weights $\alpha = 0.2$, $\beta = 0.4$, $\gamma = 0.4$ enforcing $\gamma \ge \alpha$ and $\gamma \ge \beta$ so verified community quality protects residents from crowded but substandard facilities.
* **📅 End-to-End Intake, Appointment Scheduling & Verified Rating Gate**
  * Residents apply directly to recommended providers with a preferred **appointment date** (`YYYY-MM-DD`) and intake notes.
  * Providers manage incoming requests on the web portal across the full lifecycle (`PENDING` → `APPROVED` / `REJECTED` → `COMPLETED`), including attendance verification and attendance reversion.
  * **Anti-Gaming Rating Gate:** Residents can only rate a service after physical attendance is marked `COMPLETED` by the provider, dynamically updating Bayesian quality scores.
* **📱 Cross-Platform Resident Mobile App**
  * Built with React Native (`0.88.1`) and Expo SDK `~58.0.21`.
  * Dynamic LAN/Wi-Fi host IP extraction in `apps/mobile/src/services/api.ts` for seamless physical-device testing.
  * Offline fallback fixtures (`MOCK_SERVICES`) populated with real Kibera and Mathare Kenyan service providers for low-connectivity resilience.
* **💻 Web Provider Portal**
  * Next.js `16.3.6` App Router dashboard styled with Tailwind CSS `v4`.
  * Provider authentication, listing management (CRUD), intake appointment tracking, and engagement analytics.

---

## 📊 Dataset & Categories

The directory is seeded with **247 community facilities** and **242 registered providers** gathered from OpenStreetMap, Map Kibera exports, and non-formal institutional directories across:
The catalog is seeded from real open geospatial records (Humanitarian OpenStreetMap exports for Kibera and Mathare plus the Kenya informal settlements schools dataset) into **247 community facilities** (`Model/services.csv`), supporting discovery across 8 platform categories:

1. 🏥 Healthcare
2. ⚖️ Legal Aid
3. 📚 Education
3. 📚 Education / Bursary
4. 🤝 Mentorship
5. 🛠️ Vocational Training
6. 🎓 Scholarships
7. 💻 Digital Literacy
8. 🧠 Mental Health

---

## 🛠️ Tech Stack

| Layer | Technologies & Tools |
| :--- | :--- |
| **Backend API** | Python 3.12+, Django 6.1.2, Django REST Framework 3.18.0 |
| **Machine Learning** | Scikit-learn 1.9.0, NumPy 2.0.0, Joblib 1.6.0 |
| **Mobile Client** | React Native 0.86.3, Expo SDK ~57.0.25, `react-native-webview` 14.0.1 |
| **Web Portal** | Next.js 16.3.6 (App Router, Turbopack), React 19.2, Tailwind CSS v4, Lucide React |
| **Mapping Engine** | Leaflet.js 1.9.4, OpenStreetMap Standard Carto Tiles |
| **Database** | SQLite 3 (WAL mode enabled), extensible to PostgreSQL + PostGIS |
| **Backend API** | Python 3.12+, Django `6.1.x`, Django REST Framework `3.18+`, `django-cors-headers` |
| **Machine Learning** | Scikit-learn `1.9+`, NumPy `2.0+`, Joblib `1.6+` |
| **Mobile Client** | React Native `0.88.1`, Expo SDK `~58.0.21`, React `19.3.0`, `react-native-webview` `14.0.1`, `react-native-maps` |
| **Web Portal** | Next.js `16.3.6` (App Router), React `19.2.8`, Tailwind CSS `v4`, Lucide React |
| **Mapping Engine** | Leaflet.js `1.9.4`, OpenStreetMap Standard Carto Tiles |
| **Persistence & Sync** | SQLite 3 (local relational store) & Firebase Admin SDK / Cloud Firestore |

---

## 📁 Repository Structure

```text
159096_Capstone_Project_Huduma_Ramani/
├── apps/
│   ├── backend/          # Django REST API, ML scoring engine, management commands & tests
│   ├── mobile/           # React Native (Expo) resident application
│   └── web/              # Next.js provider dashboard & intake management portal
├── Model/                # Training notebook (huduma_ramani_training_pipeline.ipynb),
│                         # serialized TF-IDF vectorizer, hybrid_weights.json & catalog data
└── README.md
```

---

## ⚡ Getting Started

### Prerequisites
* **Python 3.12+**
* **Node.js 20+** and `npm`
* **Git**
* Expo Go app installed on your physical testing device (optional, for mobile testing)
* **Expo Go** on an Android/iOS device (or an emulator) for mobile testing

---

### 1. Clone the Repository
```bash
git clone [https://github.com/MathengeAlvin/159096_Capstone_Project_Huduma_Ramani.git](https://github.com/MathengeAlvin/159096_Capstone_Project_Huduma_Ramani.git)
git clone https://github.com/MathengeAlvin/159096_Capstone_Project_Huduma_Ramani.git
cd 159096_Capstone_Project_Huduma_Ramani
```

---

### 2. Backend Setup (Django REST API)
```bash
cd apps/backend
python -m venv venv
```

Activate the virtual environment:
* **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
* **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

Install dependencies, apply migrations, seed services, and start the server:
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_services
python manage.py seed_synthetic_ratings
python manage.py runserver 0.0.0.0:8000
```

To run the backend automated test suite:
```bash
python manage.py test api
```

---

### 3. Web Provider Portal Setup (Next.js)
Open a new terminal in `apps/web`:
```bash
cd apps/web
npm install
npm run dev
```
The provider portal will be available at `http://localhost:3000`.

---

### 4. Mobile App Setup (React Native / Expo)
Open a new terminal in `apps/mobile`:
```bash
cd apps/mobile
npm install
npx expo start
```
Scan the QR code with **Expo Go** (ensure your phone and workstation are on the same Wi-Fi network so the mobile client can reach the Django server on port `8000`).

---

## 🧪 ML Training Pipeline

The offline training, hyperparameter sweep ($k \in \{2, 3, 5, 8, 10, 15, 20, 30\}$ and constrained grid search for $\alpha, \beta, \gamma$), and baseline comparisons (TF-IDF, NMF, Popularity, and Hybrid) are documented in `Model/huduma_ramani_training_pipeline.ipynb`, producing the serialized artifacts (`tfidf_vectorizer.joblib`, `nmf_meta.joblib`, and `hybrid_weights.json`) consumed by `apps/backend/api/ml_engine.py`.

---

## 🔒 Security & Configuration Notes
* Environment files (`.env`, `.env*.local`), SQLite databases (`*.sqlite3`), and Firebase service account keys (`*serviceAccountKey*.json`) are excluded via `.gitignore` and should never be committed.
* Provider authentication does not expose default credentials in the UI.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
