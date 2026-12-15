# zalv.store — Static Build for GitHub Pages

This zip contains the **pre-built static site** for **zalv.store**, ready to deploy to GitHub Pages.

## Quick deploy to GitHub Pages

### Option A — Drag & drop (fastest)

1. Unzip this file. You'll get a folder named `out/` containing `index.html`, `404.html`, `.nojekyll`, `_next/`, and route folders.
2. Create a new public GitHub repository, e.g. **`zalv-store`** (the repo name matters — see "About the URL" below).
3. Upload **the contents of `out/`** to the root of the repo (not the `out/` folder itself — the files inside it). Use the GitHub web UI ("Add file → Upload files") or:
   ```bash
   cd out
   git init
   git add .
   git commit -m "deploy zalv.store"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/zalv-store.git
   git push -u origin main
   ```
4. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
   - Branch: `main`
   - Folder: `/ (root)`
   - Save.
5. Wait 1–2 minutes. Your site goes live at:
   ```
   https://<USERNAME>.github.io/zalv-store/
   ```

### Option B — GitHub Actions (auto-rebuild on push)

If you want to rebuild from source on every push, use the Next.js GitHub Pages workflow. See:
https://nextjs.org/docs/app/building-your-application/deploying/github-pages

This zip is the **already-built** version (Option A), so you don't need Actions to use it.

## About the URL and basePath

This build was created with `NEXT_PUBLIC_BASE_PATH=/zalv-store`, which means all asset URLs are prefixed with `/zalv-store/`. This matches a GitHub Pages URL of the form:

```
https://<USERNAME>.github.io/zalv-store/
```

**If you want a different URL:**

| Target URL | Repo name | What to do |
|---|---|---|
| `https://<USERNAME>.github.io/zalv-store/` | `zalv-store` | Use this zip as-is |
| `https://<USERNAME>.github.io/<OTHER>/` | `<OTHER>` | Rebuild (see below) with `NEXT_PUBLIC_BASE_PATH=/<OTHER>` |
| `https://<USERNAME>.github.io/` (root) | `<USERNAME>.github.io` | Rebuild with `NEXT_PUBLIC_BASE_PATH=/` |
| Custom domain (`https://yourdomain.com/`) | any | Rebuild with `NEXT_PUBLIC_BASE_PATH=/` |

## Rebuilding from source

The full Next.js source is at `/home/z/my-project/zalv-store/`. To rebuild the static bundle after editing:

```bash
cd zalv-store
NEXT_PUBLIC_STATIC_EXPORT=1 NEXT_PUBLIC_BASE_PATH=/zalv-store npm run build
```

The output goes to `out/`. Zip it and redeploy.

## What works on GitHub Pages

✅ All public pages: home, shop, categories, product detail, FAQ, shipping, size guide, contact
✅ Customer login & register (data stored in browser localStorage)
✅ Cart, checkout flow, payment page (4 methods: Transfer / E-Wallet / Card / COD)
✅ Order history (`/account`)
✅ Admin dashboard (`/admin`) — login with `admin@zalv.store` / `admin123`
✅ Add / edit / delete products with photo upload (stored in browser localStorage)

## What does NOT work on GitHub Pages

❌ **Cross-device data sync** — each visitor's browser has its own cart, account, and orders. Admin-added products only appear in that admin's browser. For shared data, you need a real backend (PostgreSQL, Supabase, Firebase, etc.).
❌ **Real online payment** — the payment page is a simulation. For real payments, integrate Midtrans / Xendit / Stripe.
❌ **Server-side image optimization** — disabled (Next.js Image Optimization needs a server). Product images load directly from Unsplash.

## Demo accounts

- **Admin:** `admin@zalv.store` / `admin123`
- **Customer:** `demo@zalv.store` / `demo123`

## Tech stack

- Next.js 14.2.35 (App Router, static export)
- React 18
- TypeScript
- Tailwind CSS 3.4 (pastel theme: lavender / peach / mint / cream)
- Zustand 5 (state management with localStorage persistence)
- lucide-react (icons)

## Folder structure of this zip

```
out/
├── index.html              ← Home page
├── 404.html                ← GitHub Pages uses this for 404s
├── .nojekyll               ← Tells GitHub Pages to skip Jekyll (so _next/ works)
├── _next/                  ← JS/CSS bundles
│   ├── static/
│   └── ...
├── shop/                   ← /shop/index.html
├── category/
│   ├── baju/index.html
│   ├── sepatu/index.html
│   └── tas/index.html
├── product/                ← Pre-rendered product pages
│   ├── kaos-oversize-essential-cream/index.html
│   └── ... (18 products total)
├── login/index.html
├── register/index.html
├── account/index.html
├── admin/                  ← Admin dashboard
├── checkout/index.html
├── payment/index.html      ← Reads ?orderId=XXX from URL
├── faq/index.html
├── shipping/index.html
├── size-guide/index.html
└── contact/index.html
```

That's it — upload and go live. 🎉
