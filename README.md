# লিখন টুলস (Likhon Tools)

Free Bangla online tools — **https://www.likhontools.com**

Bangla typing, Bijoy ↔ Unicode converter, image resizer, passport photo maker, PDF / Word / Excel / PowerPoint converters, age and CGPA calculators. Most tools run entirely in the visitor's browser; files and text are not uploaded to the server.

## Tech stack

- [TanStack Start](https://tanstack.com/start) (React 19, SSR, file-based routing)
- Vite + Nitro (`node-server` preset)
- Supabase (backend: contact / advertise forms, admin)
- Tailwind CSS
- Hosted on cPanel (CloudLinux Passenger Node.js app)

## Project structure

```
src/
  routes/            File-based routes (/, /bangla-typing, /converter, /about, /privacy, /tool/$slug, /admin ...)
  components/        UI components (SeoBlock, SeoContent, ...)
  lib/seo-content.ts Per-page SEO data: titles, descriptions, Bangla guide text, FAQ
public/
  robots.txt, sitemap.xml, og-image.jpg
  modules/<slug>/    Plugin modules for the /tool/<slug> converter pages
scripts/             new-module / pack-module helpers
```

## Getting started

Requirements: Node.js 22+.

```bash
npm install
cp .env.example .env     # then fill in the values below
npm run dev              # local dev server
npm run build            # production build -> .output/
node .output/server/index.mjs
```

## Environment variables

Never commit real values. Set these in `.env` locally and in the cPanel Node.js app settings in production.

| Name | Purpose |
|------|---------|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Public (anon) key |
| `SUPABASE_SECRET_KEY` | Server-side secret key — keep private, rotate if ever exposed |

## SEO

- Per-page title, description, Open Graph and canonical URL are generated in `src/lib/seo-content.ts` through `seoHead()`; the root route adds the canonical link in `src/routes/__root.tsx`.
- Server-rendered Bangla guide + FAQ (with FAQPage JSON-LD) lives in `SeoContent` / `SeoBlock`.
- Unknown `/tool/<slug>` addresses return a real 404. To add a new converter page, add its entry to `TOOL_PAGES` in `seo-content.ts`.
- Edit `public/sitemap.xml` when adding pages, then resubmit it in Google Search Console.

## Deploying on cPanel (Node.js Selector)

- Application root: `new` (the folder of this project), startup file: `.output/server/index.mjs`, Node 22.
- The host has a 4 GB virtual-memory limit, so a plain `npm run build` can crash. Build with:

  ```bash
  NODE_OPTIONS="--disable-wasm-trap-handler --max-old-space-size=1200" \
  MALLOC_ARENA_MAX=1 UV_THREADPOOL_SIZE=2 RAYON_NUM_THREADS=1 TOKIO_WORKER_THREADS=1 \
  npx vite build
  ```

  Or build on another machine and upload `.output/`.
- Restart the app after a build by changing `tmp/restart.txt` (or use the Restart button in the Node.js Selector).

## Known issues / roadmap

- Bijoy converter: ‘র-ফলা’ and some conjuncts convert incorrectly (e.g. প্রেম).
- Phonetic typing differs from common layouts for some words.
- Cursor can jump while typing in the editor.

## License

All rights reserved © লিখন টুলস. The original source and published build
archive are proprietary and are not licensed for reuse or redistribution; see
[LICENSE](LICENSE). Third-party software and assets retain their respective
licenses.
