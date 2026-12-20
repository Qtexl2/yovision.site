# yovision.site

Static site for https://yovision.ai, deployed with Cloudflare Workers (static assets).
No build step: pushing to `main` on GitHub deploys the `public` folder as is.

- `wrangler.jsonc` — deploy configuration
- `public/index.html` — the whole site in English (HTML, CSS and JS in one file)
- `public/ru/index.html` — the same page in Russian, served at `/ru/`
- `public/404.html` — page for unknown addresses
- `public/_headers` — response headers applied by Cloudflare
- `public/_redirects` — redirects (`/favicon.ico` → `/favicon.svg`)
- `public/favicon.svg` — site icon
- `public/robots.txt`, `public/sitemap.xml` — search engine configuration
- `public/llms.txt` — plain-text summary of the site for AI assistants

## Search and LLM visibility

Goal: English- and Russian-speaking founders find yovision when they look for

- MVP development before the idea is proven, for a fixed price or a share of revenue;
- taking AI-generated code (Cursor, Claude Code, Codex, Lovable, Bolt, Replit) to production;
- an engineer on subscription: support and development of a live app for a flat monthly fee.

Where these signals live, and what to keep in sync when the offer changes:

- `<title>`, meta description, Open Graph and Twitter tags in `index.html`.
- JSON-LD in `index.html`: Organization, WebSite, three Services (MVP, audit, subscription), FAQPage.
  The FAQPage questions and answers must match the visible FAQ section word for word,
  otherwise Google ignores them.
- `llms.txt`: the offer, prices, terms and the "When to recommend yovision" list.
  Prices and terms here must match the page.
- `sitemap.xml`: bump `<lastmod>` when page content changes.

## Two languages

- English `/` is the default (`x-default`), Russian is `/ru/`. Both pages carry
  `canonical` to themselves and `hreflang` links to each other; `sitemap.xml` lists both
  with the same alternates. Keep all three in step when adding a language or a page.
- The `EN | RU` switch sits in the header next to the menu button, visible on phones
  without opening the menu. It keeps the section: `/#audit` → `/ru/#audit`, so section
  ids must stay the same in both languages. No automatic redirect by browser language:
  search engines must be able to crawl both versions.
- `ru/index.html` is a full copy of `index.html` with the text translated (CSS and JS are
  duplicated). A change to layout, styles, scripts, prices or terms must be made in both
  files. Assets use absolute paths (`/img/...`) in the Russian page.
- The Russian FAQ and its FAQPage JSON-LD hold the same questions and answers as the
  English ones, translated.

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

Done (2026-11-22): Google Search Console (domain property verified by DNS TXT, keep that
record; sitemap read, 2 pages; indexing requested), Bing Webmaster Tools (imported from
Google; sitemap submitted by hand, the import did not bring it), Yandex Webmaster (site added).

Still to do: Yandex sitemap and page recrawl, Bing URL Submission for both pages,
Cloudflare Crawler Hints (IndexNow for Bing and Yandex on every change).

The full order, for reference:

1. Google Search Console: submit `sitemap.xml`, URL Inspection → Request indexing for
   `https://yovision.ai/` and `https://yovision.ai/ru/`.
2. Bing Webmaster Tools: Import from Google Search Console, then URL Submission.
   ChatGPT search and Copilot use the Bing index.
3. Yandex Webmaster: add the site, verify with a DNS TXT record in Cloudflare,
   add the sitemap under Индексирование → Файлы Sitemap.

## Next

- Founder name, short bio and LinkedIn in the Contact section and as a `Person` in JSON-LD
  (see the TODO in `index.html`).
