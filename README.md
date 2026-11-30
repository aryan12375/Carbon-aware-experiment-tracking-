# EcoTrack: Carbon-Aware Experiment Tracking

**EcoTrack** is an experiment tracker that treats carbon like a hyperparameter. Besides logging emissions, it can pause training when the grid is carbon-heavy, gate quantization automatically, and produce compliance reports (SEBI BRSR / EU CSRD).

---

## Why I built this

I built this for environmental reasons. Training models uses a lot of energy, and I wanted that cost to sit right next to accuracy when comparing runs.

## Key Features

### 1. "Green-Pause" Scheduler
Carbon-aware training controller that monitors live grid intensity via **ElectricityMaps API**.
- **Auto-Pause**: Automatically pauses CUDA training jobs when the grid exceeds a dirty intensity threshold.
- **Auto-Resume**: Resumes training when renewable energy peaks (e.g., solar midday).
- **Cross-Platform**: Thread-safe implementation with SIGSTOP/SIGCONT support.

### 2. AI Nutrition Label (Compliance)
Standardized sustainability metadata "baked" into model files.
- **Reporting**: Generates professional PDF labels aligned with **SEBI BRSR Principle 6** and **EU CSRD ESRS E1**.
- **Metadata**: Embeds carbon ratings (A–F), GPU ancestry, and energy debt directly into `.pt` or `.safetensors` files.

### 3. Automatic Quantization Gating
Enforces energy-efficient model deployments in CI/CD.
- **Architecture Probing**: Automatically determines if INT8 or INT4 quantization preserves accuracy (ResNet vs Transformer).
- **Verdict Engine**: Forces quantization gating if energy savings >40% and accuracy retention >98%.

### 4. Transfer Learning Matchmaker
Prevents compute waste by suggesting fine-tuning over training from scratch.
- **Model Zoo Matching**: Semantic search across experiment history to find model "twins".
- **Carbon Saving**: Estimates up to 80% CO₂ reduction by reusing weights.

---

## Project  Structure

```
Carbon-aware-experiment-tracking/
├── backend/                  # FastAPI + SQLAlchemy
│   ├── app/
│   │   ├── services/         # Scheduler, Nutrition, Quantization logic
│   │   ├── api/v1/           # High-precision endpoints
│   │   └── models/           # SQLite / Postgres ORM
│   └── seed_db.py            # Demo data generation script
├── frontend/                 # Vite + Chart.js + Lucide
│   └── src/                  # Dark-mode sustainability dashboard
├── tracker/                  # Python Client
│   └── tracker_utils.py      # GreenPauseContext & CodeCarbon wrapper
└── .gitignore                # Security-first excludes
```

---

## Quick Start

### 1. Backend Setup
```bash
cd backend
python -m venv venv
# Activate venv: .\venv\Scripts\activate (Windows) or source venv/bin/activate (Linux)
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
> **Seed Demo Data**: Run `python seed_db.py` to populate your dashboard with high-quality experiment data.

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
👉 Access Dashboard: [http://localhost:5173](http://localhost:5173)

---

## Tests

From the repository root, with the backend environment activated, run:

```bash
cd backend
python -m pytest test_api.py -v
cd ..
python -m pytest tracker/test_gate.py -v
```

## Green Gate CI

The workflow in `.github/workflows/green-gate.yml` expects an Actions repository
variable named `ECOTRACK_TRAIN_COMMAND`. Set it to the project-specific training
command that uses `tracker/tracker_utils.py` and writes `emissions/run_*.json`.
The CO2Signal and Electricity Maps secrets remain optional because the tracker has
an offline fallback.

---

## Compliance Standards
EcoTrack is built to satisfy international sustainability disclosure requirements:
- **Scope 2 Reporting**: Indirect emissions from purchased electricity for compute.
- **SEBI BRSR**: Principle 6 Section C (Environment).
- **EU CSRD**: ESRS E1 Climate Change requirements for Scope 2 reporting.

---

## Developer
**Aryan** ([@aryan12375](https://github.com/aryan12375))
MIT Manipal, Karnataka

No license file is included in this repository copy.
