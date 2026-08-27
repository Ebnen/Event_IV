# Olivia Dunne Root Foundation — Charity Website

A 5-page static site (plain HTML/CSS/JS, no build step) for a nonprofit working across child malnutrition, education access, and pediatric cancer support.

## What's inside
- `index.html` — Home
- `about.html` — About / team / principles
- `programs.html` — The three programs in detail
- `stories.html` — Case stories (names redacted, photo placeholders)
- `donate.html` — Interactive donation form (amount + frequency selector)
- `contact.html` — Contact form + direct contact info
- `assets/style.css` — Shared design system
- `assets/main.js` — Nav toggle + animated stat counters

## Deploy to Vercel (2 minutes)

**Option A — Drag and drop**
1. Go to https://vercel.com/new
2. Drag the whole `charity-site` folder onto the page
3. Click **Deploy** — Vercel auto-detects it as a static site, no config needed

**Option B — CLI**
```bash
npm install -g vercel
cd charity-site
vercel        # preview deploy
vercel --prod # production deploy
```

**Option C — GitHub**
1. Push this folder to a GitHub repo
2. In Vercel: **New Project** → import repo → Deploy
3. Every push to `main` auto-deploys

No build command or output directory setting is needed.

## Before you launch — required changes

- **Organization name & logo**: currently "Olivia Dunne Root Foundation" — swap the CSS circle `.brand .mark` for a real logo.
- **Photos**: every image slot is a clearly-labeled dashed placeholder. Replace with your client's own professionally shot or properly licensed photography — for any photo of a child, confirm a signed parent/guardian consent form (release) is on file before publishing, which is standard practice for humanitarian orgs and often legally required.
- **Donate button**: not connected to a payment processor. Wire it to Stripe, Donorbox, GiveButter, or PayPal Giving Fund.
- **Contact form**: not connected to a backend. Wire to Formspree, Resend, or your email provider.
- **Statistics**: all numbers (meals served, children enrolled, etc.) are illustrative placeholders — replace with verified, real figures before publishing, especially anything used in fundraising claims.
- **501(c)(3) / EIN line, address, phone**: all placeholders in the footer — replace with real registration details.
- **Case stories**: replace placeholder case studies with real, consent-cleared stories once available.

## Notes
- Fully responsive, keyboard-focus visible, respects `prefers-reduced-motion`.
- No external dependencies besides Google Fonts (Fraunces, Inter, IBM Plex Mono) — safe to self-host the fonts later if you want zero external requests.
