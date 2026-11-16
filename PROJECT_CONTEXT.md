# PROJECT_CONTEXT — লিখন টুলস (Likhon Tools)

> সর্বশেষ হালনাগাদ: 2026-10-17 (পুশের প্রস্তুতি — README রিরাইট ও PROJECT_CONTEXT ফাইনাল)।
> কার্যফোল্ডার: **`C:\Users\UseR\Likhontools-remove-lovable`** · শাখা: **`remove-lovable`** · রিমোট: `https://github.com/Emran-Hossain26/Likhontools-converter-Module.git`
> dev সার্ভার: port **8080** · সাইট: `https://www.likhontools.com`

**এক লাইনে:** TanStack Start (SSR) + React 19 + Supabase দিয়ে বানানো দ্বিভাষিক (bn/en) টুল-ডিরেক্টরি — ৬টি বিল্ট-ইন টুল, ৮টি ক্লায়েন্ট-সাইড কনভার্টার মডিউল (`/tool/<slug>`), ১১-প্যানেলের রিয়েল অ্যাডমিন, বিজ্ঞাপন/স্পন্সর সিস্টেম, দুই-স্তরের অ্যানালিটিকস ও কাস্টম-HTML মেইনটেনেন্স মোড।

---

## ১. Git অবস্থা (পুশের আগে)

- **কমিট হয়েছে:** `8700bcf` (মূল সোর্স) · `56730af` ("Remove Lovable dependency")
- **বাকি (uncommitted):** ~৩৮ পাথ — modified: `README.md`, `public/.htaccess`, `src/{components/SiteHeader.tsx,lib/{modules/host.ts,modules/builtin.ts,supabase.ts},routes/{__root,admin,advertise,index,tool/$slug}.tsx,styles.css}`, `public/modules/file-converter/*`, `scripts/vite-modules-plugin.ts` · নতুন (untracked): `src/admin/**`, `src/components/{AdSlot,MaintenanceGate}.tsx`, `src/lib/track.ts`, ৮টি মডিউল ফোল্ডার, `_vendor/*` (৫টি লাইব্রেরি), `supabase/{admin-panel,ads-public-read,grant-super-admins,run-in-new-project,tracking}.sql`, `supabase/functions/ga-report/*`, `PROJECT_CONTEXT.md`
- `.gitignore` ঠিক আছে: `node_modules`, `.output`, `.env.*`, `/Likhontools-converter-Module/` বাদ যায় — **`.env.local` কখনো পুশ হবে না**
- পুশ: `git add -A && git commit -m "..." && git push -u origin remove-lovable` (তারপর GitHub-এ PR দিয়ে `main`-এ মার্জ করতে পারেন)

## ২. ফ্রেমওয়ার্ক ও টুলচেইন

TanStack Start 1.168.60 (SSR, entry `src/server.ts`) · TanStack Router 1.170.41 (file-based) · React 19.2 · Vite 8.1.5 (সরাসরি `vite.config.ts` — Lovable wrapper নেই) · Tailwind 4.2.1 (`src/styles.css` টোকেন) · TypeScript 5.8 · Vitest 4.1 · nitro `node-server` (`.output/`) · supabase-js 2.117.3।
কমান্ড: `npm run dev` (8080) · `npm run build` (**শুধু NTFS ড্রাইভে** — E: exFAT-এ `readlink→EISDIR` ক্র্যাশ) · `npm run test` · `npm run new-module` · `npm run pack-module`। শুধু **npm**।

## ৩. রাউটিং, হোম, হাব

- রুট: `/`, `/bangla-typing`, `/converter`, `/image-resizer`, `/passport-photo`, `/age-calculator`, `/cgpa-calculator`, `/contact`, `/advertise`, `/admin`, `/tool/$slug`
- হোম: sticky হেডার + টুল-সার্চ + টাইপিং/৪-স্লাইড হিরো; ৮-টাইল গ্রিড (`EXCLUDED_HOME_MODULES`-এ ৬ সাব-টুল + ২ হাব লুকানো)
- হাব: `file-converter` (৪ অফিস কনভার্টার), `other-converters` (ছবি↔PDF)
- `.htaccess`: `api/`,`modules/`,`tool-seo.php` সরাসরি; `/tool/<slug>`→`tool-seo.php`; বাকি→`index.html` (SPA) + CSP (AdSense + `frame-src 'self'`)
- AGENTS.md নিয়ম: হোম `/`-এ; থিম ও ভাষা হেডারে (localStorage: `likhontools-theme`, `likhon-tools-language`)

## ৪. i18n, ডার্ক মোড, UI কনভেনশন

i18n: `src/lib/i18n.tsx` (`bn`|`en`, ডিফল্ট bn) — প্রতিটি স্ট্রিং bn+en। ডার্ক মোড: `<html>.dark` + সাইট টোকেন (`src/styles.css`)। মডিউলে scoped `.lkm-*` · অ্যাডমিনে `.adm-*` · hero/ad `.hero-*`/`.hs-*`/`.ad-slot` — সব সাইট টোকেন থেকে, তাই ডার্ক/লাইট অটো। প্রতিটি কনভার্টারে: আপলোড বাটন + প্রগ্রেস বার + ডাউনলোড/সেভ বাটন + privacy badge + সীমাবদ্ধতা নোট।

