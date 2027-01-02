# Email & Domain Deliverability API (v1.1)

[![AI Ready](https://api.ansaribilal.com/badge/ai-readiness?url=https://api.ansaribilal.com/)](https://api.ansaribilal.com/email-intel/)

Validate emails, block disposable temp-mail signups, catch Gmail/Outlook typos, verify cached async MX records, parse DMARC policy enforcement, and return consistent 0–100 deliverability & risk scores.

- **Live Playground (Zero Signup):** https://api.ansaribilal.com/email-intel/
- **Interactive Swagger Docs:** https://api.ansaribilal.com/email-intel/docs
- **OpenAPI 3.0 Spec:** https://api.ansaribilal.com/email-intel/openapi.json
- **MCP Server (Zero Key):** https://github.com/Bilal140202/ansaribilal-mcp
- **Self-Host All 4 APIs ($29 one-time):** https://nickscreativehub.gumroad.com/l/self-hosted-api-suite

## Quickstart

```bash
curl -X POST "https://api.ansaribilal.com/email-intel/demo/validate" \
  -H "Content-Type: application/json" \
  -d '{"email": "test@mailinator.com"}'
```

Built by [Bilal Ansari](https://ansaribilal.com) · Hub: [api.ansaribilal.com](https://api.ansaribilal.com/)
