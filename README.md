# 👔 StyleMate — Intelligent Wardrobe Management & Computational Personal Stylist

<p align="center">
  <img src="docs/images/hero.webp" alt="StyleMate Hero Banner" width="100%" style="border-radius: 12px; box-shadow: 0 8px 30px rgba(0,0,0,0.12);" />
</p>

<p align="center">
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" /></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-8.0-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-4.3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS 4" /></a>
  <a href="https://expressjs.com/"><img src="https://img.shields.io/badge/Express-5.2-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express 5" /></a>
  <a href="https://sequelize.org/"><img src="https://img.shields.io/badge/Sequelize-6.37-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white" alt="Sequelize 6" /></a>
  <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14" /></a>
  <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/scikit--learn-1.5-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" /></a>
  <a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/Google_Gemini-Vision-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini Vision" /></a>
</p>

---

## 🌟 Executive Overview & Value Proposition

**StyleMate** is an end-to-end, production-ready AI fashion operating system. It bridges the gap between physical wardrobes and computational styling by fusing **multimodal computer vision**, **deterministic constraint solvers**, and **vectorized machine learning rankers**.

Rather than relying purely on slow, hallucination-prone Large Language Models for combinatorial outfit selection, StyleMate introduces a **3-Layer Hybrid Intelligence Pipeline**:
1. **Deterministic Rule Engine (Layer 1)**: Instant combinatorial candidate generation with season filtering, bundled accessories, smart footwear fallback, and hard-rule validation.
2. **Tabular Machine Learning Ranker (Layer 2)**: `HistGradientBoostingClassifier` (`v2_polyvore`) trained on **20,000 real Polyvore outfits** scoring **13 compatibility features** via batch `predict_proba()`, followed by soft preference boosting and Dynamic Waterfall curation (5–7 core-diverse looks).
3. **Multimodal Vision & Contextual Stylist (Layer 3)**: Google Gemini Vision automated garment auto-tagging (with Pillow fallback) and **v3 Vision Stylist** visual review of the top curated outfit's actual photos for fabric texture harmony, thermal comfort, and styling advice.

---

## 🏛️ Key Platform Pillars

<div align="center">
  <table>
    <tr>
      <td width="33%" align="center">
        <b>👗 Wardrobe Studio</b><br/>
        Zero-friction digitization with automated Gemini Vision auto-tagging (category, subcategory, primary/secondary colors, style taxonomy, seasons, formality).
      </td>
      <td width="33%" align="center">
        <b>🧠 AI Personal Stylist</b><br/>
        Real-time outfit synthesis blending live weather telemetry (Open-Meteo), occasion parameters, user wear history, and aesthetic harmony equations.
      </td>
      <td width="33%" align="center">
        <b>🛍️ Smart Shopping Advisor</b><br/>
        Aesthetic gap analysis pinpointing under-indexed wardrobe items and querying SerpAPI with persistent disk caching for high-utility garment purchases.
      </td>
    </tr>
    <tr>
      <td width="33%" align="center">
        <b>👥 Couple & Friend Twinning</b><br/>
        Real-time dual-wardrobe coordination via 6-character room codes. Evaluates cross-wardrobe color-wheel harmony, style reciprocity, and formality parity.
      </td>
      <td width="33%" align="center">
        <b>🧳 Capsule Travel Planner</b><br/>
        Destination-aware packing matrix engine optimizing outfit combinations per luggage unit using forecast telemetry across multi-day itineraries.
      </td>
      <td width="33%" align="center">
        <b>📊 Wardrobe Health Audit</b><br/>
        Wear-frequency telemetry, un-worn clothing alerts ("cost-per-wear" insights), color distribution metrics, and sustainable wardrobe recommendations.
      </td>
    </tr>
  </table>
</div>

---

## 📸 Visual Showcase

<p align="center">
  <img src="docs/images/registerHero.webp" alt="StyleMate Registration & Onboarding" width="48%" style="border-radius: 8px; margin-right: 2%;" />
  <img src="docs/images/loginHero.jpg" alt="StyleMate Authentication & Mobile Preview" width="48%" style="border-radius: 8px;" />
