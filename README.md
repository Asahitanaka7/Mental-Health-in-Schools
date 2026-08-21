# Muktibodh — Mental Health in Schools

An interactive research documentary exploring teacher perspectives, mental-health competencies, school support systems, and implications for Indian education.

## Netlify deployment

This repository is configured for direct Netlify deployment:

- Build command: `pnpm --filter @workspace/data-app run build`
- Publish directory: `artifacts/data-app/dist/public`
- SPA fallback: configured in `netlify.toml`
- API responses: served from `artifacts/data-app/public/api/` so the static site works without a separate server

No environment variables are required for the production build. See `.env.example` for development context.

## Vercel deployment

This repository also includes `vercel.json` for direct Vercel deployment:

- Framework preset: Vite
- Build command: `pnpm --filter @workspace/data-app run build`
- Output directory: `artifacts/data-app/dist/public`
- SPA fallback: configured in `vercel.json`

The production build includes the checked-in static API responses, so no server or environment variables are required for the deployed website.

## Local development

Install dependencies with:

```bash
pnpm install
```

Run the frontend with:

```bash
PORT=24452 BASE_PATH=/ pnpm --filter @workspace/data-app run dev
```

The Replit development setup also runs the API server on port 8080 and proxies `/api` requests to it. Netlify uses the checked-in static API responses instead.