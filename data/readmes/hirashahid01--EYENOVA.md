# EyeNova AI

AI-assisted, web-based **preliminary eye-screening** application built with Python and Streamlit.

> **Disclaimer.** EyeNova AI provides preliminary vision screening for educational and informational purposes.
> It does not diagnose eye diseases or provide a confirmed glasses prescription. It does not replace professional
> eye examinations. Results may be affected by device quality, brightness, screen calibration and testing conditions.

## Features

| Module | What it does |
|---|---|
| Screen calibration | Match a bank card (85.60 mm) → CSS pixels per millimetre; optional 10 cm ruler check |
| Patient intake | Clinical history: demographics, symptoms, ocular/medical/family history, correction; history-based clinical reminders |
| Distance visual acuity | ETDRS method: crowded 5-optotype Tumbling-E lines, RE/LE/BE, 1.0 → −0.1 logMAR, letter-by-letter scoring, pinhole retest, logMAR/Snellen/decimal |
| Near vision | N-notation reading card (N48–N5) at 40 cm, M-units and logMAR equivalents |
| Colour vision | 8 **original** Ishihara-style plates generated on Machado (2009) dichromat confusion lines (2 control, 4 red-green, 2 blue-yellow) |
| Amsler grid | 20×20 grid sized to 1°/square, per-eye questionnaire, region marking, urgent warnings |
| Astigmatism | Clock-dial chart, darker-meridian reporting (no prescription) |
| Contrast sensitivity | Pelli-Robson-style triplets, gamma-correct 8-bit contrast, reports the contrast actually displayed |
| Screen distance | MediaPipe Face Landmarker **in the browser**, iris-based distance, calibration, too-close warning |
| Blink tracker | Eye Aspect Ratio blink detection, blink rate, 20-20-20 reminders |
| Results & PDF report | Laboratory-style investigation table (result, unit, reference interval, Normal/Borderline/Abnormal flag), interpretation and recommendations; hospital-style **PDF medical report** marked "AI generated". No invented health score |
| History | Guest history in browser `localStorage`, or account history in SQLite; charts, comparison, deletion |
| Accounts | Registration with consent, PBKDF2-SHA256 password hashing, account deletion |

**No glasses prescriptions:** there is no validated way to derive SPH/CYL/AXIS from a screen test, so EyeNova
deliberately does not produce them.

## Quick start (Windows, PowerShell)

```powershell
cd EyeNova_AI
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Or run `setup.ps1` once, then `run.ps1`. On macOS/Linux: `bash run.sh`.

The app opens at <http://localhost:8501>. Camera features need `localhost` or HTTPS and an internet connection
the first time (to download the MediaPipe library and face model).

## Project structure

```
EyeNova_AI/
├── app.py                 # entry point: navigation, sidebar, global state
├── app_pages/             # 18 pages (Streamlit st.navigation)
├── components/            # UI system, SVG stimuli, CCv2 components (camera, localStorage, keyboard)
├── models/                # screening engines: calibration, acuity, colour, Amsler, astigmatism, contrast, report
├── database/db.py         # SQLite schema and queries
├── utils/                 # plate generator (OpenCV), security, session state, history helpers
├── config/settings.py     # constants and legal text
├── assets/                # logo, CSS design system
├── tests/                 # 119 pytest tests (unit + headless AppTest UI tests)
├── docs/                  # technical docs, testing report, deployment, project plan
└── .streamlit/config.toml # theme and server settings
```

(The pages folder is `app_pages/` rather than `pages/` because Streamlit's legacy auto-discovery of `pages/`
conflicts with `st.navigation`.)



## Artificial intelligence (Python, `ai/` package)
| Model | Technique | Where to see it |
|---|---|---|
| Bayesian adaptive acuity (QUEST+) | Bayesian inference, expected-entropy stimulus selection | Visual acuity → Test method → *AI adaptive*; AI Lab |
| Clinical NLP | Phrase matching, spelling correction, NegEx negation, triage rules | Patient intake free text; AI Lab |
| Referral model | scikit-learn: logistic regression / random forest / gradient boosting, cross-validation, calibration, explanations | AI Lab → Referral ML (trains on real clinician labels) |
| Camera check | OpenCV: lighting, glare, focus, face detection | AI Lab → Camera check |

Simulation benchmark (150 virtual observers): QUEST+ RMSE 0.037 vs ETDRS chart 0.065 logMAR, 23.8 vs 34.3 letters.
NLP held-out set: F1 0.92, triage accuracy 75%. Details and limits: `docs/AI_MODELS.md`.

## Production / industry features
| Area | What is included |
|---|---|
| Data protection | Encryption at rest (Fernet), hashed passwords, consent, retention policy, export/erasure |
| Access control | Staff accounts with roles (admin, clinician), 30-min idle timeout, lockout after 5 failed logins |
| Audit | Append-only audit log of sign-ins, record views, downloads, deletions, exports, admin changes |
| Clinical validation | In-app study module: clinician reference entry, Bland–Altman, sensitivity/specificity (Wilson CI), kappa, CSV export |
| Result quality | Reliability rating (High/Medium/Low) per session, on screen and in the PDF |
| Operations | Dockerfile, docker-compose, `.env.example`, GitHub Actions CI, backup script, rotating logs, optional SMTP alerts |
| Regulatory docs | `docs/REGULATORY.md`, `docs/RISK_MANAGEMENT.md`, `docs/SECURITY.md`, `docs/VALIDATION_PROTOCOL.md`, `docs/OPERATIONS.md` |

> Not clinically validated or regulator-cleared. Use the validation module and protocol to run a clinical study.

## Documentation

- [docs/TECHNICAL.md](docs/TECHNICAL.md) — architecture and the science behind each test
- [docs/TESTING_REPORT.md](docs/TESTING_REPORT.md) — what was tested and results
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) — GitHub and Streamlit Community Cloud deployment
- [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) — phase plan and schedule
- [docs/LIMITATIONS.md](docs/LIMITATIONS.md) — known limitations
- [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) — colours, fonts, components and page themes

## License

MIT for the code. Plates and graphics are original EyeNova artwork generated by the code.

## Deploy on Streamlit Community Cloud
1. Sign in at [share.streamlit.io](https://share.streamlit.io) with GitHub and click **Create app → Deploy a public app from GitHub**.
2. Repository `hirashahid01/EYENOVA`, branch `main`, main file `app.py`.
3. **Advanced settings:** Python **3.12**, and paste the secrets from `.streamlit/secrets.toml.example` with your own values.
4. Click **Deploy**. The first build takes a few minutes.

Notes: Community Cloud storage is temporary, so saved records are cleared when the app restarts or sleeps;
the administrator is re-created from the secrets at every start. Use the public site for demonstration,
not for real patient data.
