# ADTix Labs Website

Corporate website for **ADTix Labs Private Limited**, built as a static first version so it can be opened directly, deployed quickly, or migrated into Next.js later.

## Pages

- `index.html`
- `pages/about.html`
- `pages/services.html`
- `pages/products.html`
- `pages/careers.html`
- `pages/portfolio.html`
- `pages/security.html`
- `pages/contact.html`
- `portals/admin.html`
- `portals/client.html`

## Preview

Open `index.html` in a browser, or run:

```bash
node preview-server.mjs
```

Then visit:

```text
http://127.0.0.1:4173
```

## Next Build Step

When the public website content is finalized, the clean upgrade path is:

1. Move pages into a Next.js app router project.
2. Replace the static contact form with an API route or serverless form handler.
3. Add authentication for admin, client, and employee portals.
4. Connect products, careers, and portfolio content to a CMS or database.
