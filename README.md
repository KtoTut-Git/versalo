# Versalo landing page

One-page landing for Versalo (fictional): translate a Shopify store into 30 languages in one click.

- Single static `index.html`, inline CSS and JS, no external requests (fast mobile PageSpeed).
- Signup form with client-side validation; on success pushes
  `window.dataLayer.push({event: "generate_lead", plan: "starter"})` and shows a message without reloading.
- SEO: title, meta description, Open Graph tags + `og-image.png` (1200×630), canonical.

## Live
https://ktotut-git.github.io/versalo/

Hosted on GitHub Pages (branch `main`, root). `canonical`, `og:url` and `og:image` in `index.html` point to the live URL.
