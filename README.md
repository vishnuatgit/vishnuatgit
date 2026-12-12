# Chandana Vishnu Jayanth

B.Tech Computer Science and Engineering (AI/ML) student focused on backend development, data pipelines, and applied machine learning. As an AI & ML intern at VSC DigiTech, I built a five-module sales and marketing intelligence platform on 33 months of e-commerce data covering 36,893 customers.

[Portfolio](https://vishnuatgit.github.io) | [LinkedIn](https://linkedin.com/in/vishnujayanth) | [Email](mailto:jayanthvishnu9@gmail.com)

---

## Projects

### [ArchLens](https://github.com/vishnuatgit/ArchLens)
*FastAPI, SQLAlchemy, Alembic, httpx, SQLite, PostgreSQL, Docker* · [Live demo](https://archlens-xhxr.onrender.com) · [Case study](https://vishnuatgit.github.io/projects/archlens.html) ([PDF](https://vishnuatgit.github.io/pdf/archlens-case-study.pdf))

Scores any public GitHub repo's engineering health from 0 to 100 across seven dimensions and checks its dependencies for known vulnerabilities (OSV.dev), as a web app, REST API, CLI and GitHub Action. Load-tested with Locust, and its scores are checked in CI against 13 recorded repositories (every mature library ranks above every toy repo); security-reviewed, supply-chain hardened, and run over the 500 most-starred Python repositories; 526 tests, CI on SQLite and PostgreSQL; installable with `pipx install archlens-cli`, and its GitHub Action is [on the Marketplace](https://github.com/marketplace/actions/archlens-health-check).

### [DeepBell](https://github.com/vishnuatgit/DeepBell)
*FastAPI, LangChain, LLM APIs (Gemini, Groq, Ollama), scikit-learn, Prometheus, Grafana, SQLite, Docker* · [Live demo](https://deepbell.onrender.com) · [Case study](https://vishnuatgit.github.io/projects/deepbell.html) ([PDF](https://vishnuatgit.github.io/pdf/deepbell-case-study.pdf))

A self-monitoring SRE lab in FastAPI: it flags CPU and memory anomalies with an Isolation Forest, fires alert rules, traces each incident to a likely cause, writes incident reports with an LLM via LangChain (Gemini, Groq or a local model; a built-in template without a key), exports Prometheus metrics and rolls back SQLite snapshots. A seeded benchmark of the real detector found 0 false incidents and 4 s detection and now gates CI, and a deterministic faithfulness evaluator checks each AI-written report against its incident record. 228 tests, CI passing; installable as a FastAPI library with `pip install "deepbell[fastapi]"`.

### [SupplyTrace](https://github.com/vishnuatgit/SupplyTrace)
*Python, FastAPI, scikit-learn, Pandas, NumPy, SQLAlchemy, Docker* · [Live demo](https://supplytrace-fkpq.onrender.com) · [Case study](https://vishnuatgit.github.io/projects/supplytrace.html) ([PDF](https://vishnuatgit.github.io/pdf/supplytrace-case-study.pdf))

An ML data pipeline that validates supplier XML invoices, flags duplicate invoices, routes doubtful ones to a review queue with reviewer history and a vendor directory, and adds an experimental Random Forest risk score. Its rules are evaluated on 1,069 labelled invoices (precision and recall 1.0) and its duplicate detection on 520 pairs, both in CI; 28.9 invoices/s (p95 48 ms) in a local benchmark; security-reviewed, XXE-safe parsing and rate-limited; 324 tests, CI passing; command-line validator via `pipx install supplytrace`.

### [OfferSeal](https://github.com/vishnuatgit/OfferSeal)
*FastAPI, Ed25519 (JWS), pypdf, Tesseract OCR, Docker* · [Live demo](https://offerseal.onrender.com) · [Case study](https://vishnuatgit.github.io/projects/offerseal.html) ([PDF](https://vishnuatgit.github.io/pdf/offerseal-case-study.pdf))

Proof that a job or internship offer is real, for both sides of hiring, built first for India. **For companies:** publish your signing keys and official hiring channels in a `hiring.json` on your own website, seal offer letters as signed QR codes (one at a time or up to 200 from a CSV), and screen CVs blind. **For students and freshers:** scan a letter's QR code to see who signed it and whether it was changed; unsigned offers, even screenshots in Hindi or Hinglish, get 21 checks that quote the words behind them, and it never calls a company a fraud. Also a CV check, a month-by-month calendar of free internships and fellowships open to students in India that narrows to a chosen graduation year, Hindi pages, and recruiter lists with posters for placement cells. Gated in CI on a synthetic set (32/32 scams flagged, 0/28 false alarms) and 28 signed-letter attack tests; 1,230 tests, open source; installable with `pip install offerseal`.

### [SANKET](https://github.com/sukanya-2006/SANKET) · Smart India Hackathon 2026
*FastAPI, Groq LLM, scikit-learn, Supabase* · [Live prototype](https://sanket-frontend.onrender.com)

An early-warning system that triages safety incident reports for serious-injury and fatality precursors. As team lead of Signal-0 (a team of six), I owned evaluation and integration (64 of 131 commits across all branches): I built a cross-validated harness comparing an LLM classifier with a TF-IDF baseline (baseline F1 0.754 ± 0.077, 5-fold, on 114 of 173 gold-labelled reports), found and fixed a leaked train/test split and prompt contamination, and rewrote the labelling rubric.

---

## Technical Skills

- **Languages:** Python, JavaScript, SQL, C, Java (basic)
- **Backend & Full-Stack:** FastAPI, Flask, REST APIs, SQLAlchemy, Alembic, httpx, asyncio
- **Machine Learning & Data:** scikit-learn, Pandas, NumPy, LangChain, feature engineering
- **Databases, Infra & Testing:** PostgreSQL, SQLite, Docker, GitHub Actions, Prometheus, Grafana, pytest, Locust, Ruff
