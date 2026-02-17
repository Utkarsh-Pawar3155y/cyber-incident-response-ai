Slide 1 — Title & Problem Statement
- Title: Cyber Incident Response AI — Autonomous Incident Response for Banking
- Subtitle: Offline-first, explainable, agentic incident response
- Bullets:
  - Problem Statement: Build an autonomous cyber incident response tool/agent utilizing AI
  - Key capabilities: ingest SIEM/EDR, correlate incidents, generate step-by-step playbooks, operate fully offline
- Speaker notes (20–30s): State the problem and why banks need an offline, auditable solution. Emphasize regulatory constraints and data-sensitivity.

---

Slide 2 — What we learned from the Problem Statement (Clarity & Impact)
- Bullets:
  - Banks require air-gapped, auditable systems — zero external data transfer
  - Real-time detection + accurate prioritization are critical to reduce MTTD/MTTR
  - Automation must preserve human oversight (confidence bands & approvals)
  - Fidelity ranking and UEBA are essential to reduce analyst fatigue
- Speaker notes (30s): Connect these learnings to design goals: offline LLMs, fidelity ranking, explainability, and safe automation.

---

Slide 3 — Solution Overview (What we built)
- One-line summary: An offline-capable agentic pipeline that ingests alerts, detects anomalies, correlates incidents, ranks fidelity, and auto-generates auditable playbooks using local LLMs.
- Key modules (visual bullets): Ingestion → Standardization → Feature Extraction → Anomaly Detection (PyOD) → UEBA Correlation → Fidelity Ranking → Playbook Generation (Ollama) → API/UI
- Quick outcome bullets:
  - Fully local inference (Ollama + HF weights)
  - Multi-signal correlation reduces noise
  - Playbooks saved & versioned for audit
- Speaker notes (20–30s): Provide a one-sentence summary of each module and show how they chain together.

---

Slide 4 — How we solve the problem (Detailed)
- How it helps:
  - Faster detection via PyOD + tsfresh features
  - Better prioritization via fidelity ranking (multi-factor scoring)
  - Reduced analyst fatigue via correlation & suppression
  - Consistent responses via templated LLM playbooks
- Impact metrics (measurable):
  - MTTD (Mean Time To Detect)
  - MTTR (Mean Time To Respond)
  - Alert noise reduction (%)
  - False positive rate
  - Playbook execution success rate
- Frameworks / Tools / Tech stack:
  - PyOD, tsfresh, Elasticsearch (optional local), LangChain / LangGraph, FastAPI, HuggingFace Transformers (local), Ollama (local)
- Assumptions, constraints, decisions:
  - All processing must be local — choose Ollama and local HF weights
  - Use Parquet/ES for scalable local storage; tsfresh for rich time features
  - Use PyOD for unsupervised anomaly detection to avoid labeled-data dependency
  - Provide smaller-model fallback (7B) when resources limited
- Implementation feasibility & effectiveness:
  - Implementation: Python modules + local services; reproducible with provided runbook
  - Effectiveness: Ensemble scoring + UEBA reduces FP and surfaces real incidents
- Scalability & usability:
  - Horizontal scale via worker queues (async ingestion + batch feature extraction)
  - Modular design: swap detectors/models, add connectors
- Speaker notes (60s): Walk judges through metrics they'd expect to see and justify tech choices.

---

Slide 5 — Methodology & Architecture (visual)
- Title: Architecture & Data Flow
- Visuals to include on slide:
  - Architecture diagram (ingest → standardize → tsfresh → PyOD → UEBA → Rank → Playbook → API)
  - Flow chart for an alert journey (time annotated)
  - Wireframe preview: API dashboard with incident list + playbook viewer
- Graphical representations (recommended visuals):
  - Bar chart: Baseline MTTD vs. After (projected)
  - Pie chart: Alert distribution by severity
  - Heat map: Alert correlation density across systems
- Short analysis notes:
  - Show hypothetical numbers: e.g., 60% reduction in noise, MTTD from 12 min → 2.5 min (demo targets)
- Speaker notes (45–60s): Point at architecture components while showing alert flow; use the bar chart to quantify benefit.

---

Slide 6 — Implementation Highlights (code & integration)
- Key code artifacts to show (one-liners):
  - `ingestion/elastic_connector.py` — bulk index & streaming
  - `correlation/anomaly_detector.py` — PyOD models
  - `scripts/extract_tsfresh.py` — feature extraction
  - `ai_engine/llm_handler.py` — Ollama local invocation
  - `response/playbook_generator.py` — templated LLM prompts & result parsing
- Quick code snippet slide (single small snippet): sample Elasticsearch bulk index or Ollama call
- Speaker notes (30s): Emphasize local-only calls and reproducibility.

---

Slide 7 — Fidelity Ranking (deep-dive)
- Why fidelity ranking matters: prioritizes true incidents and enables safe automation
- Scoring factors (weighted):
  - anomaly_confidence (PyOD): 40%
  - cross_source_corroboration: 30%
  - historical_accuracy / past outcomes: 20%
  - llm_confidence (playbook sanity): 10%
