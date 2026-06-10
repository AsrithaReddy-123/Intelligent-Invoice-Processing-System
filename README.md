# Intelligent Invoice Processing System with RPA and AWS

Production-style RPA and AWS invoice automation platform for extraction, validation, duplicate detection, secure storage, approval routing, and analytics.

## Architecture
UiPath collects invoices from email/cloud/ERP, uploads documents to encrypted S3, S3 triggers Lambda, Textract extracts invoice data, Comprehend supports entity/anomaly checks, validation rules detect duplicates and mismatches, DynamoDB stores records, and FastAPI provides operational endpoints.

## Features
- PDF/image upload validation
- AWS Textract AnalyzeExpense extraction
- AWS Comprehend entity/anomaly analysis
- Duplicate invoice checks by vendor, invoice number, and tax ID
- Amount-based approval routing
- DynamoDB persistence and S3 raw document storage
- Lambda event processing and FastAPI admin API
- Docker, Terraform, CI, docs, tests, and UiPath assets

## Quick Start
```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
pytest
uvicorn invoice_processor.api.main:app --reload
```
Open `http://localhost:8000/docs`.

## Environment Variables
| Variable | Description |
|---|---|
| APP_ENV | local/dev/stage/prod |
| AWS_REGION | AWS region |
| S3_BUCKET_RAW_INVOICES | Raw invoice S3 bucket |
| DYNAMODB_TABLE_INVOICES | Invoice DynamoDB table |
| API_KEY | Required API key for `/v1` endpoints |
| LOG_LEVEL | Log level |
| MAX_UPLOAD_MB | Upload size limit |
| APPROVAL_LIMIT_LEVEL_1 | Auto/manager threshold |
| APPROVAL_LIMIT_LEVEL_2 | Manager/director threshold |

## Main Endpoints
- `GET /health`
- `POST /v1/invoices/upload`
- `GET /v1/invoices/{invoice_id}`
- `GET /v1/invoices`
- `POST /v1/invoices/{invoice_id}/approve`
- `POST /v1/invoices/{invoice_id}/reject`
- `GET /v1/analytics/summary`

## Security
Use IAM roles, encrypted S3/DynamoDB, API keys or gateway authorizers, least-privilege policies, upload limits, MIME validation, and secret storage through SSM/Secrets Manager.

## Deploy
```bash
cd deployment/terraform
terraform init
terraform apply -var="project_name=intelligent-invoice-processing" -var="aws_region=us-east-1"
```

## Docker
```bash
docker compose -f deployment/docker/docker-compose.yml up --build
```

## Test
```bash
ruff check .
mypy src
pytest
```
