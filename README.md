# CYBER FRONT — سايبر فرونت

Cybersecurity news & intelligence, part of **MURTAZA MEDIA NETWORK**.
Defensive and analytical coverage only.

- **Preview:** https://murtaza-omr.github.io/cyber-front-news/
- **Repository:** https://github.com/Murtaza-omr/cyber-front-news
- **Credit:** المبرمج مرتضى / Programmer Mortada
- **Contact:** Instagram [@hd34](https://www.instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## What it is

A single-file static news platform (`index.html`, all CSS/JS inline) with an
Arabic RTL / English LTR toggle (Arabic default), black/graphite editorial
design with plasma-red accents, and ten desks: CVE Vulnerabilities, Zero-Day
Research, Ethical Hacking, Penetration Testing, Network Security, Malware
Analysis, Digital Forensics, Cloud Security, Threat Intelligence, and
Security Research.

## Honest architecture

- **Static GitHub Pages site.** No server, no server database, no accounts/auth.
- **Real data, client-side:** the browser fetches public APIs directly and
  computes the threat dashboard from what actually loaded. Every item shows
  its source, date, and original link. If a source fails, the page shows an
  honest "unavailable" state with a retry button — it never invents incidents
  or substitute items.
- **Local-only features:** bookmarks, reading history, newsletter signup, and
  the editorial CMS / newsroom (see below) live in the browser's
  `localStorage`. The CMS is labeled in-page as a "local newsroom tool —
  browser only, no server database", and every media-relations form is
  labeled browser-only. The newsletter stores the email locally; no mail is
  sent and no form submission reaches a server.
- **Sabouna AI assistant:** red-ball assistant whose eyes follow the pointer.
  Page-data questions are answered locally; general questions POST to
  `https://sabouna-ai-production.up.railway.app/api/assistant/chat` with
  `{message, project:"CYBER FRONT", lang, history}`. No API-key field is ever
  shown. If the server is unavailable, the assistant says so honestly.

## Sources

| Desk | Source | Endpoint |
|---|---|---|
| CVE Vulnerabilities | CISA KEV via official cisagov GitHub mirror | `https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json` |
| CVE Vulnerabilities | NVD API 2.0 (NIST), last 7 days, CVSS severity | `https://services.nvd.nist.gov/rest/json/cves/2.0?resultsPerPage=30&pubStartDate=<ISO>&pubEndDate=<ISO>` |
| Other 9 desks | Hacker News via Algolia | `https://hn.algolia.com/api/v1/search?query=<security query>&tags=story&hitsPerPage=30` |

**KEV source note (fixed 2026-12-19):** the `cisa.gov` JSON feed sends no
CORS header, so browsers cannot read it directly. The page now fetches the
official cisagov GitHub mirror above (verified 2026-12-19: HTTP 200,
`Access-Control-Allow-Origin: *`, catalogVersion 2026.12.18, count 1861,
same `vulnerabilities[]` schema), labels the source "CISA KEV via official
cisagov GitHub mirror", shows the loaded catalog version/count, and links
the official catalog at
https://www.cisa.gov/known-exploited-vulnerabilities-catalog. On failure it
shows an honest unavailable state with the error and a retry button — no
substitute items are invented. The NVD fetch validates the response shape
and uses the same unavailable + retry handling.

The "Security Researchers & Specialists Worldwide" section is computed from
the same live data: vendor/research organizations ranked by their presence in
the KEV catalog, plus security authors currently surfacing on Hacker News.
Mortada's profile is one profile among many, with an explicit owner-coverage
disclosure: CYBER FRONT is part of Murtaza Media Network, owned by Mortada;
the profile is owner coverage published by his own network, not independent
third-party press.

Certificates shown on the profile are the three cybersecurity-relevant
documents submitted by Mortada himself (Google Cybersecurity via Coursera,
OffSec OSWE, Zero-Point Security Red Team Operator), in `assets/cert-01.jpg`
… `cert-03.jpg`, each labeled "شهادات مقدمة من مرتضى / Certificates as
submitted by Mortada" — a submitted document the network has not
independently verified. Across the network, 10 documents are presented as
submitted by Mortada; verification is pending for all of them and none is
claimed as verified. His other submitted documents appear in the sister
publications covering those fields.

## Profile, press kit, newsroom, evidence

- **`#profile` — MURTAZA professional profile:** MURTAZA, Iraqi, Software
  Developer, Cybersecurity Technologies Student, Python & C++, interests in
  cybersecurity / AI / web / mobile / software engineering, "Iraqi
  Technology Developer". Author card uses the red Sabouna ball / "M"
  monogram (no photo). Project links (Mortada Platform, GitHub, Sabouna,
  Camera Radar), verified achievements only (Sabouna live, platform 48+
  projects, 10 projects/day since 2026-12-15, YouTube
  @MortadaDailyProjects, Telegram @SabounaAI_bot / @mr_8200), socials
  (platform, GitHub, X @Mutraza_ai, Instagram @hd34, YouTube, Telegram
  https://t.me/mr_8200) and contact +17633422732 / +447576061496. The
  feature article keeps its owner-coverage disclosure (not independent
  press), date, byline, and references, followed by the submitted
  certificates gallery with its not-verified note.
- **`#press-kit` — MURTAZA MEDIA & PRESS KIT:** bio, projects, submitted
  certificates, network articles, socials, contact, an explicit
  network-vs-external distinction (external coverage is honestly empty),
  and a download link to `assets/murtaza-press-kit.pdf` (the PDF file is
  added by the coordinator; the page links it).
- **`#newsroom` — local CMS, extended:** article and author management,
  approval states (draft / in review / approved / scheduled / published /
  archived), editorial calendar view, monthly archives, a references field
  (one URL per line), Arabic/English article templates, article and
  press-release types, permanent `#article/<slug>` hash URLs with
  created/updated timestamps, a media contact form (localStorage, labeled
  browser-only), and a unified dashboard linking all five sister
  `#newsroom` URLs (DEV PULSE, CYBER FRONT, AI INSIDER, DEV INDUSTRY,
  TECH RADAR). Permanent article URLs resolve for articles stored in the
  same browser; an unknown slug says so honestly.
- **Media relations (inside `#newsroom`):** media inquiry form, interview
  request workflow with local status tracking (requested / in review /
  confirmed / completed / declined), press releases as a CMS type, external
  coverage tracking (starts empty; only real linked coverage is added),
  and a journalist directory (starts empty, add form only — no journalist
  is ever invented). All browser-only.
- **`#evidence` — evidence dashboard:** Instagram
  https://instagram.com/hd34, TikTok @useryejchx4fhr (his, confirmed),
  Facebook blank and editable locally, X @Mutraza_ai, network coverage
  links, external coverage empty, document links, a local submission
  archive (from the media forms above), and the honest note that websites
  do not guarantee platform verification.
- **SEO:** canonical https://murtaza-omr.github.io/cyber-front-news/,
  Open Graph / Twitter cards, JSON-LD `Article` + `Person` + `Organization`
  (+ `NewsMediaOrganization`) + `WebSite`, hreflang ar/en via `?lang=ar` /
  `?lang=en` (the language toggle updates the URL), and sitemap anchors
  `#profile`, `#press-kit`, `#newsroom`, `#evidence`.
  **Search Console:** a placeholder comment in `<head>` marks where the
  `google-site-verification` meta tag goes once the property is verified;
  no token is present yet.

## Features

- Live vulnerability feed (KEV + NVD, newest first), severity/CVSS badges,
  ransomware-use badge, searchable across loaded KEV+NVD, filters by source,
  severity, vendor, and ransomware-linkage.
- Threat dashboard computed from loaded data: KEV total, added last 7/30 days,
  ransomware-linked count, NVD critical/high counts, average CVSS, vendor count.
- Report reader modal with CISA required action / NVD remediation references,
  share buttons (X, Telegram, WhatsApp, copy link).
- Bookmarks + reading history + local newsletter (localStorage, labeled local).
- Local editorial CMS / newsroom (above); published local articles render
  in the newsroom section and open at permanent `#article/<slug>` URLs.
- SEO meta + Open Graph/Twitter cards + Article/Person/Organization/WebSite JSON-LD + hreflang ar/en.
- Sister publications: DEV PULSE, AI INSIDER, DEV INDUSTRY, TECH RADAR, and
  the Mortada Platform (https://murtaza-omr.github.io/).

## Usage

Open `index.html` in any modern browser, or serve the folder statically.
An internet connection is required for the live CISA/NVD/Hacker News feeds and
the Sabouna assistant; without it, each source shows its honest unavailable
state with retry.

## Files

- `index.html` — the whole site (inline CSS/JS)
- `assets/cert-01.jpg` … `cert-03.jpg` — submitted certificate images
- `assets/murtaza-press-kit.pdf` — press-kit PDF (linked from `#press-kit`; file added by the coordinator)
- `sitemap.xml`, `robots.txt` — pointing at the preview URL above