## ৫. মডিউল সিস্টেম (একমাত্র পথ)

- `public/modules/<slug>/` = `module.json` + `index.js` (+`assets/`) · manifest-এ bn+en বাধ্যতামূলক · হোস্ট `/tool/$slug` (`src/lib/modules/host.ts`) · প্রোডাকশনে `/api/modules.php` + 60s ক্যাশ
- **dev ফিক্স:** `scripts/vite-modules-plugin.ts` `/modules/*` স্ট্যাটিক সার্ভ করে (নইলে Vite 8-এ dev-এ সব মডিউল ভাঙা)
- সক্রিয় ৮টি: `image-to-pdf` · `pdf-to-image` · `pdf-to-word` (২ মোড: টেক্সট/হুবহু-ছবি) · `word-to-pdf` · `excel-to-pdf` · `ppt-to-pdf` · `file-converter` (হাব) · `other-converters` (হাব)
- `_vendor`: pdf-lib 1.17.1 · pdfjs 4.8.69 · mammoth 1.8.0 · xlsx 0.18.5 · jszip 3.10.1 (বাকি: jspdf, autotable, docx, noto font)
- **কনভার্শন হুক:** `host.ts`-এর `downloadBlob` → `trackConversion(slug)` — সব মডিউলে একটাই হুক

## ৬. অ্যাডমিন প্যানেল (`/admin`, v2 — রিয়েল)

| ফাইল | কী |
|---|---|
| `src/routes/admin.tsx` | auth গেট (Supabase email/password; `app_metadata.role==='admin'` না হলে অটো sign-out) |
| `src/admin/AdminPanel.tsx` | লেআউট + `useAdmin` context + সাইডবার + টপবার (Ctrl+K প্যালেট, View-as role, demo মাস্ক, ভাষা, থিম, প্রোফাইল, **লগআউট**) + টোস্ট/undo + ডায়ালগ |
| `src/admin/data.ts` | Supabase লেয়ার + ডিফল্ট fallback + `isMissingTable()` + image resize + ট্র্যাকিং/GA লোডার |
| `src/admin/panels/panels-core.tsx` | Overview · Stats · Modules · Messages (+চার্ট হেল্পার) |
| `src/admin/panels/panels-content.tsx` | Ads & Sponsors · Site settings (ব্র্যান্ড/যোগাযোগ/সোশ্যাল/মেইনটেনেন্স+HTML আটাচ/ট্র্যাকিং টগল) |
| `src/admin/panels/panels-system.tsx` | Admins · VPS engine (সিমুলেশন) · Backup · Log · Profile+Permissions ম্যাট্রিক্স |
| `src/styles.css` (`.adm`) | মকআপ ডিজাইন → সাইট টোকেনে স্কোপড |

**সেটিংস-রাইট প্যাটার্ন (গুরুত্বপূর্ণ):** সব সেভ ref-ভিত্তিক + **সিরিয়াল কিউ** (`settingQueue`) + টেক্সটে ৬০০–৭০০ms debounce — stale/out-of-order লেখা আর ممکن নয়। **লোডের সময় ref-গুলোও সিঙ্ক হয়** (একবার ভুলে ছবি মুছে গিয়েছিল — ফিক্সড)।

**ডাটাবেস:** `ct_modules` (পাবলিক read) · `ct_settings` (brand/maintenance/ads/engine/perms/tracking; ads+maintenance+tracking পাবলিক read) · `ct_stats` · `ct_admin_profiles` (রোল super/admin/mod; প্রথম লগইনে অটো-তৈরি) · `ct_admin_log` · `ct_ad_slots` (৭ স্লট; পাবলিক read) · `ct_sponsors` (পাবলিক read) — সব RLS `is_site_admin()`-এ।

**সীমা:** auth অ্যাকাউন্ট = Supabase Dashboard → Users; প্যানেল-রোল শুধু UI-গেটিং; Engine key সেভ হয় না; impressions/stats আসল হয় ট্র্যাকিং SQL চালালে।

## ৭. মেইনটেনেন্স মোড

- `src/components/MaintenanceGate.tsx` + `__root.tsx` — `ct_settings.maintenance.on` হলে পাবলিক সাইটে মেইনটেনেন্স স্ক্রিন; **অ্যাডমিন সেশন ও `/admin` ব্যতিক্রম**; যেকোনো ত্রুটিতে **fail-open**
- **প্রাধান্য ক্রম:** কাস্টম HTML > ছবি/GIF > লেখা (তিনটাই প্যানেল থেকে সেট করা যায়)
- **কাস্টম HTML:** পুরো স্ক্রিন জুড়ে `srcDoc` iframe (`sandbox="allow-scripts allow-same-origin allow-popups allow-forms"`) — কাউন্টডাউন/স্ক্রিপ্ট/থিম-টগলসহ ইউজারের ডিজাইন চলে; ≤২০০ KB; আপলোড/বদলান/প্রিভিউ/মুছুন
- **যাচাইকৃত:** ইউজারের ডিজাইন (২৩,১৮৫ অক্ষর) লাইভ কাউন্টডাউনসহ গেট থেকে রেন্ডার ✓ — ডিভাইস-টেস্টে দৃশ্যমান না হওয়ার কারণ ছিল: **লগইন থাকা অ্যাডমিন সেশন** (ডিজাইনেই ব্যতিক্রম)
- ছবি: JPG/PNG অটো-রিসাইজ (৯০০px) · GIF/WebP অ্যানিমেশন অটুট (≤২ MB raw)

