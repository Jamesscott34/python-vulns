## Summary
Adds a self-contained Flask vulnerability lab demonstrating SQLi, XSS (reflected + stored), SSRF, and RCE together with safer counterparts, tests, Docker, and a runtime difficulty toggle (easy | medium | hard).

## What changed
- App factory + blueprints (auth, admin, vuln)
- SQLAlchemy models + migrations placeholder
- Vulnerable endpoints (guarded by ENABLE_VULN_ENDPOINTS and X-Lab-Token)
- Safe counterparts: parameterized queries/ORM, SSRF host/IP checks, bleach sanitization, safe file listing (no shell)
- Difficulty toggle that controls: which vuln endpoints are enabled, rate limits, response sizes, CSP
- Admin UI to change difficulty at `/admin/difficulty`
- Dockerfile + docker-compose, manage script, tests, and GitHub Actions CI
- .env.example and README with run instructions and safety notes

## How to run locally
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
./manage.sh db-init
./manage.sh run
```
---
## Security notes

This repo contains intentionally vulnerable endpoints for teaching. They are gated by:

ENABLE_VULN_ENDPOINTS flag

X-Lab-Token request header

Difficulty level (hard disables them)

Do not run exposed to public internet.
```
---
```bash
Save and close, then re-run:

```powershell
gh pr create --title "feat: add extended Flask vuln lab + difficulty toggle" `
  --body-file ./PR_BODY.md `
  --base main `
  --head Jamesscott34:feature/flask-vuln-lab `
  --repo cybersecurity-repo-study/python-vulns
  ```