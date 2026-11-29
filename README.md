# Web Design Demos

Four static front-end demos, built in April 2025 with an AI design swarm: a SaaS sign-up flow, a print store, and two editorial lookbooks.

## The Demos

  + **SaaS landing**: `https://product.august.style/web-design/saas-landing`
    - A fictional project-management product, StreamlineOps.
    - The landing page has a CSS wave animation, six feature cards, and three pricing tiers.
    - The signup page (`/signup`) has live password checks and passkey detection.
    - The contact-sales page (`/contact-sales`) is a form for enterprise leads.
  + **Print store**: `https://product.august.style/web-design/print-store`
    - A Mid-Century Modern print series page with 12 prints.
    - A product page (`/product`).
  + **Summer lookbook**: `https://product.august.style/web-design/summer-lookbook`
    - Four parts of personality styled looks you can find using Google Lens.
    - Pages: the landing page, `/part-2`, `/part-3`, and `/part-4`.
  + **Autumn lookbook**: `https://product.august.style/web-design/autumn-lookbook`
    - Three parts.
    - Pages: the landing page, `/part-2`, and `/part-3`.

## How It's Built

  - Static, framework-free HTML, CSS, and JS.
  - No build step.
  - Font Awesome loads from cdnjs.
  - The SaaS and summer pages use Adobe fonts, self-hosted as WOFF2 on `cdn.august.style` and declared in each demo's `css/fonts.css`.

## Run Locally

```bash
cd demos && python3 -m http.server 8000
# open http://localhost:8000/web-design/saas-landing/
```

## Deploy

  - The Vercel project is `web-design-demos`, with Root Directory `demos`.
  - Its production branch is `design-site`, the repo's only branch.
  - `demos/vercel.json` sets clean URLs with no trailing slash.
  - The portfolio serves the demos at the same paths through a rewrite.

## Layout

  - Each demo's landing page is `demos/web-design/<demo>/index.html`.
  - Each other page is `demos/web-design/<demo>/<page>/index.html`.
  - Each demo keeps its own `css/`, `js/`, and `images/` beside its pages.

## Status

Built in April 2025. The site that first hosted these, `design.august.style`, is retired. Its homepage, its other two pages, and its working files (`projects/`, `assets/`, `index.html`) are still in this repo and will be removed.

## Contact

`sean@august.style`
