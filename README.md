# AI-Powered Scrap Metal Classification & Price Checker

A personal software engineering project for managing scrap-metal inspections and estimating material value. The current deliverable is a **working FastAPI backend and ML training/inference scaffold**. A React user interface, trained classifier, labelled image dataset, and live market-price provider are not included yet.

## Current implementation status

| Component | Status | Notes |
|---|---|---|
| FastAPI REST backend | Implemented | Versioned routes under `/api/v1` |
| Authentication and roles | Implemented | Password hashing and bearer JWT; admin-only catalog/price writes |
| Database and migrations | Implemented | SQLAlchemy ORM and Alembic; SQLite default, MySQL URL can be configured with a suitable driver |
| Material and grade catalog | Implemented | Copper, aluminium, brass, steel, stainless steel, iron, engine scrap and rim categories |
| Image upload validation | Implemented | JPEG/PNG/WEBP decoding, pixel and byte limits, metadata-stripping re-encode |
| AI classifier integration | Scaffolded | Returns `model_unavailable` until trained weights and labels exist; no predictions are fabricated |
| ML training/evaluation | Scaffolded | ResNet18 transfer-learning scripts; not trained or validated because no dataset is supplied |
| Price management and estimates | Implemented | Admin-managed manual prices; historical rates retained |
| Inspection history and CSV export | Implemented | Per-user records |
| Dashboard analytics API | Implemented | Database aggregates |
| React frontend | Not implemented | API can be explored through FastAPI Swagger UI |
| Live LME / market-price integration | Not implemented | No external provider/API configured |

**Portfolio wording:** Describe this as a backend/API and AI-classification prototype in development. Do not describe it as a completed AI application or deployed React system.

## Architecture

```text
Client (not included yet)
        |
        v
FastAPI REST API (/api/v1)
  |-- auth and role checks
  |-- material/grade catalog and manual price updates
  |-- image upload and inspection history
  |-- weight x configured price estimate
  |-- dashboard analytics and CSV export
        |
        +--> SQLAlchemy --> SQLite (default) / configured SQL database
        |
        +--> AI bridge --> optional PyTorch ResNet18 classifier
                               |
                               +--> trained model + labels (not supplied)
```

## Repository structure

```text
server/
  app/api/              FastAPI routes and auth dependencies
  app/ai/               API-to-model bridge with safe unavailable fallback
  app/database/         SQLAlchemy engine/session
  app/models/           ORM entities
  app/schemas/          Pydantic request/response schemas
  app/services/         Pricing and estimate calculations
  app/utils/            Image validation and security helpers
  migrations/            Alembic migration environment and schema
  tests/                 API integration tests
ml/
  datasets/              Dataset instructions; no images included
  training/              ResNet18 transfer-learning script
  inference/             Model loading and prediction
  evaluation/            Validation-set evaluation script
```

## Requirements

- Python 3.10 or newer (reviewed with Python 3.13)
- pip
- Optional: MySQL server and a compatible SQLAlchemy driver
- Optional: PyTorch and torchvision for model training/inference

## Run locally

From repository root:

### 1. Install backend dependencies

```bash
cd server
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt -r requirements-dev.txt
```

### 2. Configure environment

Copy `.env.example` to `server/.env` and export/load values in your shell. The application reads environment variables directly; it does not automatically parse `.env` files. At minimum, set a unique `SECRET_KEY` of 32+ characters and a strong `ADMIN_PASSWORD`.

```bash
export SECRET_KEY="replace-with-a-unique-random-secret-of-32-characters-or-more"
export ADMIN_EMAIL="admin@example.com"
export ADMIN_PASSWORD="replace-with-a-strong-password"
```

Set `APP_ENV=production` in production. The app then refuses to start with the built-in development secret or a secret shorter than 32 characters.

### 3. Migrate and seed catalog

```bash
python -m alembic upgrade head
python -m app.seed
```

