# cloud-automation

**PUBLIC** repo — GitHub Actions that automate the `gsuite-agent` controller on
**free public-repo minutes**. Contains NO secrets: OAuth refresh tokens live in
**GitHub Secrets** (Libsodium-encrypted), injected at runtime. The code is public;
the credentials are not.

## How it works

```
one-time: authorize locally (browser) → refresh token
          → store as GitHub Secret (GOOGLE_TOKEN_WHY, MS_TOKEN_WHY, ...)
scheduled: workflow runs on public runner (free) →
           pip install gsuite-agent → reads secret → mints short-lived access token
           → runs the task (no browser, headless)
```

Public-repo Actions = unlimited free minutes (GitHub). Private minutes are never
touched. Self-hosted not needed.

## Secrets (set via `gh secret set`)

| Secret | What |
|---|---|
| `GOOGLE_OAUTH_CLIENT` | the OAuth client JSON (base64) |
| `GOOGLE_TOKEN_WHY` / `GOOGLE_TOKEN_CHIRAG` | per-account refresh token JSON (base64) |
| `MS_TOKEN_WHY` | Microsoft refresh token |
| `GH_TOKEN` | a PAT if a workflow needs cross-repo GitHub control |

Set them (after minting tokens locally):
```bash
gh secret set GOOGLE_OAUTH_CLIENT   < <(base64 -w0 ../gsuite-agent/config/google-oauth-client.json)
gh secret set GOOGLE_TOKEN_WHY      < <(base64 -w0 ../gsuite-agent/config/token-why.json)
```

## Workflows

- `calendar-monitor.yml` — hourly: detect calendar changes, notify.
- `mf-cas-watch.yml` — daily: poll Gmail for mutual-fund CAS, parse, compute XIRR.
- `i2i-watch.yml` — reuse the existing i2i scraper cadence.

Each: `schedule: cron`, restores secrets → `config/`, runs `gtool ...`.

## Why a separate PUBLIC repo

- Free unlimited Actions minutes (public).
- The automation *code* is generic + safe to be public.
- The private `gsuite-agent` (account controller, emails, PAN) stays PRIVATE;
  this repo pip-installs it from its Git URL using a deploy token, or vendors only
  the generic bits. Secrets never appear in code or logs (`::add-mask::`).
