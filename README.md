<p align="center">
  <img src="assets/branding/banner.svg" alt="VANGUARD SME SUITE â€” ATTACK-SURFACE MONITORING" width="100%"/>
</p>

<p align="center">
  <a href="#problem-statement">Problem</a> Â·
  <a href="#proposed-solution">Solution</a> Â·
  <a href="#core-capabilities">Capabilities</a> Â·
  <a href="#system-architecture">Architecture</a> Â·
  <a href="#installation">Installation</a> Â·
  <a href="#testing--evaluation">Testing</a> Â·
  <a href="#security-considerations">Security</a>
</p>

---

**VANGUARD SME SUITE** â€” Unified FastAPI + Next.js security console aggregating 5 threat scanners.


## Problem Statement

Small and medium enterprises lack unified visibility across email phishing, payment fraud, exposed ports, malware uploads, and malicious URLs.

## Proposed Solution

Vanguard aggregates 5 scanning engines into a single authenticated Next.js + FastAPI console, pairing deterministic rules with tree-based ML classifiers and MITRE ATT&CK tagging.

---

## Core Capabilities

- 5 integrated scanners: Email Phishing (SPF/DKIM/DMARC + RF), UPI Fraud (GB), Network Anomaly (IsolationForest), File Scanner, and URL Reputation
- Explainable `ResultCard` separating heuristic findings from ML probabilities and feature importances
- Dynamic security posture score and MITRE ATT&CK technique correlation

---

## System Architecture

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="VANGUARD SME SUITE System Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
  Next[Next.js 14 Console] --> API[FastAPI RBAC & API]
  API --> Rules[SPF/DKIM/DMARC & ClamAV]
  API --> ML[RF + GradientBoosting + IsoForest]
  Rules & ML --> MITRE[MITRE ATT&CK Posture]
```

---

## Technology Stack

TypeScript, Next.js 14, Python 3.12, FastAPI, Scikit-Learn, SQLAlchemy, Docker

---

## Installation

```bash
git clone https://github.com/nayefsiddique-eng/Vanguard-SME-Security-Suite.git
cd Vanguard-SME-Security-Suite/backend && pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
# Frontend: cd ../frontend && npm install && npm run dev
```

See [`.env.example`](backend/.env.example) for required environment variables and [`CONTRIBUTING.md`](CONTRIBUTING.md) for development guidelines.

## API & Interactive Documentation

When running locally, interactive OpenAPI / Swagger documentation is served at `http://127.0.0.1:8000/docs`.

---

## Testing & Evaluation

- **Integration Suite:** `cd backend && python -m pytest -q test_main.py` using disposable SQLite storage and deterministic demo scan profiles.

---

## Security Considerations

Live network scans only accept IPv4 targets explicitly listed in `APPROVED_NETWORK_TARGETS` (empty by default). File uploads are capped at 10 MiB.

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and disclosure practices.

## Known Limitations

Live malware scanning requires a local ClamAV signature database at `/var/lib/clamav`.

## Roadmap

- Scheduled recurring attack-surface posture snapshots
