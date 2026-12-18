# PramanaGST

**Follow a GST claim from an invoice to the evidence behind a mismatch.** PramanaGST reconciles invoices and returns, then uses a transaction graph to show where records disagree and which vendors participate in trading cycles.

Built by **Team Pramana** during the 24-hour ACM KLH HackWithAI event.

## Try a reconciliation

The [seeded generator](scripts/dataset_generator.py) creates the local CSV files used in CI. Run it before launching the API or running the full suite on a fresh checkout. The local example uses synthetic data and works without a Neo4j server.

From the repository root, use Python 3.12 in a fresh virtual environment.

```sh
python -m pip install -r requirements-dev.txt
python scripts/dataset_generator.py
python -m pytest -q tests/test_reconciliation.py tests/test_demo_scenarios.py
python -m uvicorn backend.api.main:app --reload
```

Open [the local API docs](http://127.0.0.1:8000/docs). The [reconciliation tests](tests/test_reconciliation.py) check **91 claims, 79 matches and 12 mismatches**. Each result carries a four-step evidence path, so you can inspect the records behind it.

## How a claim becomes a finding

```mermaid
flowchart LR
  A[CSV records] --> B[Validate and normalize]
  B --> C[Transaction graph]
  C --> D[Reconcile claims]
  C --> E[Find cycles]
  D --> F[Vendor score and evidence]
  E --> F
  F --> G[API and dashboard]
```

| Question | Implementation |
| --- | --- |
| Which records can enter the graph? | [Ingestion and validation](backend/ingestion/ingest_service.py) |
| How do records connect? | [Graph projection](backend/graph/builder/projection.py) |
| Where does an amount diverge? | [Decimal matching and evidence paths](backend/reconciliation/engine/matcher.py) |
| Which signals contribute to the score? | [Vendor risk rules](backend/risk_ai/models/vendor_risk.py) |

### Inspect a vendor with three signals

The [seven-vendor scenario](tests/test_demo_scenarios.py) is a separate synthetic fixture. One vendor scores **65.5** because of an invoice mismatch, a tax shortfall and membership in a cycle. The test checks all three reasons alongside the score. These signals help a reviewer decide which records to investigate.

## Run the dashboard

With Node.js 22 and npm installed, leave the API running and open a second terminal.

```sh
cd frontend
npm ci
npm run dev
```

Open [the dashboard](http://localhost:5173/). Use `npm run lint` and `npm run build` to check the frontend. From the repository root, use `python -m pytest -q` for the full backend suite.

## Container setup

Copy `.env.example` to `.env` and set `PRAMANAGST_API_KEY` before running `docker compose up --build`. The API listens on port 8000. The dashboard listens on port 8080 and proxies `/api` to the backend.

[Deployment guide](docs/deployment.md) · [CI workflow](.github/workflows/ci.yml)
