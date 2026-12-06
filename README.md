# Bloome

A responsive demo e-commerce site for the perfume brand **Bloome**: 8 eaux de parfum in 50 ml and 100 ml, priced in INR, with a shop grid, product pages, cart and a demo checkout. Built with React, TypeScript, GSAP ScrollTrigger and Lenis on a Vinext (Next.js-on-Vite) starter.

## Run it

```bash
pnpm install
pnpm dev        # http://localhost:5173
pnpm build      # production build
npx tsc --noEmit
```

Node 22.13+ and pnpm 11 are required.

## Where to change things

| What | File |
| --- | --- |
| **Perfumes: names, notes, prices, sizes, colours, badges** | `app/products.ts` |
| Free-shipping threshold, shipping fee, promo code (`BLOOM10`) | bottom of `app/products.ts` |
| Bottle artwork generator | `app/bottle.ts` |
| Shop, cart and checkout styles | `app/store.css` |
| All site copy (headlines, notes, story, bag text) | `app/page.tsx` — the `t` object at the top |
| Journal articles and care/privacy text | `app/page.tsx` — search for `article === 0` |
| Page title, description, favicon | `app/layout.tsx` |
| Editorial photography (Unsplash) | `app/photos.ts` |
| Colours and type | `app/globals.css` (`:root` variables) and `app/refresh.css` |

## Adding your own product photos

The repository ships without image or font files. To use real Bloome photography:

1. Put files in `public/assets/`, e.g. `bloome-hero.webp` (wide campaign shot, ~1672×941 or larger) and `bloome-bottle.webp` (transparent bottle cutout, ~1086×1448).
2. For a perfume, replace its `image` in `app/products.ts` (e.g. `image: "/assets/rose-noir.webp"`). For the home banner, change `assets.hero` near the top of `app/page.tsx`.
3. Note that `.gitignore` excludes `*.webp`, `*.png`, etc. Remove those lines if you want images committed.

## Store features

- Shop grid with scent-family filters (Floral, Fresh, Woody, Oriental, Gourmand) and price sorting.
- Product pages with 50 ml / 100 ml size picker, notes pyramid and "you may also like".
- Cart saved in the browser: multiple perfumes and sizes, quantities, free-shipping progress bar, promo code `BLOOM10` (10% off).
- **Demo checkout**: contact and address form, UPI / Card / COD choice, order confirmation with an order number. No payment is taken and nothing is sent anywhere. To go live, connect a payment gateway such as Razorpay in `placeOrder()` in `app/page.tsx`.
- Search across all perfumes and notes; responsive layout; reduced-motion support.
