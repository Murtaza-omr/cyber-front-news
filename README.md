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
  the editorial CMS (draft / edit / approve / schedule) live in the browser's
  `localStorage`. The CMS is labeled in-page as a "local newsroom tool —
  browser only, no server database". The newsletter stores the email locally;
  no mail is sent.
- **Sabouna AI assistant:** red-ball assistant whose eyes follow the pointer.
  Page-data questions are answered locally; general questions POST to
  `https://sabouna-ai-production.up.railway.app/api/assistant/chat` with
  `{message, project:"CYBER FRONT", lang, history}`. No API-key field is ever
  shown. If the server is unavailable, the assistant says so honestly.

## Sources

| Desk | Source | Endpoint |
|---|---|---|
| CVE Vulnerabilities | CISA Known Exploited Vulnerabilities (KEV) | `https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json` |
| CVE Vulnerabilities | NVD API 2.0 (NIST), last 7 days, CVSS severity | `https://services.nvd.nist.gov/rest/json/cves/2.0?resultsPerPage=30&pubStartDate=<ISO>&pubEndDate=<ISO>` |
| Other 9 desks | Hacker News via Algolia | `https://hn.algolia.com/api/v1/search?query=<security query>&tags=story&hitsPerPage=30` |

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
… `cert-03.jpg`, each labeled as a submitted document the network has not
independently verified. His other submitted documents appear in the sister
publications covering those fields.

## Features

- Live vulnerability feed (KEV + NVD, newest first), severity/CVSS badges,
  ransomware-use badge, searchable across loaded KEV+NVD, filters by source,
  severity, vendor, and ransomware-linkage.
- Threat dashboard computed from loaded data: KEV total, added last 7/30 days,
  ransomware-linked count, NVD critical/high counts, average CVSS, vendor count.
- Report reader modal with CISA required action / NVD remediation references,
  share buttons (X, Telegram, WhatsApp, copy link).
- Bookmarks + reading history + local newsletter (localStorage, labeled local).
- Local editorial CMS with approve/schedule; published local articles render
  in the newsroom section.
- SEO meta + Open Graph + Article/Person/NewsMediaOrganization JSON-LD.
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
- `sitemap.xml`, `robots.txt` — pointing at the preview URL above
