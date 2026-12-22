# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed
- **DNS health check**: `scripts/run-dns-tests.sh` now requires the cabinet's e-mail records (Microsoft 365 and Brevo) and fails if one is missing or duplicated. It used to advise removing them.

## [2026-12-22]

Production release (`release: 2026-12-22`): Astro 7 and security updates.

### Security
- **No critical or high npm vulnerability left**: Astro 7.5.3, Vite 8 and Sharp 0.35.6 fix the critical [AVIF advisory](https://github.com/advisories/GHSA-26w7-cxv4-gfx2). Unused integrations (Netlify SSR adapter, Tailwind integration, `astro-imagetools`, `astro-icon`, `astro-robots-txt`) are removed with their vulnerable dependencies. Nine moderate alerts remain, in build tools only.

### Changed
- **Brevo domain authentication (Netlify DNS)** — Published the verification TXT and both DKIM CNAMEs for `rizzo-michiels.be`. Added Brevo aggregate reporting to the existing DMARC record, keeping `p=none` and the Microsoft 365 SPF record unchanged. All four authoritative servers returned the expected records. The cabinet confirmed the domain authentication in Brevo on 2026-12-22.
- **Node 22.23.4 or later** is required; `.nvmrc` and Netlify use 22.23.5 (run `nvm use`).
- **Schemas** now live in `src/content.config.ts`. Content files and the CMS are unchanged.
- **Same rendering as before**: `compressHTML: true` keeps the spaces between inline elements, and the middleware keeps the `/` → `/fr/` fallback page.
- **`@astrojs/language-server` held at 2.16.16** (npm override), because 2.17.3 to 2.17.5 crash `astro check`. Remove it once a later version passes `npm run build`.

### Fixed
- **Footer « Services » link**: from another page, it now scrolls to the services section of the home page on the deployed site, instead of stopping at the top.
- **Blurry team portraits on high-density screens**: the portraits of Christine, Arnaud and Romain were stored at display size (500 px square, 533 px portrait), so the Image CDN never offered a sharper variant and re-encoded an already compressed file. They are re-exported from the cabinet's originals (RM-24) at up to 2x, same framing, and `cdnImage()` now offers a high-density variant as large as the source allows (e.g. 1.46x) instead of only an exact 2x, capped by the source height when cropping. Home cards and team portraits now ask the CDN for their real display size (250 px and 352 px instead of 500 px), so sharper portraits do not cost more bytes. Images served by the CDN are encoded at quality 85 instead of its default 75, which smoothed faces (about +8 KB per Retina portrait); SVG illustrations are not affected. Stephanie's portraits stay as they are until a higher-resolution original is available.

## [2026-10-14]

Production release (`release: 2026-10-14`, `7ad14f2e`): the October 2026 work (cabinet requests RM-1 to RM-12 and RM-17 to RM-27, Dutch locale, four-member team, staging workflow, Image CDN). Entries from « SVG sprite system » down were already live before this release but had never been versioned.

### Added
- **End-to-end check of the CMS photo path**: `scripts/verify-cms-photo.mjs` runs a real Decap CMS (decap-server local backend) on a scratch copy of the repo and replays what the cabinet does in « Page Équipe → Membres »: a photo over 5 MB is refused with « Le fichier est trop volumineux. »; a 4.7 MB photo uploaded as Romain's square portrait lands in `public/assets/images` and changes only that field in `site-config.yml`; a Netlify-like build then serves it on the team page through the Image CDN (500 × 500). Not part of `npm test` (about 15 s, needs network for decap-server); the CDN itself is only exercised on a real deploy.
- **Permanent staging at `staging.rizzo-michiels.be`**: long-lived `staging` branch (Netlify branch subdomain). The client reviews the next version there and edits content through `/admin/`, whose commits land on `staging`. Only `main` and `staging` remain; dead branches were deleted and Netlify deploys only these two.
- **Per-branch CMS**: branch deploys and deploy previews run `scripts/set-cms-branch.mjs`, which points Decap at the deployed branch (name validated) instead of `main`. `public/admin/config.yml` stays on `main` in git; no more manual switch.
- **Back-sync workflow** (`.github/workflows/sync-main-into-staging.yml`): every push to `main` (including client CMS edits in production) is merged into `staging`; a conflict opens one GitHub issue instead of guessing. Active once the file reaches `main`.

- **CMS photos served resized (#42)**: portraits, profile photos and local blog thumbnails go through the Netlify Image CDN on Netlify builds: resized and cropped to their display size, AVIF/WebP for the browser, and a 2x variant only when the upload is wide enough (never upscaled). Raster illustrations (hero, team, contact) are resized without cropping; SVG stays as is. Remote blog thumbnails (Unsplash, Pexels) keep Astro's build-time optimisation. Local dev, preview and tests keep the original files. Measured on staging: home 398 → 384 KB and team page 299 → 286 KB, since the current portraits were already reduced by hand; the real gain is on new uploads, e.g. a 2 MB photo ships at 79 KB (231 KB on high-density screens). No extra cost on the credit-based Free plan (transformations are not metered separately). `scripts/verify-image-cdn.mjs` checks a Netlify-like build.
- **Upload limit and format advice on every CMS image field (#42)**: image fields refuse files over 5 MB (« Le fichier est trop volumineux. ») and each says what to upload (portraits 1000 × 1000 / 1200 × 1500 px, illustrations SVG, blog 1600 × 900 px, share images 1200 × 630 JPG). The Decap interface is now in French. Uploads from the Media tab or inside rich text are not capped: Decap only accepts the limit per field for its default library.

### Changed
- **No more contact form (#25)**: the form, its confirmation page and every « Message » / « Formulaire de contact » access are removed (home, header, Contact page, CMS). The Contact page keeps only the contact block (#32). The e-mail action is labelled just « E-mail » (Email/E-mail/E-mail), without inviting documents; the privacy policy no longer lists form data.
- **Header « Prendre rendez-vous » (#26)**: replaces « Nous contacter » in FR/EN/IT/NL as a mauve outlined button (employeur colour, AA contrast, filled on hover, visible focus), desktop and mobile; the dropdown lists Christine, Stephanie and Arnaud.
- **Booking on every profile (#27)**: « Prendre rendez-vous » replaces WhatsApp on the profiles of Christine, Stephanie and Arnaud and opens their own Cal.com calendar; no button without a valid calendar (Romain). One booking label « Prendre rendez-vous » (Book an appointment / Prendi appuntamento / Afspraak maken) across the contact block, team page and profiles.
- **Firm name in SEO (#28, completes #10)**: page titles, JSON-LD organisation, `/llms.txt` and site SEO settings name « Rizzo & Michiels »; gender-neutral « avocats », English « Lawyers »; Équipe descriptions in each page's language.
- **Profile paragraphs (#29)**: each line break typed in the CMS renders as its own paragraph (presentation and bio); EN/IT/NL presentations split at the French paragraph breaks.
- **Homepage portraits open the team section (#30)**: new CMS option « Vers la section de la page Équipe » (default); portraits link to `/{lang}/equipe/#{slug}`.
- **Cabinet feedback of 25–26/09 (Notion form)**: FR service CTAs renamed (« Nos services pour … », then EN/IT/NL); hero contact button removed, the remaining hero action is the primary teal « Découvrir nos services »; profile subtitle (« spécialiste… ») and WhatsApp removed on all profiles; Honoraires blocks reordered (first opinion → transparency & predictability → what fees cover) with the CMS fields in page order, EN/IT/NL translated from the client's FR, and no consultation price (#31).
- **Cabinet feedback of 29/09 (Notion form, RM-18 to RM-21)**: Honoraires renders the CMS markdown (bold titles, links, paragraphs) and gets an editable meta description in FR/EN/IT/NL (#39); « Besoin d'un premier avis ? » offers « Prendre rendez-vous » with each lawyer's calendar (#40); Arnaud and Romain show their e-mail on their profiles (#38); Italian header and contact block read « Prendi un appuntamento » (#37); Dutch first-meeting price aligned with fr/en/it.
- **Team photos easy to find in the CMS (RM-23)**: « Page Équipe » now holds two entries, « Membres — nom, photos, coordonnées (commun aux quatre langues) » (name, square and profile portraits, LinkedIn, order, phone, e-mail, Cal.com) and « Textes de la page et des profils (par langue) ». Member identity and contact details left « Paramètres généraux », so every setting lives in one place; the home Team block points to the photos and to the shared team illustration.
- **Cabinet feedback of 11/10 (Notion form, RM-22 to RM-26)**: Italian footer link « Politica sulla privacy » (RM-22); new portraits for Christine, Arnaud and Romain, square and profile formats (RM-24); EU civil-servant services aligned on the same five items in FR/EN/IT/NL, « Assistance and defence » in English (RM-25); Romain's display name « Romain Archalaüs Hautecourt », profile address and e-mail unchanged (RM-26).
- **Production content merged into staging**: the client's CMS edits from 8 and 11 September (Honoraires price, homepage copy) are now on `staging`, so the 1 October release cannot overwrite them. Homepage: FR/EN from staging, Italian copy written by Christine.
- **Decap preview pane disabled**: the unstyled preview is hidden; the staging site is the real preview.
- **Footer "Nos bureaux"**: the contact column now shows only the office address, on two lines with an explicit "Ouvrir dans Google Maps ↗" link (label editable in Decap, FR/EN/IT/NL). Phones and emails remain in the contact banner above.
- **Team page**: every member gets the same icon buttons (appointment, phone, email, full profile), placed under the portrait on desktop; the role line is larger and distinct from body text; a compact teal banner titles the page, echoing the services pages.
- **Homepage team section**: "Découvrir l'équipe" is now a real link to the team page below the portraits instead of non-clickable text above them.
- **DNS: Microsoft 365 domain verification (#24)**: added TXT `MS=ms69676448` at the apex in Netlify DNS (19 September 2026) so the cabinet can create `info@rizzo-michiels.be`. The earlier attempt failed because the record went to Infomaniak, which is only the registrar since the April migration. Records must go in Netlify DNS. As of 23 September only this TXT exists: no MX, SPF, autodiscover, DKIM or DMARC, so the domain receives no email yet. The MX and DKIM values are tenant-specific and will be added once Christine completes verification and Microsoft displays them.

### Fixed
- **Lists drifting between languages (cause of RM-25)**: each language is edited on its own screen in the CMS, so in March a service was removed in FR and IT but kept in EN, and NL was later translated from FR. `tests/content-consistency.spec.js` now fails when a list on the EU institutions, workers or employers page has a different number of points in FR/EN/IT/NL (SEO keywords excluded), and each of these lists in the CMS reminds to keep the 4 languages aligned. The EU services icon picker now offers the icons the page renders (`CheckSquare` instead of the unused `Search`), so saving no longer risks dropping an icon.
- **Header booking rows did nothing on click**: the deferred Cal.com loader only handles links, and the header dropdown rows (desktop and mobile) were `<button>`s. They are now links to each lawyer's calendar, like every other booking entry, with a plain-link fallback if the embed fails.
- **Staging build broken 25–28/09**: the client emptied the lawyer `title` field in the CMS while the schema required it, so every staging deploy failed and no CMS edit showed up. `title` is optional (CMS and Zod), hidden when empty, with `role` as fallback in JSON-LD, `/llms.txt` and the CMS list summary.
- **Honoraires rendering**: the « Points » list no longer splits free text on commas; the Transparency intro keeps its paragraphs; stray CMS hard-break backslashes removed.
- **More specs read CMS copy from the content**: team, team-editing, EU institutions and Belgian services specs take names, roster order, career lines, publications, home promises and section texts from the YAML through `tests/helpers.ts`, after the cabinet's edits broke three of them. Negative checks (text that must no longer appear) and the scripted test fixtures stay literal. WebKit is installed locally, so `mobile-safari` runs too.
- **Tests no longer pin CMS copy**: service and homepage specs read expected titles, questions and answers from the content YAML (the PDF fixture is gone), so legitimate cabinet edits don't break the suite. Chromium: 159/159.
- **CMS navigation could not be saved**: a required but unused "Texte du copyright" field in Navigation blocked every save. The field now lives in general settings, where the footer reads it.
- **Security**: staging and deploy previews are always `noindex, nofollow` (only `CONTEXT=production` can be indexed); Decap CMS is pinned to 3.16.3 with subresource integrity instead of `^3.1.2` from unpkg. A full history scan found no committed secret.
- **Lighthouse and agentic browsing checks**: the language selector now has an accessible label in FR/EN/IT/NL, and Cal.com loads only after an explicit appointment request. The deployed `feat/oct-2026-romain-nl-seo` preview reaches 100/100 for Best Practices, Accessibility and SEO, plus 3/3 Agentic Browsing on mobile and desktop (Lighthouse 13.4.1, 14 September 2026).

### Added
- **Cabinet and individual contacts (#19, incorporating #13)**: four central phone numbers, three Cal.com calendars (Christine, Stephanie and Arnaud), and responsive individual contact cards with phone, email, WhatsApp and LinkedIn icons. Every member now shows an e-mail (Arnaud and Romain added 29/09, #38); Romain has no booking control.
- **Editable contact settings**: shared cabinet address/email, member directory with validated optional calendars, localized action labels/order and shared illustration in Decap. Form notification recipients remain managed independently in Netlify.
- **Revised homepage and four-member team (#12)**: stable profile identities, shared portraits and ordering, independent introductions and biographies, and editable content and metadata in Decap across FR/EN/IT/NL.
- **Belgian services (#20)**: complete workers and employers copy, shared editable sections and situations, localized fee links and metadata. French source preserved; translations and editorial choices await cabinet review before production.
- **Dutch locale (`nl`) across the whole site** (#11): routes, language picker, navigation, hreflang, sitemap, `/llms.txt` and Decap CMS. `nl` is declared once in `src/config/locales.ts`; every page, schema and test loop derives from that list. An `nl:` block was added to the fourteen multilingual YAML files, translated from the French source block. **The Dutch copy is an AI pre-translation — cabinet linguistic review is required before production, especially on the legal pages.**
- **Decap CMS "Nederlands" tab** on the eleven `single_file` collections (via the existing field anchors), plus a `blog-nl` collection and `src/content/blog/nl/`. No Dutch blog articles yet — an empty NL blog list renders correctly.
- **SVG sprite system** (`SvgSprite.astro`, `Icon.astro`): inline Feather icon SVGs replaced by a single `<symbol>` sprite sheet + `<use>` references for icons used 2+ times (calendar, mail, phone, chevron-down, map-pin, globe). Reduces DOM nodes by ~3-5 per icon instance. Sprite included once in `BaseLayout.astro`.
- **DNS health check script** (`scripts/run-dns-tests.sh`): comprehensive migration health check — DNSSEC status, NS propagation, SSL certs, redirect chain analysis, GSC readiness, SEO signals. Supports `--quick` flag for DNS-only checks.

### Fixed
- **Playwright `mobile-safari` project is green** (#17): `tests/footer-navigation.spec.ts` queried the desktop-only footer column (`hidden md:block`) on a mobile viewport, where the links live in collapsed `<details class="md:hidden">`. A helper now opens the visible accordions when `isMobile`, exercising the real phone journey instead of skipping it. `tests/european-institutions.spec.ts` hid a genuine test bug: a page-wide `a[href="/{lang}/honoraires"]` locator with `.first()` resolved to the **header** nav link (hidden on mobile), so the assertion never checked the two section CTAs it claimed to. Scoped to `main` with an explicit `toHaveCount(2)`. Test-side only, no `src/` changes. Full suite: 151 passed, 5 skipped, 0 failed.

### Changed
- **Tablet/mobile homepage**: compact centered header, smaller landscape-tablet logo, side-by-side hero from 640 px, mobile type/illustration sizing and aligned touch actions; tighter tablet service-card spacing.
- **Contact experience (#19)**: compact four-action banner without redundant descriptions, title above the actions, rounded hover states, restrained illustration motifs and softer form shadow. Footer now shows the address and general email under “Contact” (FR/EN/NL) / “Contatti” (IT), replacing the initial “Our offices, address only” brief at Guillaume’s request. Individual phone/email menus removed from the footer.
- **Form and legal contacts**: recoverable submission errors and loading states; form visibility also controls its entry points. Cabinet contact details resolve centrally on legal pages and structured data. Local tests simulate submissions and calendars; actual CMS saving, mailbox activation (#24), Netlify delivery and client translation review remain prerequisites for production acceptance.
- **Client UI corrections**: single separators between service sections, centered theme-colored service headers, compact mobile hero actions, non-clickable team discovery label per the client PDF and clickable portraits on homepage and team listing. Decap labels now reflect the approved portrait-link behavior.
- **Homepage hero**: balanced text/illustration grid, readable subtitle with yellow accent, consistent turquoise/outline actions and mobile button sizing; existing content and illustration preserved.
- **Preview UI refinement (#12, #20)**: clearer homepage service cards, consistent team/profile layouts, improved text contrast, contextual icons and preserved audience colors. Service pages now include section navigation and keyboard-accessible native accordions, with an expanded/accordion display choice in Decap for every language. Profile headings follow H1/H2 structure; legal copy, metadata and structured data are preserved.
- **`scripts/run-seo-tests.sh` derives its locales from `src/config/locales.ts`**: the page list and the hreflang assertion hardcoded `fr/en/it`, so a new language was silently untested. Shipping a locale now extends the suite without editing it.
- **`tests/helpers.ts`**: the career-timeline anchor was `Barreau de Bruxelles`, a French string absent from the translated timelines. Replaced with proper nouns that survive translation (`Reliance Littler`, `Fulbright`), which also fixes two pre-existing EN/IT failures.
- **`tests/seo-structured-data.spec.ts`**: the JSON-LD firm-node comparison named `en` and `it` explicitly and skipped `nl`; it now loops over every non-default locale.
- **Removed `src/content/legal-info/legal-info.yml` and the `legal-info` collection**: a diverged duplicate of `legal/legal-info.yml` that no page read and the CMS did not expose.
- **`CLAUDE.md` / `AGENTS.md`**: the supported-language list and the "validate language params" rule now point at `LOCALES` instead of repeating `['fr', 'en', 'it']`.
- **EcoIndex DOM optimization**: flattened redundant wrapper `<div>` elements in Header (dropdown inner div) and homepage (single-child flex container). Homepage DOM: 437→417, Europeennes: 546→541.
- **DNS configuration**: migrated `rizzo-michiels.be` from Infomaniak DNS (A record) to Netlify DNS for automatic CDN-level alias redirects and single-hop redirect chain (fixes GSC "Change of Address" validation).
- **Image optimization**: compressed 3 DSCF photos from 20 MB total to 1.1 MB (resized to 1600px, quality 80%). `dscf3258.jpg` 11MB→274KB, `dscf3259.jpg` 3.8MB→589KB, `dscf3286.jpg` 5.2MB→267KB.
- Components updated to use `Icon.astro` sprite references: `CTA.astro`, `Footer.astro`, `Header.astro`, `LanguagePicker.astro`
- `CLAUDE.md`: added Netlify DNS documentation, DNS health check script reference, updated maintenance pitfalls

- **Document PDF politique dossiers clients** (`public/assets/documents/politique-traitement-dossiers-clients.pdf`) : ajout du fichier et lien dans les Mentions légales (section "Données personnelles") dans les trois langues (FR/EN/IT), avec lien cliquable "accessible ici / accessible here / accessibile qui"
- Lien cliquable vers la Politique de confidentialité dans les Mentions légales (section "Données personnelles") — FR pointe vers `/fr/legal/privacy`, EN vers `/en/legal/privacy`, IT vers `/it/legal/privacy`

### Changed
- **Document Politique de protection des données** (`public/assets/documents/politique-traitement-dossiers-clients.pdf`) : remplacé par la version actualisée signée SRL Rizzo & Michiels (13/04/2026)
- **Vidéo honoraires** (`honoraires.astro`) : iframe YouTube remplacée par `youtube-nocookie.com` pour limiter les cookies tiers ; section TEST (bordure rouge) supprimée

### Changed
- **Photos d'équipe optimisées en WebP** : portraits de Christine Rizzo et Stephanie Michiels convertis en WebP optimisé — ~14-18 KB chacun contre 928 KB en JPG d'origine. Images dimensionnées à 500×500 (2× retina) pour la grille d'accueil, avec attributs `width`/`height` en HTML pour éviter le CLS
- **Nouveau champ `profileImages` dans `profile.yml`** : permet d'utiliser des variantes d'image par contexte (carré pour la page d'accueil, portrait pour les pages profil individuelles), avec fallback sur `teamImages`
- **Politique de confidentialité** (`privacy.yml`) — section "Données personnelles traitées" réécrite dans les trois langues : suppression de l'inexactitude "aucune donnée collectée" et ajout de la liste exhaustive des collectes réelles (formulaire de contact via Netlify Forms, Cal.com, données techniques Netlify hébergeur) avec mention des finalités et durées de conservation, pour conformité RGPD (CNPD belge)
- **README.md** : mis à jour pour refléter les deux avocates (Christine Rizzo & Stephanie Michiels), l'usage de Netlify Forms, la structure `public/assets/documents/`, les pages légales, et le tableau `lawyers` dans `site-config.yml`

- **European Institutions service section** (`/services/europeennes/`): new content collection (`src/content/europeennes/`), dedicated service page with trilingual content (FR/EN/IT), homepage expertise block, navigation dropdown links, and full Decap CMS configuration for client-side editing
- Tailwind color tokens for the new European Institutions section (`bleu-europeennes` palette)
- New "rm." monogram logo SVG (`logo-rizzo-michiels.svg`) replacing the previous calligraphy logo
- Regenerated all favicon assets from the new logo: `favicon.ico` (multi-size ICO, 16/32/48px), `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png` (180px), `android-chrome-192x192.png`, `android-chrome-512x512.png` — generated via sharp/rsvg from the SVG, cropped to the central calligraphic mark (viewBox 530–1120) on beige background (`#faf5f0`)
- Social sharing images (`default-social-image.jpg`, `default-social-image.png`) regenerated with the new "rm." logo at 1200×630px on white background
- E2E test suite for European Institutions feature (`tests/european-institutions.spec.ts`)
- Domain migration verification script (`scripts/run-migration-tests.sh`): automated checks for 301 cross-domain redirects, page availability, canonical tags, sitemap integrity, robots.txt, and DNS resolution
- This CHANGELOG

### Changed
- SEO titles harmonized across all pages to reflect "Rizzo & Michiels" branding (replaced "Christine Rizzo Avocate" references, fixed IT gender "Avvocato" → "Avvocate", unified EN "Lawyer" → "Attorneys")
- Homepage Européennes card: added subtitle "Agences · Fonctionnaires & Agents" (FR/EN/IT) to clarify dual-audience scope
- Homepage expertise layout: 2-column flex (Employeurs / Travailleurs) → 3-column CSS grid (Employeurs / Travailleurs / Européennes)
- Navigation dropdown updated with three service areas and reordered links
- Homepage content schema (`config.ts`) extended to support the new European Institutions block
- `site.webmanifest`: added firm name "Rizzo & Michiels - Avocates", short name, beige theme color (`#faf5f0`), and aligned `background_color` to `#faf5f0` (was `#ffffff`)
- Bouton principal "NOUS CONTACTER" (hero) : le survol passe désormais à la couleur de marque `travailleur` (teal #068D9D) plutôt qu'un gris foncé générique, pour une cohérence chromatique jaune accent → teal
- Bouton secondaire "EN SAVOIR PLUS" (hero) : le survol affiche un fond beige (`#faf5f0`) avec texte sombre, discret et non-concurrent avec le CTA principal
- Boutons des cartes d'expertise (Employeurs / Travailleurs / Européennes) : la couleur du texte au repos passe de la couleur de section à `gray-900` pour une meilleure lisibilité sur fond blanc ; le survol bascule vers un fond transparent (laissant apparaître la couleur de carte) avec texte blanc
- Variante secondaire du composant Button : suppression de `hover:text-gray-900` sur le variant par défaut pour éviter les conflits avec les surcharges de couleur de texte au survol définies à l'usage
- Legal notice publisher updated from individual lawyer (Christine Rizzo) to company entity (Rizzo & MICHIELS SRL) with new company number (1034.645.352), dual phone numbers, and shared contact email across FR/EN/IT
- Legal information page (`legal-info.yml`) updated from individual lawyer to SRL entity: name, company number (0829.577.949 → 1034.645.352) across FR/EN/IT
- Domain migrated from `crizzo-avocate.be` to `rizzo-michiels.be` across 17 files: site config, Astro config, layouts, robots.txt, legal content, navigation, SEO images, email signature, footer, CMS config, and all SEO scripts
- Decap CMS branch config reverted from `feature/european-institutions` to `main` for production

### Removed
- Honoraires intro block from the homepage (the dedicated Honoraires page remains accessible via navigation)
- Dead code across service pages: unused imports, stale translation objects, unreferenced variables, and outdated comments

### Fixed
- Icons on Employeurs service page: `Search` → `CheckSquare` (audit/due diligence) and `UserPlus` → `Users` (individual employment relationship management) — updated in `employeurs.astro` and `employeurs.yml` across all three languages (FR/EN/IT)
- Icons on Européennes service page: `Search` → `CheckSquare` for all audit/analysis services in both the Agences and Fonctionnaires sections — updated in `europeennes.astro` and `europeennes.yml` across all three languages (FR/EN/IT)
- Null guard on `IconComponent` rendering in `employeurs.astro`
- Aligned `employeurs.astro` icon map keys with YAML icon names
- SEO `og:image` URLs: replaced 12 broken `v5--crizzo.netlify.app` references with `/default-social-image.png` in contact, travailleurs, and profile collections
- SEO descriptions in contact collection updated to mention both lawyers (was "Christine Rizzo" only)
- SEO `og:image` and `twitter:image` URLs now point to the production domain instead of GitHub raw URLs
- Configuration CMS (Decap) pour la page Institutions européennes : les champs `services` des sections Agences et Fonctionnaires étaient définis comme listes de chaînes simples alors que le gabarit attend des objets `{icon, text}` — corrigé en liste d'objets avec champs `icon` (sélecteur) et `text` (chaîne), éliminant les erreurs d'édition dans l'interface d'administration
- `og:image` fallback on contact, contact/success, and equipe pages: replaced stale Netlify preview URL (`v5--crizzo.netlify.app`) with local `/default-social-image.jpg`
- Italian localization typo in legal notice: "Responsabilité" → "Responsabilità"
- Trailing newline added to `robots.txt` for POSIX compliance

## [Earlier]

- Updated Honoraires page content and layout
- Refactored `.gitignore` for improved organization and clarity
- Added `.nvmrc` and pinned Node.js version in `package.json`
- Updated professional profile information
