# gecko-ss.com

Static marketing site for Gecko Services & Solutions, hosted on Cloudflare Pages.

- `public/` static site
- `functions/api/contact.js` form relay (needs `CONTACT_WEBHOOK_URL` env var)
- Deploy: automatic. Cloudflare Pages is connected to this repo; every push to `main` builds and publishes gecko-ss.com.
- Brand assets (new faceted gecko logo, Dec 2026): `public/assets/brand/`