- Example pseudocode & threshold policy:
  - If fidelity_score >= 0.85 => auto-execute (with dry-run history)
  - 0.65 <= score < 0.85 => propose + require analyst approval
  - score < 0.65 => advisory only
- Speaker notes (30s): Explain thresholds and human-in-loop safety.

---

Slide 8 — UEBA & Behavioral Analytics
- Components:
  - Entity profiling (user, host, IP)
  - Rolling baselines (last N days/hours)
  - Behavioral deviation scoring and drift detection
- Example detection scenario: rare login hours + new connections + failed attempts -> elevated behavior risk
- Visualization idea: timeline chart for entity behavior vs baseline
- Speaker notes (30s): Show a concrete example of how UEBA converts correlated low-confidence alerts into a high-fidelity incident.

---

Slide 9 — Security, Privacy & Offline Guarantees
- Key controls:
  - Local-only LLMs (Ollama) and local HF weights
  - API bound to localhost or internal network; telco-level egress rules
  - Encryption at rest + TLS for local API endpoints
  - Audit trails: store decision traces & playbook versions
  - Verification steps: `netstat`, `tcpdump`, and `scripts/verify_offline.py`
- Speaker notes (20s): Stress compliance-readiness for banking.

---

Slide 10 — Demo Plan (2–3 minute live demo)
- Steps (ordered):
  1. Start local services (Ollama, Elasticsearch/Parquet reader, FastAPI)
  2. Ingest a sample alert via curl / POST
  3. Show pipeline: anomaly score → correlation → fidelity score
  4. Open generated playbook and show decision trace + local LLM prompt/response
  5. Run `scripts/verify_offline.py` to show no external calls
- Expected artifacts to show: `output/ranked_incidents.csv`, `output/incident_playbooks.json`, performance CSV
- Speaker notes (90s): Short, scripted commands and expected outputs — rehearse timings.

---

Slide 11 — Measurable Impact & Benchmarks
- Metrics to present (with sample/target numbers):
  - MTTD: baseline 12 min → target 2–3 min
  - MTTR: baseline 45 min → target 10–15 min (with semi-automated execution)
  - Alert noise reduction: baseline N → target 60% reduction
  - False positive rate: reduction target 30–50%
- How metrics measured: automated benchmarking script (`scripts/benchmark.py`) and labeled validation set
- Speaker notes (30s): Describe test setup and data used for benchmark.

---

Slide 12 — Roadmap, Risks & Mitigations
- Short roadmap (next 3–6 months):
  - Add ES indexing & query optimization
  - Web dashboard for analysts
  - CI/CD + unit/integration test coverage
  - Containerization & orchestration (optional air-gapped deployment)
- Risks and mitigations:
  - Risk: large LLM resource requirements → Mitigation: fallback to 7B models + prompt distillation
  - Risk: drift in behavior baselines → Mitigation: scheduled retraining and windowing strategies
  - Risk: false automation → Mitigation: conservative thresholds + approvals/logging
- Speaker notes (30s): Reassure judges about practical deployment and safety.

---

Slide 13 — Novelty & Competitive Advantages
- Unique elements:
  - Agentic LangGraph orchestration combining reasoning, validation, and retry loops
  - Fidelity ranking combining ML, cross-source corroboration, and LLM sanity checks
  - Full offline LLM playbook generation with explicit verification utilities
  - Strong focus on UEBA-driven correlation for higher true-positive rates
- Demonstrable outcomes: lower MTTD/MTTR, audit-ready playbooks, and less analyst fatigue
- Speaker notes (20s): Call out what differentiates us from rule-only or cloud-dependent systems.

---

Slide 14 — Ask & Closing
- What we need (for next phase):
  - Resources: short-term compute for 13B model testing (optional)
  - Pilot access to representative logs for validation
  - Mentorship on enterprise deployment patterns
- Closing bullets:
  - Reiterate offline guarantee, fidelity-centric approach, and readiness for pilot
  - Invite judges to the live demo after the presentation
- Speaker notes (20s): Close confidently and invite questions.

---

Appendix slides (optional to include in backup deck)
A1 — Technical Validation Checklist (commands & file references)
- `python -m uvicorn api.main:app --host 127.0.0.1 --port 8000`
- `curl -X POST http://localhost:8000/alerts/ingest -d @sample_alert.json`
- `python scripts/verify_offline.py --monitor 30`
- `python scripts/benchmark.py --alerts-file data/raw_logs/sample_alerts.parquet --out output/performance_benchmark.csv`

A2 — One-slide code snippets
- Ollama call, PyOD fit example, tsfresh extract example (short snippets)

A3 — Slide timings & presenter roles
- 6–7 minute main talk: allocate 45s–60s per core slide, 3 minute demo
- Backup: technical deep-dive slides for Q&A

---

File saved as `presentation_slides.md` in repository root. Use this file as the content source for your PPT slides — each section is a slide with speaker notes and suggested visuals.
