# cloud-automation

> Public GitHub Actions workflows that run a Google/Microsoft cloud controller headlessly on free public-repo Actions minutes — code is public, credentials are not.

[![License](https://img.shields.io/github/license/chirag127/cloud-automation?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/chirag127/cloud-automation?style=flat-square)](https://github.com/chirag127/cloud-automation/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/chirag127/cloud-automation?style=flat-square)](https://github.com/chirag127/cloud-automation/commits)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=flat-square)](https://github.com/features/actions)

**GHP landing** https://chirag127.github.io/cloud-automation/ · **Repo** https://github.com/chirag127/cloud-automation

⭐ If this is useful, please star the repo — it helps others find it.

`cloud-automation` is a **public** repository of scheduled GitHub Actions workflows that drive the [`life-cli`](https://github.com/chirag127/life-cli) Google Workspace controller without a browser. Because the repo is public, its Actions minutes are free and effectively unlimited — so recurring cloud automation (calendar-change detection, mutual-fund CAS polling, etc.) runs on GitHub's runners at no cost.

The security model is deliberate: **the automation code is public, the credentials are not.** OAuth refresh tokens live in GitHub Secrets (Libsodium-encrypted at rest), are injected as environment variables only at runtime, and are masked in logs. No token, client secret, or PAN ever appears in the repository.

## How it works

```mermaid
flowchart TD
    subgraph once["one-time, local (browser)"]
        A[authorize account] --> B[refresh token JSON]
        B --> C["gh secret set (base64)"]
    end

    C --> SEC[[GitHub Secrets<br/>Libsodium-encrypted]]

    subgraph run["scheduled run — public runner (free)"]
        T[cron trigger] --> CO[checkout]
        CO --> PIP["pip install git+life-cli"]
        SEC -->|env, masked| RES["restore token → config/"]
        PIP --> RES
        RES --> RUN["python -m life_cli.gtool ... (headless)"]
        RUN --> DB["commit snapshot (git-as-DB)"]
    end
```

Public-repo Actions minutes are free, so private minutes are never consumed and no self-hosted runner is needed. Each run pip-installs `life-cli` from its public Git URL, reconstructs the token files from secrets into a `config/` directory (git-ignored), runs the task headlessly, and persists any state back to the repo as a commit (git-as-database).

## Features

- **Headless OAuth** — refresh tokens restored from GitHub Secrets at runtime; no interactive browser consent on the runner.
- **Free compute** — runs on public-repo Actions minutes; private minutes untouched.
- **Scheduled tasks** — cron-driven workflows plus manual `workflow_dispatch`.
- **git-as-DB** — snapshots/results committed back to the repo for diffing across runs.
- **Secrets hygiene** — credentials only in GitHub Secrets, masked in logs, never committed.

## Repo structure

```
cloud-automation/
├── .github/workflows/
│   └── calendar-monitor.yml   # hourly: snapshot calendar, diff vs last run, commit changes
├── scripts/                   # (helper scripts, as needed)
└── .gitignore                 # config/, *.json, .env excluded — restored at runtime only
```

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `calendar-monitor.yml` | hourly cron + manual | installs `life-cli`, restores the Google OAuth token from secrets, runs `gtool cal monitor` to detect calendar changes, and commits the new snapshot (git-as-DB) |

Each workflow follows the same shape: `schedule: cron` → checkout → set up Python → `pip install life-cli` → restore secrets into `config/` → run a `gtool`/`life_cli` command → optionally commit results.

## Setup

Mint the OAuth token(s) locally with `life-cli`, then store them as GitHub Secrets (base64-encoded):

```bash
gh secret set GOOGLE_OAUTH_CLIENT < <(base64 -w0 config/google-oauth-client.json)
gh secret set GOOGLE_TOKEN_WHY    < <(base64 -w0 config/token-why.json)
```

## Configuration

Everything sensitive is a **GitHub Secret** — names + purpose only, never values:

| Secret | Purpose |
|---|---|
| `GOOGLE_OAUTH_CLIENT` | base64 of the Google OAuth client JSON |
| `GOOGLE_TOKEN_WHY` / `GOOGLE_TOKEN_CHIRAG` | base64 of a per-account Google refresh-token JSON |
| `MS_TOKEN_WHY` | Microsoft refresh token (for Outlook/OneDrive/Calendar tasks) |
| `GH_TOKEN` | optional PAT when a workflow needs cross-repo GitHub control |

At runtime a workflow base64-decodes each secret into `config/` (git-ignored), so the plaintext token exists only in the ephemeral runner and is discarded when the job ends.

## Security

- **No secrets in repo.** All credentials live in GitHub Secrets (Libsodium-encrypted), injected as env vars at runtime and masked in logs.
- The restored token files land in a git-ignored `config/` directory and are never committed. `*.json`, `config/`, and `.env` are excluded by `.gitignore`.
- The public repo holds only generic, safe automation code; the private account controller (emails, folio/PAN data) stays in the private `life-cli` install. Nothing sensitive is committed.

## Part of the oriz family

One of ~80 sites and tools in the oriz family. See [blog.oriz.in](https://blog.oriz.in).

## Contributing

Issues and PRs welcome. Never add a secret to the repository — use GitHub Secrets.

## Status

Active — scheduled automation running on free public Actions minutes.

## License

MIT © Chirag Singhal — chirag@oriz.in

Conventional commits are the changelog.
