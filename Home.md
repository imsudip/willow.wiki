<div align="center">
  <img src="https://raw.githubusercontent.com/imsudip/willow/main/apps/web/public/icon-512.png" alt="Willow" width="90" />
  <h1>Willow Wiki</h1>
  <p>Voice-first journaling PWA — community documentation.</p>
</div>

Welcome to the **Willow** wiki! Willow is a voice-first journaling PWA that
transcribes your rambles, cleans them up, and stores them as journal entries —
running entirely on free tiers (Vercel + Neon + Cloudflare R2 + GitHub Actions).

This wiki mirrors the [repo docs](https://github.com/imsudip/willow/tree/main/docs) as standalone pages.

## Getting around

- **[Secrets & Environment](Secrets-and-Environment)** — where to get every token/secret
- **[API & Database (Neon)](API-Database-Neon)** — Next.js Route Handlers, Neon, migrations, deploy
- **[Frontend (Vercel)](Frontend-Vercel)** — Next.js PWA, same-origin API, rollback
- **[Audio storage (R2)](Audio-Storage-R2)** — presigned URLs, guardrails
- **[CI/CD & cron (GitHub Actions)](CI-CD-GitHub-Actions)** — pipelines, secrets
- **[AI features (OpenAI)](AI-Features-OpenAI)** — models, cost

## Quick start

```bash
npm install
cp .env.example .env.local   # ONE env file for everything
npm run dev                  # Next.js dev server :3000 (SPA + /api)
```

See the [README](https://github.com/imsudip/willow#readme) for the full overview, screenshots, and
troubleshooting.
