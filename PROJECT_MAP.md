# OpenBiz Portal — Ultra-Light Self-Hosted Django Business Portal, Live CRM & CI/CD Engine

**OpenBiz Portal** is a lightweight, zero-bloat business portal and CRM built on **Django 6 + PostgreSQL / SQLite + Gunicorn + Nginx**. Originally engineered for real-world IT automation and consulting operations, it is now stripped of personal credentials and shared freely with humanity.

## Why OpenBiz Portal?
- **Ultra-Light Stack:** Pure Django + PostgreSQL/SQLite + Gunicorn + Nginx. No heavy SPA bundles, no Webpack build steps, no Redis overhead. Runs smoothly on any affordable Ubuntu VPS.
- **Live AJAX Without Page Reloads:** Lead forms, service calculators, reviews, and client/dispatcher ticket status updates work asynchronously via `fetch()` with instant messenger webhook alerts.
- **Full CRM & Minute-Balance Ticketing:** Client cabinet (`/cabinet/`) with prepaid minute balance and live status tracking, Specialist cabinet (`/partner/`) with validated time logging (1–600 min cap), and Dispatcher admin panel (`/manage/`).
- **Zero-Media-Query Fluid CSS:** Single compact stylesheet powered by modern CSS `clamp()`, Grid, and Flexbox — adapts seamlessly from 4K monitors to mobile screens with a 4-dot mobile menu.
- **Signature «Teleport» & Live HEX-Jokes Module (`/teleport/`):** Built-in developer easter egg featuring a live AJAX-polling feed of hexadecimal-encoded IT jokes with one-click client-side UTF-8 / Windows-1251 decoding, a plain-language tech dictionary, and interactive AI Oracles.
- **Production Security & SEO:** 3-layer XSS protection (`SanitizePostMiddleware`, template auto-escaping, safe DOM nodes), fail-closed `DEBUG=False` checks, CSP headers, Schema.org JSON-LD markup, dynamic `sitemap.xml`, `robots.txt`, and an SEO blog (`/blog/`).

## Indestructible Ubuntu CI/CD Pipeline
```text
Local Repo (Laptop) -> git push -> GitHub Actions (pytest suite) -> SSH Auto-Deploy to Ubuntu VPS -> Gunicorn Restart
```

## Quick Start (5 Minutes)
```bash
git clone https://github.com
cd openbiz-portal
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # Customize your brand name, secret key & webhook URL
pytest                 # Run automated regression test suite
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Support Open Source
Released under **GNU Affero General Public License v3.0 (AGPLv3)**. If this codebase saves you weeks of work, support the author (recommended minimum: **$5** in **USDT TRC-20**).
