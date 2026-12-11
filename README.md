# Capstone 1: Fraud Triage Mini-Project (Pydantic AI — Phase 1)

A lean, Phase 1 AI Forward Deployed Engineer (FDE) mini-project using **Pydantic AI** to investigate customer transaction histories in `capstone_01_customers.json` and produce typed `FraudTriageReport` decisions.

## Project Structure

- `src/models.py` — Pydantic schemas (`CustomerProfile`, `RiskSignals`, `FraudTriageReport`)
- `src/data_loader.py` — JSON loader and deterministic anomaly/signal calculator
- `src/agent.py` — Pydantic AI agent with injected `TriageDeps` and 2 tools (`fetch_customer_profile`, `fetch_risk_signals`)
- `src/main.py` — CLI entry point
- `tests/test_triage.py` — `pytest` suite using `TestModel`

## Quick Start

1. **Install dependencies** (already done via `uv sync --extra dev`):
   ```powershell
   uv sync --extra dev
   ```

2. **Configure your LLM API key**:
   Copy `.env.example` to `.env` and set `GEMINI_API_KEY` (or `OPENAI_API_KEY`).

3. **List flagged customers (deterministic pre-check)**:
   ```powershell
   .\.venv\Scripts\python.exe -m src.main --list-flagged
   ```

4. **Run the Pydantic AI agent**:
   ```powershell
   # With your API key in .env:
   .\.venv\Scripts\python.exe -m src.main --customer CUST-0003

   # Or dry-run locally without an API key using TestModel:
   .\.venv\Scripts\python.exe -m src.main --customer CUST-0003 --mock
   ```

5. **Run tests**:
   ```powershell
   .\.venv\Scripts\pytest.exe
   ```

## Next-Phase Upgrades (Later)
- **Phase 2**: Add **Pydantic Logfire** tracing for tool calls and latency
- **Phase 3**: Add input/output guardrails and **DeepEval** / LLM-as-a-judge evaluation