## ৮. অ্যানালিটিকস — দুই স্তর

- **স্তর ১ · নিজস্ব (কোড সম্পূর্ণ; SQL বাকি):** `supabase/tracking.sql` (ct_track RPC + `ct_presence`/`ct_device_days`/`ct_hour_stats`, RLS admin-read, `tracking` সেটিং) · ক্লায়েন্ট `src/lib/track.ts` (হুক: `__root`-এ visit+presence-ping, `host.ts`-এ conversion) · কুকি-মুক্ত, অ্যাডমিন/বট বাদ
- **স্তর ২ · GA4 (কোড সম্পূর্ণ; Google সেটআপ বাকি):** `supabase/functions/ga-report/index.ts` + `README.md` (৫ ধাপ, dashboard-only) — দেশ/সোর্স/নির্ভুল ডিভাইস/গড় সময়/বাউন্স
- Stats প্যানেলে প্রতি কার্ডে ব্যাজ: **নিজস্ব / GA / নমুনা**; টগল: Site settings → ট্র্যাকিং (Analytics)

## ৯. বিজ্ঞাপন ও স্পন্সর

- `src/components/AdSlot.tsx` — হোমে `top`/`bill`/`rect`/`mb100` + সব `/tool/*`-এ `top`; স্পন্সর ব্যানার (`Sponsored` ব্যাজ, `rel="sponsored nofollow"`) বা AdSense unit; ডিভাইস/পেজ/তারিখ/pause চেক; শর্ত না মিললে কিছুই রেন্ডার হয় না
- **auto-wire:** স্পন্সর সেভ করলেই স্লট `src=sponsor, sponsor_id` হয়ে চালু (`assignSponsorToSlot`); ডিলিটে detach
- advertise পেজের "জানতে যোগাযোগ করুন" → `/contact`; স্লট মকআপ/ওয়্যারফ্রেম প্রিভিউ লাইভ আপডেট হয়

## ১০. যাচাইয়ের লগ (সংক্ষেপ)

বিল্ড পাস (একাধিকবার) · ৮ মডিউল+vendor HTTP 200 · রেজিস্ট্রি skipped-none · হোম ৮ টাইল/ডুপ্লিকেট ০ · sticky/সার্চ/টাইপিং/স্লাইড/হিরো ✓ · advertise CTA → `/contact` ✓ · bill-ব্যানার লাইভ ✓ · social auto-save+delete-persist ✓ (ডিজাইন স্ক্রিনশটসহ) · maintenance: টগল পার্সিস্ট + কাস্টম HTML রেন্ডার ✓ · প্যানেল UI (১১ প্যানেল) fake-session-এ রেন্ডার-যাচাই ✓ (পরে সেশন মুছে ফেলা) · slow/wrong-write race ফিক্স ✓

## ১১. টুলচেইন কমান্ড ও ডিপ্লয়

`npm run dev` (8080) / `build` (NTFS) / `test`। cPanel রেকমেন্ডেড Static+PHP: `.output/public/` + `public/{api,modules}` + `tool-seo.php` + `.htaccess` + `config.php`; হোস্টিং env-এ `VITE_SUPABASE_*`; মডিউল বদলে `api/.cache/modules.json` ডিলিট। বিস্তারিত `CPANEL_DEPLOYMENT.md`, `README.md`।

## ১২. পরবর্তী কাজের কিউ

1. **পুশ:** `git add -A` → commit → `git push -u origin remove-lovable` (README/PROJECT_CONTEXT সহ)
2. **`supabase/tracking.sql` চালান** → Analytics লাইভ (ভিজিট/কনভার্শন/অনলাইন/ডিভাইস/২৪-ঘণ্টা/Top modules); প্যানেলের ট্র্যাকিং টগল তখনই কার্যকর
3. ঐচ্ছিক — **GA4 সেটআপ:** `supabase/functions/ga-report/README.md` ধাপ ১–৫ (দেশ/সোর্স কার্ড আসল হবে)
4. ঐচ্ছিক — `npm run test`; মডিউলগুলোর আসল-ফাইল ব্রাউজার-টেস্ট; `cgpa-calculator` হোম-কার্ড ফেরানোর সিদ্ধান্ত
5. ভবিষ্যৎ — VPS সার্ভার ইঞ্জিন (Gotenberg; scaffolding: `config.php` + `ctx.api.convert`), jspdf/docx/noto vendor যোগ
