# EcoTurn Zambia
A modern, investor-ready website for **EcoTurn Zambia** — a circular economy company turning organic and inorganic waste into compost, agriculture, landscaping, biogas energy, and interlocking eco-bricks.
🌍 **Live site:** https://eco-turn-zambia-web.lovable.app
---
## Tech Stack
- **Framework:** [TanStack Start](https://tanstack.com/start) (React 19, file-based routing, SSR)
- **Build Tool:** Vite 7
- **Styling:** Tailwind CSS v4 (configured via `src/styles.css`)
- **UI:** shadcn/ui + Radix primitives + lucide-react icons
- **Forms / Validation:** react-hook-form + Zod
- **Default deploy target:** Cloudflare Workers (configurable to Vercel / Netlify / Node — see below)
---
## Folder Structure
```
.
├── public/                  # Static assets (robots.txt, favicons)
├── src/
│   ├── assets/              # Images used across the site
│   ├── components/
│   │   ├── ui/              # shadcn/ui primitives
│   │   ├── Layout.tsx       # Header, footer, nav
│   │   ├── CTA.tsx          # Reusable call-to-action banner
│   │   └── Quote.tsx        # "Get a Quote" form + WhatsApp FAB
│   ├── routes/              # File-based routes (TanStack Router)
│   │   ├── __root.tsx       # Root layout, <head>, providers
│   │   ├── index.tsx        # Home
│   │   ├── about.tsx
│   │   ├── services.tsx
│   │   ├── how-it-works.tsx
│   │   ├── impact.tsx
│   │   ├── get-involved.tsx
│   │   ├── contact.tsx
│   │   └── sitemap[.]xml.ts # SSR sitemap
│   ├── hooks/
│   ├── lib/
│   ├── styles.css           # Tailwind v4 theme + design tokens (OKLCH)
│   ├── router.tsx
│   ├── start.ts
│   └── server.ts            # SSR entry (Cloudflare Worker)
├── vite.config.ts
├── wrangler.jsonc           # Cloudflare Workers config
├── tsconfig.json
└── package.json
```
---
## Run Locally
Requires **Node.js 20+** and either **bun**, **pnpm**, or **npm**.
```bash
# install dependencies
bun install         # or: npm install / pnpm install
# start the dev server (http://localhost:5173)
bun dev             # or: npm run dev
# production build
bun run build
# preview the production build
bun run preview
```
No environment variables are required out of the box.
---
## Deployment
This project ships configured for **Cloudflare Workers** (see `wrangler.jsonc` and `vite.config.ts`). You can deploy as-is, or switch the build target to Vercel / Netlify with a small config change.
### Option A — Cloudflare Workers (default)
```bash
npm install -g wrangler
wrangler login
bun run build
wrangler deploy
```
### Option B — Vercel
1. Install the Vercel adapter for TanStack Start:
   ```bash
   bun add -d @tanstack/start-server-vercel
   ```
2. Update `vite.config.ts` to target Vercel:
   ```ts
   import { defineConfig } from "@lovable.dev/vite-tanstack-config";
   export default defineConfig({
     tanstackStart: {
       target: "vercel",
     },
   });
   ```
3. Remove or ignore `wrangler.jsonc` (Vercel won't use it).
4. Push the repo to GitHub and import it at [vercel.com/new](https://vercel.com/new).
   - **Build command:** `bun run build` (or `npm run build`)
   - **Output directory:** `.output` (auto-detected)
   - Vercel will pick up the TanStack Start preset automatically.
### Option C — Netlify
1. Install the Netlify adapter:
   ```bash
   bun add -d @tanstack/start-server-netlify
   ```
2. Update `vite.config.ts`:
   ```ts
   export default defineConfig({
     tanstackStart: { target: "netlify" },
   });
   ```
3. Add a `netlify.toml` at the project root:
   ```toml
   [build]
     command = "npm run build"
     publish = ".output/public"
   ```
4. Push to GitHub and connect the repo at [app.netlify.com](https://app.netlify.com).
### Option D — Node.js server (VPS, Render, Railway, Fly.io)
```ts
// vite.config.ts
export default defineConfig({
  tanstackStart: { target: "node-server" },
});
```
```bash
bun run build
node .output/server/index.mjs
```
---
## Pushing to GitHub
```bash
git init
git add .
git commit -m "Initial commit: EcoTurn Zambia website"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-repo>.git
git push -u origin main
```
---
## Contact
- **Email:** ecoturnzambia@gmail.com
- **Phone:** +260 975 627 547 / +260 766 944 875
- **Location:** Zambia
---
## License
MIT — see [LICENSE](./LICENSE).