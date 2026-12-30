# AGENTS.md

## What this is

Personal and professional site of Luiz Macedo, built with Next.js (static export) and Tailwind CSS. Public repository.

- Live: https://oluizmacedo.com.br (`www` redirects to the apex)

## Deploy flow

- Vercel, team `mesacode`, Git integration.
- A pull request gets a Vercel preview. Merging to `main` deploys to production.
- Headers and caching live in `vercel.json`.

## Build and test locally

```bash
npm ci
npm run dev
npm run type-check
npm run lint
npm run build    # static files in out/
npm audit
```

## Security rules

- Fix Dependabot, code scanning and secret scanning alerts first. Keep `npm audit` clean.
- Weekly Dependabot PRs cover minor and patch updates only. Do major upgrades deliberately, with a build and preview check.
- Keep the security headers in `vercel.json`. When adding a third party script, frame or endpoint, allow only what it needs in the Content Security Policy.
- Never commit secrets. This repository is public. Environment variables live in Vercel.
- Keep GitHub Actions permissions at least privilege.

## Infrastructure

- DNS is in Cloudflare (DNS only).
- Do not use Azure for hosting.
