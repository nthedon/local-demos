# Changelog

## 2026-12-15 / 2026-12-16 — 3-Option Showcase, Security Hardening, Real-Time CRM & Telegram Alerts

### 1. Security Audit & Hardening
- **Published static demos (`local-demos`):**
  - Added strict `Content-Security-Policy` and `<meta name="referrer" content="no-referrer">` across all 460 client files and root pages.
  - Kept all `option-1/2/3.html` pages 100% script-free (`default-src 'none'`, zero `<script>` tags) and sandboxed preview iframes on showcase pages.
  - Added branded root `index.html`, `404.html`, and `robots.txt` (`Disallow: /`) so the root domain no longer exposes a default GitHub Pages 404 or client slugs.
  - Added `rel="noopener noreferrer"` on external links and attributed Stripe Payment Links (`?client_reference_id=<slug>_opt<1|2|3>`).
- **Local generator & pipeline (`002-treg-engine`, kept private outside this repo):**
  - Patched Stored & DOM XSS vulnerabilities in the legacy static dashboard generator (`dashboard.py` — safe JSON script escaping + HTML escaping for all scraped fields).
  - Added path-traversal defenses for external `place_id` cache files (`enrich.py`) and strict slug allowlist + directory containment checks (`build_site.py`).
  - Hardened `intake.html` (DOM node creation instead of `innerHTML`, CSP, 24-hour PII draft TTL) and `onepager.py` (escaped template fields + `--disable-javascript` on headless Chrome PDF renders).
  - Updated `DELIVERY.md` to deploy paid client sites to dedicated Cloudflare Pages projects (preventing accidental overwrite of `local-demos`'s `demos.micountllc.com` CNAME) and documented safe post-sale Google Business Profile (GBP) website updates.

### 2. Three Website Generations & Interactive Client Showcase
- Upgraded `build_site.py` to generate **3 distinct website designs** plus an interactive chooser landing page for all 115 leads:
  - **Option 1 — Classic Local Pro:** Polished original trade layout with refined typography, service descriptions, operating hours, and estimate form.
  - **Option 2 — Bold Industrial / Dark Craft:** High-contrast dark architectural theme with condensed display typography, live Google review telemetry card, numbered service matrix, operating hours, and quote form.
  - **Option 3 — Warm Neighborhood / Trust-First Editorial:** Sunlit ivory/sand editorial theme with serif display typography, monogram badge, featured neighbor quote spotlight above the fold, trust pillars, operating hours, and quote form.
- **Showcase Landing Page (`/<slug>/index.html`):**
  - 3-card live scaled preview gallery + full-screen interactive viewer with quick option switcher tabs (`1 | 2 | 3`) and **Desktop / Mobile** viewport toggle (full-bleed edge-to-edge on real phones; 390px phone bezel preview on desktop).
  - Removed cold top-bar price shock (`Private Preview · Free to Explore`) and added 1-tap **`I Like This →`** / **`Text Wilder About Opt N`** SMS deep-link CTAs alongside attributed Stripe Claim links.
  - Cleaned ALL-CAPS scraped business names (title-cased with natural brand names in copy) and filtered backhanded 5-star reviews with automatic backup-review replacement.

### 3. Real-Time Click Notifications (Cloudflare Worker → Telegram)
- Deployed hardened Cloudflare Worker at `https://ping.micountllc.com/e` sending instant Telegram push alerts with device + city/state on `open`, `option`, `sms`, and `claim` events.
- Bot/crawler User-Agent filtering, strict Origin checks, and encrypted Cloudflare Worker secrets (zero secrets in HTML or git).
- Added **phantom iOS Safari tab-reload protection** (12-hour per-slug `localStorage` cooldown + navigation-type check + real user interaction gate so suspended tabs restored in Safari never re-fire `open`) and a **`?mute=1` / `?mute=0`** self-exclusion switch for internal testing.

### 4. Local Real-Time Prospecting CRM (Private Local Tooling)
- Built a zero-dependency Python 3 + SQLite local CRM server (`crm_server.py` + `crm_ui.html` + `crm.db`) for live prospecting:
  - Instant-save pipeline stages, live editable lead details/notes, **native 1-touch Click-to-Call (`tel:`) & pre-filled Click-to-Text (`sms:`) with automatic timeline logging**, dynamic call scripts, attributed Stripe link copiers, timestamped activity log, live custom-copy rebuilds, CSV/JSON export, and local 3-design modal previews.
  - High-contrast **Light / Dark mode** toggle persisted to `localStorage`.
  - Built-in **Post-Sale Delivery & Google Business Profile (GBP) Checklist** with 1-click SMS templates for 2-minute owner walkthroughs and Agency Manager invites.
  - Enforces `CRM_AUTH_TOKEN` authentication whenever bound beyond `127.0.0.1` for safe hosting on a main PC / Tailscale.