</p>

---

## ⚡ Benchmark Highlights & Performance Engineering

StyleMate is engineered to scale with sub-50ms user-facing API responses and rapid asset delivery.

| Optimization Vector | Traditional Baseline | StyleMate Optimized | Benchmark Improvement | Architecture Rationale |
|---|---|---|---|---|
| **Outfit ML Scoring Pipeline** | Sequential per-outfit scoring / synthetic v1 formula | **Batch `predict_proba()` (`v2_polyvore`)** | **Real-data probability scoring** | Single batch DataFrame pass into `HistGradientBoostingClassifier` (13 features; ROC-AUC **74.38%**, Recall **96.1%**) |
| **Initial Client JS Bundle** | 496 KB (Monolithic SPA build) | **197.6 KB** (Vite + React.lazy code-splitting) | **📦 60.1% reduction** | Route-level lazy loading (`React.Suspense`) with dynamic portal modals |
| **Visual Asset Footprint** | 6,670 KB (`.png` raw assets) | **158 KB** (Modern WebP conversion) | **🖼️ 97.6% compression** | High-efficiency lossless WebP encoding with progressive rendering |
| **Database Query Efficiency** | Table-scan sequential lookups | **Compound Indexed B-Trees** | **🚀 Sub-millisecond lookup** | Targeted compound keys (`[userId, status]`, `[userId, category]`, `[sessionCode]`) |
| **Shopping API Credit Usage** | Uncached live SerpAPI calls | **7-day Memory + Disk Cache** | **0 credits on repeat queries** | Persistent `data/serpapi_cache.json` protects free-tier monthly quota |

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph ClientLayer ["Frontend Client (React 19 PWA)"]
        UI["React 19 + Tailwind CSS v4"]
        Router["React Router v7 (Lazy Loaded)"]
        State["Client State & Auth Token Store"]
        PWA["Service Worker & Workbox Offline Cache"]
    end

    subgraph Gateway ["API Gateway & Controller Layer"]
        Express["Express 5.2 Application Server"]
        AuthMiddleware["JWT Authentication Guard"]
        Upload["Multer Image Pipeline (/uploads)"]
        IPC["Universal Python Runner\n(60s Timeout & SIGKILL Guard)"]
    end

    subgraph DataPersistence ["Relational Database Layer"]
        Sequelize["Sequelize 6 ORM"]
        MySQL[("MySQL 8.0 Engine\n(Compound Indexes)")]
    end

    subgraph AISubsystem ["AI & Machine Learning Subsystem"]
        subgraph Layer1 ["Layer 1: Deterministic Rule Engine"]
            Rules["Season Filter, Slot Generator,\nHard Validator & Footwear Fallback"]
        end
        subgraph Layer2 ["Layer 2: Tabular ML Ranker & Curation"]
            Extractor["13-Feature Extractor\n(9 Continuous + 4 Binary Slot Flags)"]
            Ranker["HistGradientBoostingClassifier\n(v2_polyvore: batch predict_proba)"]
            Curator["80/20 Occasion Boost, Soft Preferences\n& Dynamic Waterfall (5-7 Diverse Looks)"]
        end
        subgraph Layer3 ["Layer 3: Multimodal Vision & Stylist"]
            Gemini["Gemini Vision Auto-Tagger (Pillow Fallback)\n& v3 Vision Stylist (Top-1 Photo Critique)"]
        end
        FeedbackLoop["Frequency-Based Preference Engine\n(Top Favorites & Dislikes, 1h TTL)"]
    end

    subgraph ExternalAPIs ["External Cloud Services"]
        WeatherAPI["Open-Meteo Forecast Telemetry"]
        ShoppingAPI["SerpAPI Shopping (7-Day Disk Cache)"]
    end

    UI --> Router
    Router --> State
    State --> Express
    PWA -.-> UI

    Express --> AuthMiddleware
    Express --> Upload
    Express --> IPC
    Express --> Sequelize
    Sequelize --> MySQL

    IPC --> Rules
    Rules --> Extractor
    Extractor --> Ranker
    Ranker --> Curator
    Curator --> Gemini
    FeedbackLoop -.-> Sequelize
    FeedbackLoop -.-> Curator

    Express --> WeatherAPI
    Express --> ShoppingAPI
