# Rizzo & Michiels — Labor Law Attorneys

![Astro](https://img.shields.io/badge/Astro-5.9-BC52EE?logo=astro&logoColor=white) ![Website Carbon](https://img.shields.io/badge/Website%20Carbon-A%2B-brightgreen) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)

A website built for Christine Rizzo and Stephanie Michiels, labor law attorneys based in Brussels. The project was approached with care for detail: clean architecture, multilingual support, and content fully managed through flat files — no database, no unnecessary complexity.

**Stack:** Astro 5 SSG · Tailwind CSS · Decap CMS · Netlify
**Languages:** French (default) · English · Italian
**Live admin:** `/admin/` (Decap CMS, Git Gateway)

---

## Content Architecture

All content is managed through YAML files and Markdown — no database involved.

```mermaid
graph TD
    CMS["Decap CMS<br/>/admin/"] -->|writes| YAML["src/content/<br/>YAML + Markdown"]
    YAML -->|validated by| SCHEMA["config.ts<br/>Zod schemas"]
    SCHEMA -->|feeds| BUILD["Astro Build<br/>SSG"]
    BUILD -->|deploys| NETLIFY["Netlify<br/>Static hosting"]

    YAML --> CONFIG["site-config.yml<br/>Single source of truth<br/>(contact, team & lawyers)"]
    YAML --> BLOG["blog/{lang}/*.md"]
    YAML --> PAGES["page collections<br/>home, travailleurs,<br/>employeurs, europeennes…"]
    YAML --> I18N["ui-translations/{lang}.yml<br/>Interface strings"]
```

**Single source of truth:** contact information (email, phone, Cal.com links) is defined once in `src/content/config/site-config.yml` and propagates site-wide through a dedicated utility. Component-level hardcoding should be avoided.

---

## Multilingual Routing

| URL pattern | Language | Notes |
| --- | --- | --- |
| `/fr/*` | French | Default language |
| `/en/*` | English | |
| `/it/*` | Italian | |
| `/` | — | Redirects to `/fr/` via `netlify.toml` |

Invalid language params fall back to `/fr/`. All routes are generated via `getStaticPaths()`, with trailing slashes consistently enforced.

---

## Quick Start

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # type-check + production build
npm run preview   # preview dist/ locally
```

---

## Common Tasks

### Update contact information or lawyer details

Edit the member in the CMS under « Page Équipe → Membres — nom, photos, coordonnées (commun aux quatre langues) », or in `src/content/config/site-config.yml`: `team` (name, portraits, LinkedIn, order) and `lawyers` (phone, e-mail, optional `calendarLink` Cal.com URL), linked by a stable `id`. The CTA component reads them; translated texts live in `profile.yml`.

### Add a blog article

Create a Markdown file at `src/content/blog/{lang}/{slug}.md` with the required frontmatter. It will appear in listings without further configuration.

### Add a new page

1. Create `src/pages/[...lang]/[pagename].astro`
2. Implement `getStaticPaths()` for the three language codes
3. Load translations with `getUiTranslations(currentLang)`
4. Add a content collection in `src/content/config.ts` if the page has managed content

### Update team photos

Team images live in `public/assets/images/` as optimized WebP files. The `profile.yml` collection supports two image fields: `teamImages` (square crops for the homepage grid) and `profileImages` (portrait format for individual profile pages). Profile pages fall back to `teamImages` when `profileImages` is not set.

### Modify navigation

Edit `src/content/navigation/site-navigation.yml`.

### Run SEO validation

```bash
./scripts/run-seo-tests.sh        # meta tags and structure
./scripts/run-bot-tests.sh        # crawler behavior
./scripts/run-migration-tests.sh  # 301 redirects, canonicals, sitemap
./scripts/run-dns-tests.sh        # DNS health: NS, DNSSEC, SSL, redirects, GSC readiness
./scripts/run-dns-tests.sh --quick # DNS-only (no HTTP checks)
./scripts/submit_indexnow.sh      # submit URLs via IndexNow
```

---

## Project Constraints

| Constraint | Detail |
| --- | --- |
| No TypeScript | JavaScript only; `astro check` runs type inference via JSDoc |
| Static output only | SSG, no SSR or serverless functions |
| Content-first | All page content in YAML/Markdown, not in component files |
| No hardcoded contact data | Always use `getContactInfo()` from `src/utils/contact-info.js` |

---

## Deployment

Deployed on Netlify via automatic Git push to `main`. Build command: `astro check && astro build`. Output: `dist/`.

**DNS:** Both `rizzo-michiels.be` (primary) and `crizzo-avocate.be` (alias) are on Netlify DNS, enabling automatic CDN-level alias redirects.

**Email DNS.** Netlify DNS also holds the Brevo verification TXT at the apex and the DKIM CNAMEs at `brevo1._domainkey` and `brevo2._domainkey` for `rizzo-michiels.be`. Keep the Microsoft 365 SPF record separate from the verification TXT. Update the single `_dmarc` TXT in place to preserve aggregate reporting. After DNS changes, verify the records and confirm domain authentication in Brevo.

Redirects and cache headers are configured in `netlify.toml`. The CMS branch target is set on line 3 of `public/admin/config.yml` — it should point to `main` in production.

---

## Performance

All pages are pre-built at deploy time (SSG) and served as static files via Netlify Edge CDN over HTTP/2. There is no server-side rendering at runtime.

| Metric | Value |
| --- | --- |
| Website Carbon rating | A+ — 0.02 g CO2 per visit — cleaner than 97% of pages tested globally |
| EcoIndex | B (80/100) |
| TTFB | ~200 ms (Netlify Edge CDN, HTTP/2) |
| Rendering | Zero server-side rendering — all pages pre-built at deploy time |

---

## Contact

**Guillaume Gustin** — independent design and development
[hello@pwablo.be](mailto:hello@pwablo.be) · [pwablo.be](https://pwablo.be)
