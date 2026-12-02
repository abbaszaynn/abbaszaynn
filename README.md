# Hi, I'm Zain Abbas

**Full-stack and AI engineer.** I build production web platforms and applied machine-learning systems, from the
database and API to the model and the interface people use. I have published at IEEE (explainable multilingual NLP)
and built systems for real organisations: a mining group's live website and internal operations platform, an
AI content-moderation dashboard, and a satellite-based disaster early-warning prototype.

<p>
  <a href="https://abbaszayn.vercel.app"><img src="https://img.shields.io/badge/Portfolio-abbaszayn.vercel.app-4f46e5?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/zain-abbas1"><img src="https://img.shields.io/badge/LinkedIn-zain--abbas1-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:abbaszayn827@gmail.com"><img src="https://img.shields.io/badge/Email-abbaszayn827%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.researchgate.net/profile/Zain-Abbas-30"><img src="https://img.shields.io/badge/ResearchGate-Zain_Abbas-00CCBB?style=flat-square&logo=researchgate&logoColor=white" alt="ResearchGate" /></a>
</p>

**What I work on:** Next.js / TypeScript product engineering · Python ML (Transformers, gradient boosting, Gaussian processes) ·
LLM agents and automation · PostgreSQL and Supabase backends · geospatial and Earth-observation data.

---

## Featured projects

### Sentinel GB: AI hate-speech monitoring
Multi-agent pipeline around a fine-tuned **XLM-RoBERTa** classifier for English, Urdu and Roman Urdu. It checks for
sarcasm, detects coordinated campaigns, maps content to PPC/PECA legal provisions, and sends every escalation to a
human review queue: no agent takes enforcement action on its own. Builds on my IEEE Access paper.

`Next.js` `TypeScript` `FastAPI` `PyTorch` `Transformers` `LangGraph` `SHAP` `LIME` `Docker`
&nbsp;·&nbsp; [**Live dashboard**](https://mustdashboard.vercel.app) · [Frontend](https://github.com/abbaszaynn/DASHBOARD_MUST) · [Backend](https://github.com/abbaszaynn/MUST-Backend) · [Paper (IEEE Access)](https://doi.org/10.1109/ACCESS.2025.3629527)

### GB Mines & Minerals: corporate and investor website
Live website for a Gilgit-Baltistan mining group, with interactive concession maps, 3D visuals, an investor desk and
a full SEO setup (sitemap, IndexNow, `llms.txt`). Investor and contact enquiries are wired into the operations
platform below.

`Next.js` `TypeScript` `Tailwind CSS` `Three.js` `MapLibre` `Leaflet` `GSAP` `Vercel`
&nbsp;·&nbsp; [**gbmines.com**](https://gbmines.com) · [Code](https://github.com/abbaszaynn/mining_universe)

### Durr & Zircon Operations Platform
Internal operations system built for the same group. Photographed government letters go through **English + Urdu OCR** and become
owned, deadline-tracked tasks with automatic escalation. It also includes an investor CRM with lead scoring,
watermarked expiring data-room links, an AES-256 document vault, PostgreSQL row-level security, mandatory 2FA and a
tamper-evident audit trail.

`Next.js 15` `TypeScript` `PostgreSQL 16` `Tesseract.js` `Docker Compose` `Caddy` `Ollama`
&nbsp;·&nbsp; [Code](https://github.com/abbaszaynn/automation_mining)

### NIGAH (نگاہ): glacial-lake flood and landslide early warning
Prototype for Gilgit-Baltistan. It tracks glacial-lake area from Sentinel-1/2 and Landsat imagery with back-tested
alert tiers, models landslide susceptibility along the Karakoram Highway (LightGBM, spatial cross-validation, SHAP),
triages Urdu/English field reports, and issues OASIS CAP 1.2 alerts to a dashboard and Telegram.

`Python` `Google Earth Engine` `LightGBM` `scikit-learn` `SHAP` `Transformers` `Streamlit`
&nbsp;·&nbsp; [Code](https://github.com/abbaszaynn/NIGAH)

### CO2 backfill ML: finding the optimal CO2 injection from small lab data
Gaussian-process models (plus seven benchmarks) that predict the porosity of CO2-treated gold-tailings cement backfill
and locate the injection time that minimises it, with uncertainty. Includes a fully reproducible paper pipeline and
a Streamlit app for lab engineers. Manuscript submitted to the *Journal of Cleaner Production*.

`Python` `scikit-learn` `XGBoost` `SciPy` `Streamlit` `Docker`
&nbsp;·&nbsp; [Code](https://github.com/abbaszaynn/CO2-backfill-ML)

### CraveAI: AI character chat app
Cross-platform Flutter app (Android, iOS, web) with LLM chat through OpenRouter, ElevenLabs voice, AI image
generation, and a Supabase backend with Google sign-in, guest mode and per-user usage limits.

`Flutter` `Dart` `GetX` `Supabase` `OpenRouter` `ElevenLabs`
&nbsp;·&nbsp; [Code](https://github.com/abbaszaynn/Virtual_Girlfriend)

**Also built:** a camp-management platform. I moved its web app off a no-code builder (Lovable) onto Next.js and
merged it with the React Native mobile app on a single Supabase PostgreSQL backend.

---

## Publications

- **An Explainable AI-Based Framework for Multilingual Hate Speech Detection.** *IEEE Access*, 2025.
  [doi:10.1109/ACCESS.2025.3629527](https://doi.org/10.1109/ACCESS.2025.3629527)
- **Learning the optimal CO2 injection for gold tailings-based cement paste backfill from small laboratory data.**
  Submitted to the *Journal of Cleaner Production*. [Code and data](https://github.com/abbaszaynn/CO2-backfill-ML)

---

## Tech stack

| Area | Tools |
|---|---|
| Languages | TypeScript, JavaScript, Python, Dart, SQL, C++ |
| Frontend | Next.js, React, React Native, Flutter, Tailwind CSS, Three.js |
| Backend & data | Node.js, FastAPI, PostgreSQL, Supabase, Firebase |
| AI / ML | PyTorch, Hugging Face Transformers, scikit-learn, LightGBM, XGBoost, SHAP, LIME, LangGraph |
| Geospatial | Google Earth Engine, MapLibre, Leaflet, Folium |
| Infra | Docker, Vercel, GitHub Actions, Caddy, Linux |

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,dart,nextjs,react,flutter,tailwind,nodejs,fastapi,postgres,supabase,firebase,pytorch,docker,vercel,githubactions,linux" alt="TypeScript, JavaScript, Python, Dart, Next.js, React, Flutter, Tailwind, Node.js, FastAPI, PostgreSQL, Supabase, Firebase, PyTorch, Docker, Vercel, GitHub Actions, Linux" />
</p>

---

## Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/abbaszaynn/abbaszaynn/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/abbaszaynn/abbaszaynn/output/snake-light.svg" />
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/abbaszaynn/abbaszaynn/output/snake-light.svg" />
</picture>
