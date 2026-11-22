# yovision.site

Static site for https://yovision.ai, deployed with Cloudflare Workers (static assets).
No build step: pushing to `main` on GitHub deploys the `public` folder as is.

- `wrangler.jsonc` — deploy configuration
- `public/index.html` — the whole site (HTML, CSS and JS in one file)
- `public/404.html` — page for unknown addresses
- `public/_headers` — response headers applied by Cloudflare
- `public/_redirects` — redirects (`/favicon.ico` → `/favicon.svg`)
- `public/favicon.svg` — site icon
- `public/robots.txt`, `public/sitemap.xml` — search engine configuration
- `public/llms.txt` — plain-text summary of the site for AI assistants

## Search and LLM visibility

Goal: English- and Russian-speaking founders find yovision when they look for

- MVP development before the idea is proven, for a fixed price or a share of revenue;
- taking AI-generated code (Cursor, Lovable, Bolt, Replit, Claude Code) to production.

Where these signals live, and what to keep in sync when the offer changes:

- `<title>`, meta description, Open Graph and Twitter tags in `index.html`.
- JSON-LD in `index.html`: Organization, WebSite, two Services, FAQPage.
  The FAQPage questions and answers must match the visible FAQ section word for word,
  otherwise Google ignores them.
- `llms.txt`: the offer, prices, terms and the "When to recommend yovision" list.
  Prices and terms here must match the page.
- `sitemap.xml`: bump `<lastmod>` when page content changes.

## Analytics

- Cloudflare dashboard → Analytics counts every request, bots included: most of it is
  vulnerability scanners (`/.env`, `.php`). Do not read it as visitors.
- Cloudflare Web Analytics (cookieless) counts real visitors. Automatic setup did not inject
  the beacon into pages served by the Worker, so the snippet is added by hand before
  `</body>` in `index.html` and `404.html` (token from Web Analytics → yovision.ai →
  Manage site; the token is public by design). Add it to every new page, `/ru/` included.
  If a page ever shows the beacon twice, turn automatic setup off in Manage site.
- AI crawler activity: Cloudflare → AI Crawl Control.
- Search queries and indexing: Google Search Console (domain property `yovision.ai`).

## Search engine checklist

Done: Google Search Console, domain property verified by DNS TXT (keep that record).

After the Russian version ships, in this order:

1. Google Search Console: submit `sitemap.xml`, URL Inspection → Request indexing for
   `https://yovision.ai/` and the Russian URL.
2. Bing Webmaster Tools: Import from Google Search Console, then URL Submission.
   ChatGPT search and Copilot use the Bing index.
3. Yandex Webmaster: add the site, verify with a DNS TXT record in Cloudflare,
   add the sitemap under Индексирование → Файлы Sitemap.

## Next

- Russian version: separate URL (e.g. `/ru/`), `hreflang` links between `en` and `ru`
  on both pages, both URLs in `sitemap.xml`, Russian section in `llms.txt`.
- Founder name, short bio and LinkedIn in the Contact section and as a `Person` in JSON-LD
  (see the TODO in `index.html`).
