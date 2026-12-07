# Cat Bot SEO site

Static article site for Cat Bot (Discord). Plain HTML, no build step, no JavaScript.

Live at <https://blog.catbot.wiki/> (GitHub Pages, custom domain via `CNAME`).

## Structure

```
index.html                                  article list (home)
how-to-make-your-discord-server-more-active/
  index.html                                article
assets/css/style.css                        all styles
assets/img/                                 images
404.html
robots.txt
sitemap.xml
.nojekyll                                   tells GitHub Pages to serve files as-is
```

Every article lives in its own folder with an `index.html`, so its URL has no
`.html` suffix: `/how-to-make-your-discord-server-more-active/`.

## Adding an article

1. Copy an existing article folder and rename it to the slug you want
   (lowercase, hyphenated, no dates).
2. Replace the `<title>`, `<meta name="description">`, `<link rel="canonical">`,
   the `og:*` tags, the visible `<h1>`, and the JSON-LD block.
3. Keep one `<h1>`, use `<h2>` for sections, and give each section a stable `id`
   that the table of contents links to.
4. Link back to `../` and to at least one other article, including a
   &ldquo;Keep reading&rdquo; list at the end of the page.
5. Add the URL to `sitemap.xml` and to the list in `index.html`.
6. Include the Cat Bot invite link once in the body and once in the CTA block:
   `https://top.gg/bot/966695034340663367`.

## SEO checklist per article

- Title under ~60 characters, description 140–160 characters, both unique.
- Canonical URL on the page, matching the sitemap entry.
- Descriptive `alt` text on every image, plus `width`/`height` and `loading="lazy"`.
- Open Graph and Twitter card tags filled in.
- Article, BreadcrumbList and (when present) FAQPage structured data.
- At least two internal links and one authoritative external link
  (the [Cat Bot Wiki](https://catbot.wiki/) is the natural source).
- Visible publish date and `<time datetime="...">`.

## Base URL

Assets are linked relatively and work at any path. Absolute URLs (canonical,
Open Graph, JSON-LD, sitemap, robots) point at `https://blog.catbot.wiki`. If the
domain changes, replace it everywhere:

```sh
grep -rl 'blog.catbot.wiki' . --exclude-dir=.git \
  | xargs sed -i 's|https://blog.catbot.wiki|https://your-domain.example|g'
```

## Publishing

GitHub Pages serves the repository root of `main`. `CNAME` holds
`blog.catbot.wiki`. Every push to `main` publishes within a minute, so check the
live page after pushing.
