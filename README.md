# sisyphe

Company site for Sisyphe LLC ("AI that acts in the world"). Quarto, static, no execution at render time. The founder's employer is deliberately never named on the site.

## Pages

| File | Page |
|---|---|
| `index.qmd` | Work-first home: headline, a wall of work (Kiln loop, Sideman, Dandelion), the perceive–reason–act loop, closer |
| `sideman.html` | Plain HTML redirect to Sideman's own site (slegroux.github.io/sideman/), kept so old links work. Not a `.qmd`, so it stays out of the sitemap |
| `course.qmd` | The ten-lesson course |
| `projects.qmd` | What Sisyphe has built since 2023, as an index and catalogue entries tagged perceive, reason or act (old `lineage.html`, `instruments.html` redirect here) |
| `services.qmd` | Services and proof (old `work.html` redirects here) |
| `about.qmd` | What Sisyphe does, a short founder bio, and a catalogue of the work before Sisyphe |
| `404.qmd` | Page not found |

## Sideman recording

`assets/work/sideman-demo.mp4` is cut from `site/demo.mp4` in the Sideman repo: 3.5–11 s and 23.5–28 s (the loop), then 35.1–43.8 s (the filter), each cropped to 1344×840 and scaled to 1200×750. The prompts shown over it are text in `index.qmd`, switched at 12 s.

## Render

```bash
quarto preview      # live at http://localhost:4200-ish
quarto render       # writes _site/
```

## Deploy

`.github/workflows/pages.yml` renders and publishes to GitHub Pages on every push to `main`. In the repo settings, set Pages → Source to **GitHub Actions** once.

## Domain

`sisyphe.ai` is registered by someone else (checked 2026-09-28). `site-url` in `_quarto.yml` is the GitHub Pages URL until a domain is chosen. When one is, change `site-url`, add a `CNAME` file containing the bare domain at the repo root, and list it under `project.resources` in `_quarto.yml` so Quarto copies it into `_site`.

## SEO

Quarto emits title/description, Open Graph and Twitter cards, `sitemap.xml` and `robots.txt`. `canonical-url: true` adds a canonical link to every page except the 404. On top of that: `_seo.html` adds JSON-LD (Organization, founder Person, and a SoftwareApplication each for Sideman, Dandelion and Kiln) to every page's head, and `assets/brand/og.png` (1200×630, headline beside a Kiln still) is the site-wide share image, forced on pages that contain a photo via `image:` front matter. Regenerate the card from the scratch HTML in the session notes if the tagline changes. Update the URLs in `_seo.html` when the domain changes. When a product's licence changes, update its status in `index.qmd` and `projects.qmd` and its `license` in `_seo.html`: Kiln is source available (PolyForm Noncommercial), not open source.

### Google Search Console (next step)

1. Open https://search.google.com/search-console, add a **URL prefix** property for `https://slegroux.github.io/sisyphe/` (switch to a **Domain** property once a domain exists, verified by DNS TXT).
2. Pick the **HTML tag** method, copy the `content` value, paste it into the commented `<meta name="google-site-verification">` in `_seo.html`, uncomment, commit, push, wait for the deploy, then click Verify.
3. Sitemaps → submit `https://slegroux.github.io/sisyphe/sitemap.xml`.
4. Bing Webmaster Tools can import the Search Console property in one click.
5. After a domain move: add the new property, resubmit the sitemap, and use Change of Address.

## Analytics

Google Analytics 4 (`G-5085ZZWCCV`, the same property as the personal site; reports split by hostname and by the content group `Sisyphe`), loaded from `_ga.html` rather than Quarto's `website.google-analytics` so that page views carry the content group. Quarto's cookie consent (`website.cookie-consent` in `_quarto.yml`) runs with `type: implied`: a notice, GA on unless the visitor opts out under "Cookie preferences" in the footer. The notice's wording is set in `_cookie-notice.html` and its look in `styles.css`. For an opt-in banner (GA off until the visitor accepts), switch to `type: express`.

## Theme

`theme.scss` (light, the default) and `theme-dark.scss` (dark) use Bricolage Grotesque and IBM Plex, warm off-white and near-black grounds, and International Klein Blue as the accent (`#1F3FD1`, lifted to `#3B5BFF` on dark). Three layer colours mark perceive, reason and act.
