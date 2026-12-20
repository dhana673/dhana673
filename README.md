# Hi, I'm Dhanush Rentala 👋

**Python Full Stack Developer** · Hyderabad, India

I build production backends and AI-powered document pipelines with Django, FastAPI, and React. I've shipped 8 real-world applications covering payments, real-time systems, and LLM-based data extraction. I'm currently open to **Backend / Full Stack Developer** roles.

---

## 🚀 Featured Projects

### Tabulator: Health-Insurance Claim Adjudication Platform
**Stack:** FastAPI · React · SQLAlchemy · Alembic · Azure OpenAI · Azure Document Intelligence · Ollama · JWT
- **Problem:** Manual review of hospital bills and claim documents is slow and error-prone.
- **Solution:** Automated document intake, OCR, page classification (scikit-learn), and line-item bill extraction with Azure OpenAI vision, plus ICD-10 matching, tariff checks, and copay/deductible calculation.
- **Impact:** Role-based workflows for 5 user roles, real-time edit locks for shared claims, and Locust load tests across every API endpoint.
- 🔒 Company project (private)

### MERI: Medical Examination & Lab Report Intelligence
**Stack:** Flask · JavaScript · Azure OpenAI · Azure Document Intelligence · Ollama · JWT
- **Problem:** Underwriters manually key data from medical exam and lab-report PDFs.
- **Solution:** A hybrid extraction pipeline (layout analysis, vision LLM, and local LLMs) with rule-based cleanup and an LLM audit that flags missing or wrong values.
- **Impact:** Extracts **100+ fields** per document, with a regression harness that scores extraction accuracy.
- 🔒 Company project (private)

### Kalase: Live Audio/Video Social & Gaming Platform
**Stack:** Django · Channels · Redis · Celery · MySQL · Razorpay · Cashfree · Docker · AWS
- **Problem:** Real-time social rooms need low-latency chat, presence, and in-app payments.
- **Solution:** WebSocket consumers for chat, audio/video rooms, and gifting; a coin-based virtual economy; and Teen Patti and Ludo game modules.
- **Impact:** JWT-based RBAC across 5 roles, async jobs with Celery, deployed on AWS with Docker, Gunicorn, and Daphne.

### CV Extraction: Resume Parsing Platform
**Stack:** FastAPI · React Native · pdfplumber · Tesseract OCR · spaCy · Ollama (Qwen2.5-VL)
- **Problem:** Resumes come in messy multi-column, scanned, and image formats.
- **Solution:** A layout-aware parser with OCR for scanned pages, spaCy NER for contact details, and a vision-LLM fallback when OCR confidence is low.
- **Impact:** Converts PDF and image CVs (up to 20 MB) into structured JSON, with an editable review screen.

---

## 🛠️ Technical Skills

**Languages:** Python · JavaScript · SQL

**Backend:** Django · DRF · FastAPI · Flask · Django Channels · Celery · APScheduler · SQLAlchemy · Alembic

**Frontend & Mobile:** React.js · React Native (Android) · HTML5 · CSS3

**Databases:** MySQL · PostgreSQL · SQLite · Redis

**AI, ML & OCR:** Azure OpenAI · Azure Document Intelligence · Ollama (Mistral, Llama 3, Qwen2.5-VL) · scikit-learn · sentence-transformers · spaCy · Tesseract · RapidOCR

**Cloud & DevOps:** AWS (EC2, S3) · Docker · Gunicorn · Uvicorn · Daphne · Git · GitHub

**Auth & Payments:** JWT · OTP Auth · RBAC · Razorpay · Cashfree

**Testing & Tools:** Postman · Locust · Selenium · pywinauto · Figma

---

## 💼 Experience

- **Python Full Stack Developer @ Square Business Services** *(Jun 2026 – Present)*: Building AI-powered insurance claim adjudication and medical-report extraction platforms with Azure OpenAI, OCR, and local LLMs.
- **Python Backend Developer @ PS Software Solutions** *(Nov 2025 – Jun 2026)*: Delivered 4 production Django backends with real-time WebSockets, Razorpay and Cashfree payment integration with signature verification, and Celery-scheduled billing.
- **Mobile App Developer Intern @ Ekhie Digital** *(May 2025 – Oct 2025)*: Fully automated a twice-daily manual reporting task (VPN, portal login, report download, email) with fault-tolerant retries and a React Native control app.

---

## 📫 Connect

[Email](mailto:dhanushrentala673@gmail.com)
