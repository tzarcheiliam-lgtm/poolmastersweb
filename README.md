# Pool Masters LA — Website

A production-quality, dependency-free static website for Pool Masters LA (premium pool remodeling, Los Angeles & Orange County). Built with semantic HTML, one shared CSS design system, and vanilla JS. No frameworks, no build step, no external CDNs.

---

## How to run it

It's a static site — any static server works. From this `website/` folder:

```bash
# Python (already used during the build)
python -m http.server 8842
# then open http://127.0.0.1:8842/
```

Or drag `index.html` into a browser (note: the estimate-form fetch and some features are best viewed over http://, not file://).

**Deploy:** upload the whole `website/` folder to any static host (Netlify, Vercel, Cloudflare Pages, S3, or standard hosting). Point the domain at it. Configure the host to serve `404.html` for unknown paths (Netlify/Vercel do this automatically; on Apache add `ErrorDocument 404 /404.html`).

---

## Pages created (10)

| Page | File | Notes |
|---|---|---|
| Home | `index.html` | Hero, services, trust, featured work, gallery, why, process, financing, CTA. Has LocalBusiness JSON-LD. |
| Services | `services.html` | All 8 services + new-construction note + process. |
| Service template | `service-pool-remodeling.html` | The reusable service-detail template (duplicate per service — see comment at top of file). |
| Projects / Gallery | `projects.html` | Filterable masonry gallery + lightbox. |
| About | `about.html` | Story, values, trust strip. |
| Financing | `financing.html` | Lyon Financial section + required disclosure. |
| Contact / Estimate | `contact.html` | Full estimate form with validation, loading, error & success states. |
| Privacy Policy | `privacy.html` | Structural template — **needs legal review**. |
| Terms of Service | `terms.html` | Structural template — **needs legal review**. |
| 404 | `404.html` | Custom, on-brand. |

**Design system:** `assets/css/styles.css` (tokens + components) · **JS:** `assets/js/main.js` · **Fonts:** self-hosted Fraunces + Inter in `assets/fonts/`.

Direction: *"Still water & California light"* — cool aquatic palette (deep teal-ink, pool teal, cool paper), Fraunces serif display + Inter body, and a recurring teal **"waterline"** motif. Deliberately not a generic contractor template.

---

## Real assets used (authentic Pool Masters photos only)

All imagery is from the authorized `Pool_Masters_Organized_Photos` folder, optimized for web into `assets/img/` (30 files, ~8 MB total). The real Pool Masters logo is in `assets/logo/` (original + a white-knockout version generated for dark backgrounds). Photos used include the umbrella/baja-shelf hero, aerial drone shots, night/evening pools, hillside pools, resurfaced pools, baja shelves, tile & spa close-ups, decking, fire & water features, and pergola/outdoor-living shots.

**No AI-generated project images were used.** No pools, backyards, people, or projects were generated or materially altered. Images were only resized/compressed and cropped for layout. No fabricated before/after pairs are shown (the site notes before/after is only used when both images are from the same project — none were available, so none are shown).

---

## Verified facts (from poolmastersla.com)

- **Phone:** (818) 643-6888 · **Address:** 4189 N. Nagle Ave., Sherman Oaks, CA 91423
- **License:** CSLB #1112793 · **Since:** 2010
- **Service areas:** Los Angeles County & Orange County
- **Tagline:** "Transforming outdoor spaces into personal paradises"

---

## ⚠️ Items needing confirmation before launch

1. **Email address** — `info@poolmastersla.com` is used as a placeholder (the live site masks it). Confirm the real address and update the footer + Contact page + `mailto:` links.
2. **Financing partner** — the brief specifies **Lyon Financial**; it was not verified on the current site. Confirm the partner and the final financing **disclosure language** (Financing pages currently carry a placeholder disclosure).
3. **Consent / disclosure text** on the estimate form is a clearly-marked **placeholder** (TCPA + privacy). Legal/Pool Masters must supply the exact wording before launch.
4. **Privacy Policy & Terms** are structural templates — **must be reviewed by counsel** (incl. CCPA/CPRA).
5. **Business hours** — not found on the current site; not shown. Add if desired.
6. **Social links** — the current site references YouTube and an Instagram handle (`@topteambuildersanddesign`) that may belong to a related brand. Confirm the correct handles; none are linked yet.
7. **Ventura County** — the current site lists LA + Orange County only. Ad campaigns mention Ventura. Confirm the true service area (copy currently says "Los Angeles & Orange County").
8. **Open Graph / canonical URLs** assume the production domain `https://poolmastersla.com/`. Adjust if deploying elsewhere.

*(No awards, reviews, ratings, guarantees, pricing, timelines, or financing rates were invented anywhere on the site.)*

---

## Remaining GoHighLevel / backend work

The estimate form is fully built on the front end (validation, loading, error, success). It is **not yet wired to a backend** — it currently simulates a successful submit.

**Integration point:** `assets/js/main.js`, in the `#estimate-form` submit handler, clearly marked `GOHIGHLEVEL INTEGRATION POINT`. To go live:

1. Set `SIMULATE = false`.
2. Replace the simulated timeout with a `fetch()` POST to your **GoHighLevel** inbound webhook or form/API endpoint (sample code is in the comment).
3. Map the form fields (`name`, `phone`, `email`, `zip`, `service`, `description`, `timing`, `ownership`, `consent`, `photos`) to your GHL contact/opportunity fields.
4. For **photo uploads**, GHL webhooks don't accept files directly — send them to your file store (or use a GHL form/upload widget) and pass URLs. Confirm how Pool Masters wants photos handled.
5. Do **not** hardcode API keys in `main.js` (client-side). Use a GHL webhook URL or a small server/edge function to keep credentials private.
6. Add server-side validation and spam protection (honeypot/reCAPTCHA) on submit.

Also recommended for launch: analytics + the Meta Pixel/Conversions API (ties into the existing ad campaign), a `sitemap.xml`, and a `robots.txt`.

---

## Technical notes

- **Accessibility:** semantic landmarks, labelled form fields, visible keyboard focus, `aria-current` on active nav, reduced-motion respected, tap-to-call links.
- **Performance / CWV:** self-hosted fonts with `font-display:swap` + preload, hero `srcset` + `fetchpriority`, `loading="lazy"` on below-fold images, explicit `width`/`height` to avoid layout shift, no JS libraries.
- **Responsive:** breakpoints at 1000 / 820 / 520px; mobile burger menu, sticky mobile call+estimate bar, stacked forms and grids.
- **SEO:** per-page titles/descriptions, canonical tags, Open Graph + Twitter cards, LocalBusiness structured data on the homepage. Legal pages are `noindex`.
