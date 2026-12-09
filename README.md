# Versalo landing page

One-page landing for Versalo (fictional): translate a Shopify store into 30 languages in one click.

- Single static `index.html`, inline CSS and JS, no external requests (fast mobile PageSpeed).
- Signup form with client-side validation; on success pushes
  `window.dataLayer.push({event: "generate_lead", plan: "starter"})` and shows a message without reloading.
- SEO: title, meta description, Open Graph tags + `og-image.png` (1200×630), canonical.

## Deploy
Replace `SITE_URL` in `index.html` with your real domain (e.g. `versalo-demo.netlify.app`), then deploy the folder to Netlify / Vercel / GitHub Pages.