```

---

## 🔬 ML & Computational Fashion Architecture Deep Dive

StyleMate solves the combinatorial outfit assembly problem ($O(N_{tops} \times N_{bottoms} \times N_{shoes} \times N_{outerwear})$) through a **6-stage hybrid pipeline** (`ai/recommendation.py`):

### 1. Layer 1: Deterministic Rule Engine (`ai/rule-engine/`)
- **Season Filter (`clothing_filter.py`)**: Filters garments strictly by active season while keeping **occasion scoring soft** so small wardrobes aren't wiped down to zero results.
- **Slot Grouping & Generation (`outfit_generator.py`)**: Enforces `{upper_body + lower_body}` OR `{full_body}`, with `{footwear}`, optional `{outerwear}`, and **bundled accessories** (preventing Cartesian explosion from accessory permutations).
- **Smart Footwear Fallback**: If no shoes match the current season, borrows footwear from the full wardrobe and flags `is_closet_best_match = true`.
- **Hard Rule Validation (`outfit_validator.py`)**: Rejects clear mismatches (e.g., gym wear with formalwear, western belts on ethnic wear).

### 2. Layer 2: Tabular ML Ranker (`ai/ranker.py` & `ai/feature_extractor.py`)
Each candidate outfit is transformed into a **13-dimensional feature vector** (**9 continuous floats** in `[0.0, 1.0]` + **4 binary slot-presence flags**):
- **Color Features (3)**:
  1. `neutral_ratio`: Proportion of neutral anchors (`black`, `white`, `grey`, `navy`, `beige`, `brown`).
  2. `color_harmony`: Categorizes palettes as *neutral-only* (1.00), *monochromatic* (0.90), *analogous* (0.80), *complementary* (0.70), or *clashing* (0.10).
  3. `color_count`: 1.0 for ≤ 3 unique colors, decreasing linearly toward 0.0 at 6+ colors.
- **Style Features (2)**:
  4. `style_compatibility`: Average pairwise score across unique style tags using a compatibility lookup matrix.
  5. `formality_consistency`: `1 - (formality_range / 3.0)` across core slots (`upper_body`, `lower_body`, `full_body`, `footwear`).
- **Context Features (3)**:
  6. `occasion_suitability`: Fraction of core garments matching the target occasion (semantic matching via `occasion_rules.py`).
  7. `seasonal_suitability`: Fraction of core garments + footwear appropriate for the target season.
  8. `layering_score`: Rewards outerwear in cold seasons (`winter`/`autumn`) and penalizes unnecessary heavy layering in warm seasons.
- **Outfit Integrity (1)**:
  9. `garment_compatibility`: Pairwise compatibility comparing each slot's dominant style against every other slot.
- **Binary Slot-Presence Flags (4 — replaces old hardcoded `outfit_completeness`)**:
  10. `has_core` (`1` if `full_body` or `upper_body + lower_body`)
  11. `has_shoes` (`1` if `footwear` present)
  12. `has_outer` (`1` if `outerwear` present)
  13. `has_acc` (`1` if at least one accessory present)

#### Model Evolution (`ai/models/`)
| Version | Algorithm | Training Data | Status & Key Metrics |
|---|---|---|---|
| **v1 (`v1_synthetic`)** | `RandomForestRegressor` | 500 synthetic outfits scored by a hardcoded formula | **Archived** — memorized a Python formula instead of real fashion |
| **v2 (`v2_polyvore`)** | **`HistGradientBoostingClassifier`** | **20,000 real Polyvore outfits** (10k stylist + 10k negative-sampled) | **Active** — ROC-AUC **74.38%** · Recall **96.1%** · F1 **76.16%** |
| **v3 (`v3_vision_stylist.py`)** | Google Gemini Multimodal Vision | Actual uploaded garment photographs | **Active (Stage 2)** — critiques top curated outfit visually |

> **Batch Inference & SHAP Explainability**: All candidate feature rows are assembled into a single Pandas DataFrame and scored in one `predict_proba()[:, 1]` call returning calibrated compatibility probabilities in `[0.0, 1.0]`. Global and local feature attributions are computed via SHAP (`ai/pipeline/05_shap_analysis.py`), powering `explain_outfit()`'s human-readable verdicts (*"Stylish Match"*, *"Needs Work"*, *"Clashing"*).

<p align="center">
  <img src="ai/docs/model_roc_auc_curves.png" alt="Model ROC-AUC Comparison Curves" width="48%" />
  <img src="ai/docs/shap_global_bar.png" alt="SHAP Global Feature Importance" width="48%" />
</p>

### 3. Post-ML Personalization & Dynamic Waterfall Curation (`ai/recommendation.py`)
- **80/20 Hero Slot Occasion Boost**: Core garments (`full_body` or `upper_body + lower_body`) carry **80%** (up to `+0.28`) of the occasion boost while `footwear` carries **20%** (up to `+0.07`), ensuring one non-ideal shoe doesn't sink a great outfit.
- **Explicit vs. Background Preference Boosts**: Actively chosen style/color filters receive a binary presence boost so matching looks rise to #1; historical background preferences receive a gentler proportional nudge (up to `+0.05` each).
- **Disliked Penalties**: Subtracts `0.05` per matching disliked color/style tag (while ignoring anything the user explicitly selected for the current query).
- **Dynamic Waterfall Curation (`_curate_top_outfits`)**: Deduplicates by **core silhouette** (no two looks share the exact same top+bottom or dress) and curates **5–7 distinct ensembles**, stepping down the score threshold (`0.75 → 0.65 → 0.55`) only if needed.

### 4. Layer 3: Multimodal Vision Auto-Tagging & v3 Stylist
- **Wardrobe Auto-Tagging (`ai/image_analyzer.py`)**: Sends uploaded photos to Google Gemini Vision for structured JSON extraction (category, garment type, dominant colors, styles, occasions, seasons, clean name). Falls back to **Pillow** center-crop color quantization + filename/rule inference when offline.
- **v3 Vision Stylist (`ai/v3_vision_stylist.py`)**: Compresses the **#1 curated outfit's** actual photos (max 512px JPEG) and sends them to Gemini Vision to evaluate fabric/texture harmony, silhouette balance, and thermal comfort, returning a critique and actionable styling tip. Gracefully falls back to v2 scores if offline or API fails.

### 5. Feedback & Preference Engine (`stylemate-backend/utils/preferenceEngine.js`)
- Aggregates `OutfitFeedback` records (liked: `rating >= 4` or positive tags; disliked: `rating <= 2` or negative tags) plus `OutfitHistory` wear counts.
- Uses frequency counting to compute top 3 `favoriteColors`, `favoriteStyles`, and `favoriteOccasions`, plus top 2 `dislikedColors` and `dislikedStyles`, and derives `preferredFormalityLevel`.
- Cached in `UserPreferences` and automatically recomputed when older than 1 hour.

### 6. Optional Local NLU / LoRA Fine-Tuning Pipeline (`ai/fine-tuning/`)
- Includes a PEFT/TRL LoRA fine-tuning script (`train_lora.py`, `r=8`, `alpha=16`, targeting attention projections of `Qwen2.5-1.5B-Instruct` or `Llama-3.2-1B-Instruct`) trained on `stylemate-backend/data/train_nlu.jsonl`, plus a local inference server (`local_server.py`, port 5001) and benchmark script (`benchmark.py`).

---

## 🗄️ Database Schema & Entity-Relationship Model

```mermaid
erDiagram
    User ||--o{ ClothingItem : "owns (1:N)"
    User ||--o{ OutfitHistory : "records (1:N)"
    User ||--o{ OutfitFeedback : "submits (1:N)"
    User ||--|| UserPreferences : "configures (1:1)"
    User ||--o{ CapsuleTrip : "plans (1:N)"
    User ||--o{ ChatInteractionLog : "logs (1:N)"
    User ||--o{ TwinningSession : "initiates (1:N)"
    User ||--o{ TwinningSession : "joins (1:N)"
    OutfitHistory ||--o{ OutfitFeedback : "evaluates (1:N)"

    User {
        int id PK
        string username
        string email UK
        string password
        datetime createdAt
        datetime updatedAt
    }

    ClothingItem {
        int id PK
        int userId FK "Indexed [userId, status], [userId, category]"
        string name
        string category
        json colors
        json styles
        json seasons
        json occasions
        string imageUrl
        string status "available | laundry | archived"
    }

    OutfitHistory {
        int id PK
        int userId FK "Indexed [userId, createdAt]"
        json outfit
        string occasion
        datetime createdAt
    }

    OutfitFeedback {
        int id PK
        int historyId FK "Indexed"
        int userId FK "Indexed"
        json outfit
        int rating "1 - 5 stars"
        string feedbackReason
        text feedbackDetails
    }

    UserPreferences {
        int id PK
        int userId FK, UK
        json favoriteColors
        json favoriteStyles
        json favoriteOccasions
        json dislikedColors
        json dislikedStyles
        string preferredFormalityLevel
        float averageRating
        int totalOutfitsWorn
        int totalFeedbackGiven
        datetime lastComputedAt
    }

    TwinningSession {
        int id PK
        string sessionCode UK "Indexed 6-char code"
        int initiatorId FK "Indexed"
        int partnerId FK "Indexed"
        string status "waiting | active | completed"
        string occasion
        string season
        json initiatorOutfit
        json partnerOutfit
        float pairScore
        string coordinationReason
        json pairs
    }

    CapsuleTrip {
        int id PK
        int userId FK "Indexed"
        string destination
        int days
        string vibe
        string season
        json capsuleItems
        json itinerary
        json metrics
    }

    ChatInteractionLog {
        int id PK
        int userId FK "Indexed"
        text queryText
        string intent
        json parsedContext
        string modelUsed
        int latencyMs
        text responseText
        json recommendedOutfit
        string feedback
    }
```

---

## 🛠️ Step-by-Step Installation & Setup

### Prerequisites
- **Node.js**: `v20.x` or `v22.x` LTS
- **Python**: `3.10+` (tested on `3.14`)
- **MySQL Server**: `8.0+`
- **npm** or **pnpm**

---

### Step 1: Clone Repository
```bash
git clone https://github.com/khyati50/stylemate.git
cd stylemate
```

---

### Step 2: Database Setup
1. Launch MySQL and create the database:
```sql
CREATE DATABASE stylemate_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

---

### Step 3: Backend Configuration
1. Navigate to backend directory:
```bash
cd stylemate-backend
npm install
```

2. Configure environment variables:
```bash
cp .env.example .env
```
Edit `.env` with your credentials:
```env
# Server & JWT
PORT=5000
JWT_SECRET=super_secret_jwt_key_stylemate_2026

# MySQL Connection
DB_NAME=stylemate_db
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=localhost

# Multimodal LLM (Gemini Vision)
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key_here
LOCAL_LLM_URL=http://localhost:5001

# Shopping Advisor
SERPAPI_KEY=your_serpapi_key_here
```

---

### Step 4: Python AI Subsystem Setup
1. Navigate to the `ai` directory and configure virtual environment:
```bash
cd ../ai
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```
*(Verify Python execution with `python ranker.py`)*

---

### Step 5: Frontend Configuration
1. Navigate to frontend directory:
```bash
cd ../stylemate-frontend
npm install
```

---

### Step 6: Launch Development Servers
Run the servers concurrently in separate terminal panes:

**Terminal 1 — Express Backend:**
```bash
cd stylemate-backend
npm run dev
# Server running at http://localhost:5000
```

**Terminal 2 — Vite React Frontend:**
```bash
cd stylemate-frontend
npm run dev
# Web application live at http://localhost:5173
```

---

## 🔌 API Reference Guide

All endpoints under `/api` (except `/api/auth/register` and `/api/auth/login`) require Bearer JWT authorization header:
`Authorization: Bearer <TOKEN>`

| Domain | Method | Endpoint | Description |
|---|---|---|---|
| **Authentication** | `POST` | `/api/auth/register` | Register new user account |
| | `POST` | `/api/auth/login` | Authenticate & retrieve JWT token |
| | `GET` | `/api/auth/me` | Fetch authenticated user profile |
| **Wardrobe Studio** | `GET` | `/api/clothing` | List user wardrobe with category/status filters |
| | `POST` | `/api/clothing` | Add item with photo (multipart/form-data) |
| | `PUT` | `/api/clothing/:id` | Update garment metadata or laundry status |
| | `DELETE` | `/api/clothing/:id` | Remove garment from wardrobe |
| | `POST` | `/api/clothing/analyze` | AI image analysis via Gemini Vision |
| **AI Stylist** | `POST` | `/api/recommendations` | Generate scored outfits for weather & occasion |
| | `POST` | `/api/recommendations/history` | Log worn outfit to user history |
| | `GET` | `/api/recommendations/history` | Retrieve user outfit wear timeline |
| **Feedback Loop** | `POST` | `/api/feedback` | Submit 1-5 star rating & qualitative feedback |
| | `GET` | `/api/preferences` | Fetch computed user style preference vectors |
| | `PUT` | `/api/preferences` | Manually adjust style preferences |
| **Twinning** | `POST` | `/api/twinning/create` | Create real-time 6-char session code |
| | `POST` | `/api/twinning/join` | Join partner session using code |
| | `POST` | `/api/twinning/generate` | Synthesize coordinated couple outfits |
| | `GET` | `/api/twinning/:sessionCode` | Poll session status and coordinated pairs |
| **Capsule Travel** | `POST` | `/api/capsule/plan` | Generate luggage capsule & daily itinerary |
| | `GET` | `/api/capsule/trips` | View saved trip capsules |
| **Wardrobe Gaps** | `GET` | `/api/gap-analysis` | Audit missing aesthetic & functional wardrobe pieces |
| **Shopping** | `GET` | `/api/shopping/recommendations` | Fetch targeted garments via SerpAPI |
| **Weather** | `GET` | `/api/weather` | Current weather and 7-day forecast telemetry |
| **Stylist Chat** | `POST` | `/api/chat` | Conversational styling advice & wardrobe Q&A |

---

## 🎯 System Design & Engineering Talking Points

StyleMate was designed with rigorous software architecture principles to excel in engineering design reviews:

### 1. Hybrid AI vs. Pure LLM Architecture
- **Latency, Cost & Hallucination Control**: Asking an LLM to combine 50+ wardrobe items consumes heavy prompt tokens, adds seconds of latency, and risks hallucinating garments the user doesn't own.
- **StyleMate's Solution**: Layer 1 generates valid outfits deterministically (with smart footwear fallback and bundled accessories). Layer 2 scores all candidates in a single batch `predict_proba()` call using the `v2_polyvore` `HistGradientBoostingClassifier` trained on 20,000 real Polyvore outfits. Layer 3 (Gemini Vision) is reserved strictly for garment photo tagging and reviewing the **#1 curated outfit's** actual photos.

### 2. Subprocess IPC & Fault Isolation
- Node.js invokes Python pipelines via the centralized `utils/pythonRunner.js`.
- **EPIPE & Zombie Prevention**: Configured with a strict **60-second `SIGKILL` timeout guard** (to accommodate optional Multimodal Vision API calls), stdin `EPIPE` error handlers, and JSON stdio pipes ensuring the Express event loop remains unblocked.

### 3. High-Performance Front-End Code Splitting
- Uses dynamic route-level splitting with `React.lazy` and `React.Suspense`.
- Keeps initial bundle footprint to **197 KB**, enabling instant Time-to-Interactive (TTI) on mobile cellular connections.

### 4. Database Indexing & Scalability
- Wardrobe filtering operations execute compound B-Tree index scans (`userId` + `status`, `userId` + `category`), avoiding table scans as wardrobe sizes grow into thousands of items per active user.

---

## 📄 License & Attribution

Distributed under the MIT License. Developed with precision by the StyleMate Engineering Team.
