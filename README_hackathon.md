# Cyber Incident Response AI — Hackathon Executive README

## Executive Summary
- Purpose: Offline, auditable agentic system that ingests SIEM/EDR logs, detects anomalies, correlates incidents, ranks fidelity, and auto-generates response playbooks using local LLMs.
- Value: Reduce MTTD/MTTR, cut analyst fatigue, and provide consistent, verifiable responses suitable for regulated banking environments.

---

## One-Page Architecture (visual)
```
[SIEM/EDR/File/Webhook]
     → Ingestion (`ingestion/`) → Standardization → Storage (Parquet / ES)
     → Feature Extraction (tsfresh) → Anomaly Detection (PyOD)
     → UEBA Correlation → Fidelity Ranking → Playbook Generation (Ollama)
     → API (FastAPI) / UI
```

Key components (one-line):
- Ingestion: `ingestion/log_parser.py`, `ingestion/elastic_connector.py` (bulk & streaming)
- Feature & ML: `scripts/extract_tsfresh.py`, `correlation/anomaly_detector.py` (PyOD)
- UEBA & Correlation: `correlation/ueba_analyzer.py`, `correlation/correlation_engine.py`
- AI Engine: `ai_engine/llm_handler.py`, `ai_engine/langgraph_workflow.py`
- Response: `response/playbook_generator.py`, `response/executor.py`
- API: `api/main.py`, `api/auth.py`

---

## Demo (2–3 minute scripted steps)
1. Start local services:
```powershell
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
# Ensure Ollama is running and model pulled: ollama list
```
2. Ingest sample alert:
```bash
curl -X POST http://localhost:8000/alerts/ingest -H 'Content-Type: application/json' -d @sample_alert.json
```
3. Observe pipeline outputs:
- `output/alerts_with_anomalies.csv` (anomaly scores)
- `output/correlated_incidents.csv` (UEBA grouping)
- `output/ranked_incidents.csv` (fidelity scores)
- `output/incident_playbooks.json` (generated playbook)
4. Verify offline operation:
```bash
python scripts/verify_offline.py --monitor 20
# or on Windows: run `netstat -ano | findstr ESTABLISHED` while demo runs
```

---

## Verification Checklist (quick)
- Local LLM: run `ollama list` and sample inference via `python -m ai_engine.llm_handler --test`.
- PyOD: `python scripts/anomaly_detection.py --sample` produces anomaly column.
- tsfresh: `python -m scripts.extract_tsfresh --input data/sample.parquet` outputs features CSV.
- ES ingest: `python -c "from ingestion.elastic_connector import bulk_index; bulk_index('alerts',[{'alert_id':'t1','message':'test'}])"` then query local ES.
- No egress: `python scripts/verify_offline.py --monitor 30`.

---

## Key Metrics to Present
- MTTD: baseline → target (e.g., 12 min → 2–3 min)
- MTTR: baseline → target (e.g., 45 min → 10–15 min)
- Alert noise reduction: % reduction (target 50–70%)
- False positive rate: % reduction (target 30–50%)
- Playbook execution success: % of auto-executed actions that matched human-approved remediation

Include `output/performance_benchmark.csv` for measured numbers.

---

## Technology & Rationale (concise)
- PyOD: unsupervised anomaly detection — avoids labeled-data dependency.
- tsfresh: rich time-series features to improve detection signal.
- Elasticsearch client: local indexing, flexible query for SOC analysis.
- LangChain / LangGraph: orchestrate multi-step agentic workflows and retries.
- FastAPI: lightweight local API for ingestion and UI integration.
- HuggingFace Transformers (local): structured NLP tasks (entity extraction) without external calls.
- Ollama (local): offline LLM for playbook generation and reasoning; fallback to smaller models (7B) when resource-constrained.

Decisions: choose local-first tools to guarantee zero external data transfer and auditability.

---

## Fidelity Ranking (summary)
Scoring factors (example weights):
- anomaly_confidence (40%)
- cross_source_corroboration (30%)
- historical_accuracy (20%)
- llm_confidence (10%)

Threshold policy:
- >=0.85: auto-execute (logged + dry-run available)
- 0.65–0.84: analyst approval required
- <0.65: advisory only

File: `scripts/fidelity_ranking.py` (entry point for ranking logic).

---

## Risks, Constraints & Mitigations
- Risk: large LLM resource needs → Mitigation: smaller-model fallback, prompt engineering, distillation
- Risk: drift in baselines → Mitigation: scheduled re-baselining and windowing
- Constraint: offline-only → Mitigation: bundle model weights and offline intelligence datasets

---

## 60–90s Demo Script (what to say)
1. Problem & constraint: banks need offline, auditable automation.
2. Show ingestion → anomaly → correlation → ranked incident → LLM playbook (open `incident_playbooks.json`).
3. Run `scripts/verify_offline.py` to show no external calls.
4. Show metrics CSV and call out target improvements.

---

## Ask (what we need next)
- Pilot access to representative logs (anonymized) for validation.
- Short-term compute (optional) to test 13B-model playbook generation in a pilot.
- Time with an enterprise deployment mentor to package an air-gapped installer.

---

## Files to attach for submission
- `README_hackathon.md` (this file)
- `presentation_slides.md` (slide content)
- `README.md` (full project README)
- `output/` CSVs: `ranked_incidents.csv`, `performance_benchmark.csv`, `incident_playbooks.json`

---

Generated for hackathon presentation use. Replace sample numbers with measured outputs from `scripts/benchmark.py` if available before submission.