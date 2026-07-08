# SheIsMe — Online Store

A Next.js e-commerce site for **SheIsMe**, anti-tarnish stainless steel jewellery.
Includes a shop grid, product pages, cart, and Stripe checkout — ready to deploy on Vercel.

## What's inside

- `app/` — pages (home, shop, product, cart, checkout)
- `components/` — Header, Footer, ProductCard, cart logic, checkout form
- `lib/products.ts` — your product catalog (edit this to add real products)
- `app/api/checkout/route.ts` — creates a Stripe Checkout session

Your logo (`public/brand/logo.png`) and three real product photos are already
wired in: **Wildflower Bead Necklace**, **Sweetheart Charm Necklace**, and
**Ocean Charm Bracelet**. The remaining five products still use placeholder
illustrations (a brushed-steel shimmer effect) until you send more photos —
see "Add your real products" below.

## 1. Run it locally

You'll need [Node.js](https://nodejs.org) 18+ installed.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## 2. Add your real products

Open `lib/products.ts`. Each product looks like this:

```ts
{
  slug: "aria-pendant-necklace",   // used in the URL — keep it unique, lowercase, no spaces
  name: "Aria Pendant Necklace",
  category: "Necklace",            // "Necklace" | "Ring" | "Earrings" | "Bracelet"
  price: 1499,                     // in rupees, no commas
  compareAt: 1999,                 // optional — shows as a struck-through "was" price
  description: "...",
  details: ["...", "..."],         // bullet points shown on the product page
  shape: "necklace",               // controls the placeholder illustration shape
  featured: true                   // shows on the homepage "Bestsellers" row
}
```

Add, remove, or edit entries freely — the shop and product pages update automatically.

### Using real photos instead of the illustrations

The product cards and product pages already know how to show a real photo —
you just need to point a product at one:

1. Drop your photo into `public/products/` (e.g. `public/products/nova-ring.jpg`).
2. In `lib/products.ts`, add two fields to that product:
   ```ts
   image: "/products/nova-ring.jpg",
   imageAlt: "Gold stainless steel band ring on a hand"
   ```
3. That's it — the illustration is automatically replaced by your photo everywhere
   that product appears (shop grid, homepage, product page).

Or just send the photos here and I'll wire them in for you.

## 3. Turn on payments (Stripe)

The checkout button calls `/api/checkout`, which creates a real Stripe Checkout session.
Until you add a Stripe key, checkout will show a friendly "payments aren't configured yet" message.

1. Create a free account at [stripe.com](https://stripe.com) and finish activation
   (needed to accept real payments in India).
2. In the Stripe Dashboard, copy your **Secret key** (Developers → API keys).
3. Add it as an environment variable named `STRIPE_SECRET_KEY`:
   - Locally: create a `.env.local` file with `STRIPE_SECRET_KEY=sk_live_...`
   - On Vercel: Project → Settings → Environment Variables

No other code changes are needed — the checkout flow is already wired up.

## 4. Deploy to Vercel

**Option A — from GitHub (recommended):**
1. Create a new GitHub repository and push this folder to it.
2. Go to [vercel.com/new](https://vercel.com/new), sign in, and import that repository.
3. Vercel auto-detects Next.js — just click **Deploy**.
4. Add the `STRIPE_SECRET_KEY` environment variable in Project Settings before going live.

**Option B — Vercel CLI (no GitHub needed):**
```bash
npm install -g vercel
vercel
```
Follow the prompts; running `vercel` again later redeploys.

## 5. Connect your domain

Once deployed, go to Project → Settings → Domains in Vercel and add your domain
(e.g. `sheisme.in` or `www.sheisme.com`), then follow Vercel's DNS instructions.

## Design notes

- Palette: cool platinum white, graphite ink, brushed steel, warm brass/gold, soft blush.
- Fonts: Fraunces (display) + Work Sans (body) + JetBrains Mono (prices, like a hallmark stamp).
- Signature detail: a light "shine sweep" across product illustrations, echoing the
  brand's anti-tarnish, light-catching material story.

## Need changes?

Come back any time with this project and ask for edits — new products, a different
color palette, WhatsApp/COD ordering instead of Stripe, a blog, size guide, or anything else.
