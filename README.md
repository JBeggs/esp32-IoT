# ESP32 & IoT Devices (Template 6)

**Live demo:** https://micro-controller-smoky.vercel.app

Next.js 16 storefront for PLAN-06-ESP32-IOT.md (kept in the original monorepo, not in this repo)**. Forked from the current storefront stack with themes **Circuit Lab** (default), **Smart Home**, and **Industrial Edge**. Dev server uses port **3007** so it does not clash with other local storefronts. Default company slug: **`esp32-iot`**.

## Quick start

```bash
cd esp32-IoT
npm install
cp .env.example .env.local
# Set NEXT_PUBLIC_API_URL and NEXT_PUBLIC_COMPANY_SLUG as needed
npm run dev
```

Open [http://localhost:3007](http://localhost:3007).

## Backend

Same django-crm API as other templates. Provision a company (slug `esp32-iot` or your choice) via `/admin/setup`. First-party catalog products use blank `supplier_slug`; checkout uses `isCourierGuyCartItem` - see PLAN-06 pitfall section.

## Themes

`data-theme`: `circuit-lab` (default), `smart-home`, `industrial-edge`. Cookie / localStorage key: `site_theme`.

## Scripts

- `npm run dev` - dev server (port 3007)
- `npm run build` - production build
- `npm test` - Vitest

## Deployment and CI

- Deployed on Vercel (https://micro-controller-smoky.vercel.app). `vercel.json` sets the build command to `npm run lint && npm run test && npm run build`, so lint and unit tests must pass for a deploy to succeed.
- GitHub Actions (`.github/workflows/test.yml`) runs `npm ci`, `npm run lint` and `npm run test` on pushes and pull requests to `main`.
- Cypress end-to-end specs live in `cypress/e2e` (`npm run test:e2e`, needs the backend running); see `TESTING.md`.

## Environment

Copy `env-template.txt` or `.env.example` to `.env.local`. Real `.env*` files are git-ignored; only the example files are committed. `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_COMPANY_SLUG` are the settings that matter for a normal run.
