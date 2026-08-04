# Sports Store Catalog Service

Product and inventory service for the Sports Store platform. It provides the storefront catalogue, product variants, filtering, and stock operations.

## Role and request flow

The [gateway](https://github.com/Deploy-On-Friday2-0/sports-store-gateway) forwards public `/api/products` requests here on port `8002`. The cart reads product details, and the order service checks and decrements stock through `/api/internal/*`. Product data is stored in the `catalog_db` MongoDB database.

## Technology and structure

- Python, FastAPI, Uvicorn, Pydantic, Motor, PyJWT, and Prometheus instrumentation.
- `routes/products.py` owns customer and administrator product operations.
- `routes/internal.py` owns service-to-service stock and variant operations.
- `models.py`, `database.py`, and `security.py` contain data, persistence, and JWT authorization logic.
- `tests/` contains pytest tests; `.github/workflows/` contains CI and publishing automation.
- `review_runner/` is documented separately in [review_runner/README.md](review_runner/README.md).

## Configuration

| Variable | Purpose | Example |
| --- | --- | --- |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017` |
| `JWT_SECRET` | Verifies user and administrator tokens | `dev-secret-change-me` for disposable local use only |

Copy `.env.example` to `.env`. The `OPENROUTER_*` values configure only the optional pull-request reviewer. Do not commit real secrets.

## Local development

Prerequisites: Python 3 and MongoDB. Use [sports-store-local](https://github.com/Deploy-On-Friday2-0/sports-store-local) to run the whole platform.

```bash
python -m venv .venv
source .venv/bin/activate       # PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
cp .env.example .env           # PowerShell: Copy-Item .env.example .env
uvicorn main:app --reload --port 8002
```

Open `http://localhost:8002/docs` for the generated OpenAPI interface.

## API summary

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/products` | List and filter products |
| `GET` | `/api/products/{slug}` | Read one product |
| `POST`, `PUT`, `DELETE` | `/api/products...` | Administrator product management |
| `GET` | `/api/internal/variants/{sku}` | Read a variant for another service |
| `POST` | `/api/internal/stock/check` | Check availability |
| `POST` | `/api/internal/stock/decrement` | Reduce stock |
| `GET` | `/health`, `/metrics` | Health and Prometheus metrics |

## Build, test, and delivery

```bash
ruff check .
pytest
python -m pip check
docker build -t sports-store-catalog-service:local .
docker run --rm -p 8002:8002 --env-file .env sports-store-catalog-service:local
```

`PR Quality and Security` runs branch validation, Ruff, pytest, dependency validation, Gitleaks, Checkov, and Trivy. `Publish Production Image` pushes a versioned Amazon ECR image and updates [sports-store-deployments](https://github.com/Deploy-On-Friday2-0/sports-store-deployments), where Argo CD deploys it. AWS resources live in [sports-store-infrastructure](https://github.com/Deploy-On-Friday2-0/sports-store-infrastructure).

## Troubleshooting and development

- If `/health` is unhealthy, verify that MongoDB is running and `MONGO_URI` is reachable.
- `401` means the token is absent or cannot be verified; `403` means an administrator-only operation was attempted by a non-admin user.
- Internal routes are exposed by the current gateway for course demonstrations; production designs should keep them private.
- Keep `JWT_SECRET` identical across backends and in a managed secret store. Follow [CONTRIBUTING.md](CONTRIBUTING.md) for changes.
