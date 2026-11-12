# yovision.site

Static site for https://yovision.ai, deployed with Cloudflare Workers (static assets).
No build step: `npx wrangler deploy` uploads the `public` folder as is.

- `wrangler.jsonc` — deploy configuration
- `public/index.html` — the whole site (HTML, CSS and JS in one file)
- `public/404.html` — page for unknown addresses
- `public/_headers` — response headers applied by Cloudflare
- `public/robots.txt`, `public/sitemap.xml` — search engine configuration
- `public/llms.txt` — plain-text summary of the site for AI assistants
