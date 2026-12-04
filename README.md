# Christ Embassy Uganda Teens

A responsive React + Vite website for Christ Embassy Uganda Teens Ministry.

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
```
Build output: `dist/`

## Cloudflare Pages
- Connect this GitHub repository to Cloudflare Pages.
- Framework preset: **Vite**
- Build command: **npm run build**
- Build output directory: **dist**
- Root directory: `/`

Do not use `npx wrangler deploy` for this Cloudflare Pages project.

## Before public launch
Replace `REPLACE_WITH_OFFICIAL_EMAIL` in `src/App.tsx` with the approved ministry email. Confirm official logo, approved photography, service schedules, location details and official social media URLs. The current photos are temporary Unsplash image URLs; replace them with approved ministry photographs before launch.