The seed command creates the initial admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD` when both are set. It creates material categories and grades but does not create live market prices.

For local testing only, run:

```bash
python -m app.seed --demo
```

The sample prices are labelled `DEMO DATA - illustrative only`; they are not market quotes and must not be used for real purchasing/business decisions.

### 4. Start API

```bash
uvicorn app.main:app --reload
```

- Health: http://localhost:8000/health
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

Run Alembic, seed and Uvicorn commands from `server/`.

## API overview

All routes are prefixed with `/api/v1`. Except registration/login, routes require `Authorization: Bearer <token>`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Create standard user |
| POST | `/auth/login` | Obtain bearer token |
| GET | `/auth/me` | Current account |
| GET | `/materials` | List materials/grades |
| POST | `/materials` | Create material (admin) |
| POST | `/materials/{material_id}/grades` | Create grade (admin) |
| GET | `/prices` | List configured active prices |
| GET | `/prices/history/{grade_id}` | Price history |
| PUT | `/prices` | Update price (admin) |
| POST | `/inspections/predict` | Validate/store image and request model prediction |
| POST | `/estimates` | Calculate value from weight and configured price |
| GET | `/inspections` | User's inspection history |
| GET | `/analytics/dashboard` | User's dashboard aggregates |
| GET | `/reports/estimates.csv` | Download user's estimate report |

**Estimate formula:** `estimated_value = weight_kg × configured_price_per_kg`. The server uses `Decimal` arithmetic and rounds to two decimal places. Each estimate stores the exact unit price and timestamp used.

## AI model training (not completed)

No training images or trained weights are included. Put labelled images in ImageFolder format:

```text
ml/datasets/train/<class>/*.jpg
ml/datasets/val/<class>/*.jpg
```

Class names are `Material` or `Material__Grade`. Use grade classes only when labelled data supports them. Visually similar grades may not be separable from photographs and may require physical inspection/additional attributes.

From repository root:

```bash
pip install -r ml/requirements.txt
python -m ml.training.train --data ml/datasets --epochs 10
python -m ml.evaluation.evaluate --data ml/datasets/val --model ml/models
```

After training, set `MODEL_DIR` to `ml/models`. Both `model.pt` and `labels.json` must exist before API inference is attempted. Evaluate class-level performance on representative holdout images before relying on results.

## Tests and verification

From `server/`:

```bash
python -m pytest -q
```

The reviewed suite contains **11 API tests** for authentication/password hashing, invalid/oversized images, honest model-unavailable behavior, low-confidence/manual correction, estimate arithmetic, inspection ownership, missing prices, admin-only price updates/history, currency validation, dashboard aggregation and CSV export.

Verified during review:
- `python -m pytest -q` — **11 passed**.
- `python -m compileall -q server/app server/tests ml` — passed.
- Alembic migration on a fresh SQLite database — passed.
- Seed on the migrated database — passed; 9 material categories, admin user and 3 clearly-labelled demo price rows verified.

Not yet verified: trained model inference/quality, MySQL operation, production deployment or browser UI (no frontend is present).

## Security and operational notes

- Use unique secrets and strong admin credentials outside development.
- Do not commit `.env`, databases, user uploads, training photos or model weights.
- Images are decoded for validation, not trusted by extension/MIME type, and re-encoded to strip metadata.
- Rate limiting, password reset, email verification, production deployment and upload retention policies are not implemented yet.
- Store uploads privately and define a retention policy before using real customer/business data.
- No live LME or scrap-market prices are fetched. An authorised admin must configure the price and record its source/date.

## Roadmap

1. Build a React client for dashboard, scanner, price checker, history and admin screens.
2. Collect consented, labelled scrap images and train/evaluate the classifier.
3. Expand tests for maximum image dimensions, MySQL and real model inference.
4. Add rate limiting, account workflows, upload retention and deployment hardening.
5. Integrate a legitimate market-price provider only after verifying API access, licensing, units and update frequency.
