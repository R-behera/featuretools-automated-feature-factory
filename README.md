# Lending Feature Engineering Factory

![Demo Screenshot](demo/screenshot.png)

## Overview

Automate feature creation from applications, transactions, and bureau signals for faster risk model iteration in lending.

## Real-world problem

- User: Credit risk modelers and ML platform teams
- Problem: Feature creation for lending models is slow, repetitive, and difficult to govern across application and transaction data.
- Decision improved: Produce candidate features faster without losing lineage or model explainability.
- KPI target: Shorten model iteration time and improve risk model lift.

## Why this matters

This repo is positioned as a real product for a real team, not a framework-only demo. The goal is to show how research-backed AI, analytics, or graph systems become deployable workflows with docs, UI, screenshots, and business-facing outputs.

## Project profile

- Domain: Lending ML Platform
- Project type: `ml`
- Tags: lending, feature-engineering, credit-risk, ml-platform

## Workflow

1. Ingest the operational context for the user and case.
2. Score risk, quality, or opportunity using the project API.
3. Compare current signals against a business baseline.
4. Generate a recommendation or operator brief for the next step.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/bootstrap_data.py
uvicorn src.app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open `http://localhost:8000/` to use the interactive application.

## Key endpoints

- `GET /`
- `GET /health`
- `GET /bootstrap`
- `GET /project`
- `POST /score`
- `POST /analyze`
- `POST /query`
- `POST /recommend`

## Documentation

- [Architecture](docs/architecture.md)
- [Evaluation](docs/evaluation.md)
- [Runbook](docs/runbook.md)
- [Innovation memo](research/innovation_memo.md)
- [Upstream audit](research/upstream_audit.md)
