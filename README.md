# Local Business Website Demos (`demos.micountllc.com`)

Static GitHub Pages repository hosting **115 customized 3-option website showcases** for local trade businesses, built by [Make It Count](https://micountllc.com).

## Per-Client Showcase Structure

Each `/<slug>/` directory contains four static files:

| File | Purpose |
|---|---|
| `index.html` | Interactive **3-Option Client Showcase** landing page with live scaled previews, full-screen interactive viewer, **Desktop / Mobile** viewport toggle, 1-tap SMS reply CTA, and attributed Stripe claim links |
| `option-1.html` | **Classic Local Pro** — polished clean trade layout (`Plus Jakarta Sans` + `Inter`), service descriptions, operating hours, estimate request form, zero JS |
| `option-2.html` | **Bold Industrial / Dark Craft** — dark architectural layout (`Barlow Condensed` + `Inter` + `JetBrains Mono`), live rating telemetry card, numbered service matrix, operating hours, estimate request form, zero JS |
| `option-3.html` | **Warm Neighborhood / Trust-First Editorial** — sunlit warm ivory palette (`Fraunces` serif + `Plus Jakarta Sans`), monogram emblem, featured homeowner review above the fold, trust pillars, estimate request form, zero JS |

## Root Hardening Files
- `index.html` & `404.html` — branded private preview portal placeholders (no client slug enumeration).
- `robots.txt` — `Disallow: /` alongside `<meta name="robots" content="noindex,nofollow">` on every preview page.

## Security & Privacy Controls
- Strict `Content-Security-Policy` and `Referrer-Policy: no-referrer` meta tags on all generated pages.
- Zero inline JavaScript on all `option-1/2/3.html` templates; sandboxed preview iframes on showcase pages.
- Stripe claim links pass `?client_reference_id=<slug>_opt<1|2|3>` for clean checkout attribution.
- Real-time click alerts route through a separate Cloudflare Worker (`ping.micountllc.com`) with encrypted secrets — **no bot tokens, chat IDs, or credentials exist in this repository**.
- Self-exclusion switch for internal testing: append `?mute=1` to any preview URL once to mute alerts on that browser/device (`?mute=0` re-enables).

See [CHANGELOG.md](./CHANGELOG.md) for the full history of updates.
