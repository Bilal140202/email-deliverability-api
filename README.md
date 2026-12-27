# Email & Domain Deliverability API

Fast, deterministic REST API for **email syntax & typo checking**, **disposable/temp-mail domain blocking**, **live DNS MX verification**, and **SPF/DMARC 0–100 deliverability scoring**.

- **Live Landing Page & Demo:** https://150.230.147.241.sslip.io/email-intel/
- **Swagger / OpenAPI Docs:** https://150.230.147.241.sslip.io/email-intel/docs
- **Author:** Bilal Ansari ([ansaribilal.com](https://ansaribilal.com) · [GitHub](https://github.com/Bilal140202))

## Endpoints
| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/v1/validate-email` | Syntax, typo suggestion, disposable check, role account flag, MX records & score |
| `POST` | `/v1/domain-deliverability` | MX, SPF (`v=spf1`), DMARC (`_dmarc`), and 0–100 deliverability score |
| `POST` | `/v1/bulk-validate` | Validate up to 25 emails in a single request |
| `GET` | `/health` | Health check |

## Self-Host All 3 APIs (No Monthly Fees)
Deploy all 3 FastAPI microservices on your own VPS in 60 seconds: **[Get the 3-in-1 Docker Starter Kit ($29)](https://nickscreativehub.gumroad.com/l/self-hosted-api-suite)**
