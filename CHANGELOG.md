# Changelog

## 0.4.0 (2026-12-10)

Official Facebook pages, checked on 2026-12-10.

- Officials: Facebook links for the Mayor and Vice Mayor.
- Offices: links to the official pages of the Sangguniang Bayan, Civil
  Registrar, BPLO, MSWDO, Rural Health Unit and MDRRMO.
- Government: link to the Municipality of Naic page.
- Emergency: "Local advisories on Facebook" with the MDRRMO, PNP Naic and BFP
  Naic pages.
- Councilor Cesar Ryan G. Nazareno's name corrected, per the Sangguniang
  Bayan's own site (sbnaic.com), which is now the officials source.

## 0.3.3 (2026-12-10)

- Emergency: each health and safety facility has a "Get directions" map link.
- Screen readers now hear "opens in a new tab" on links that open one.
- Home: the "About Naic" facts are a valid definition list (label, then value).
- "MIT license" spelled the same way everywhere.

## 0.3.2 (2026-12-10)

- The site now lives at https://betternaic.org (`www` redirects to it). The old
  `workers.dev` address keeps working.

## 0.3.1 (2026-11-27)

- Hosting moved from Vercel to Cloudflare Workers: the site is now at
  https://betternaic.eirmonpaculan11.workers.dev (Vercel's free quota ran out).
  Security headers moved from `vercel.json` to `public/_headers`.

## 0.3.0 (2026-11-03)

Budget pages, adapted from the BetterGov.ph Transparency Portal (MIT).

- `/budget`: every FY 2027 project for Naic and the Cavite 2nd DEO (which
  serves Cavite's 8th District) in the NEP and House Bill 10858, with status,
  search, filters in the URL, a "names Naic" filter and a CSV download.
- `/budget/enacted`: the DEO's whole budget each year since 2020, and every
  program in the 2020–2026 GAAs whose name names Naic.
- `/budget/projects/...`: one project's amount in each version with a link to
  the PDF page, and a link to report what is on the ground.
- `/budget/about`: every query sent to the API, with counts and links to check.
- Transparency page links to it; it is under Government in the menu.

## 0.2.0 (2026-10-17)

Readability and accessibility pass (Laws of UX/UI, WCAG 2.2 AA).

- Large text mode ("AA" button): 21px text and wider line spacing, remembered
  per browser, reflows down to 320px phones.
- Body text 17px; neutral grays retuned so all text meets AA contrast; input
  borders at 3:1; two-tone focus ring visible on white and blue.
- Every control at least 44x44px; language and text size moved to the top bar
  on wide screens; phone search moved into the menu.
- Calmer, plainer design: no gradients, pill chips, uppercase labels, icon
  tiles or hover lifts; plain-language hero with a visible search label;
  services as an underlined link list.
- Requirement checklists in guides are real, tickable checkboxes.
- axe-core audit: 0 violations across 21 routes at desktop and phone widths,
  normal and large text.

## 0.1.0 (2026-10-16)

First release, live at https://betternaic.vercel.app.

- Started from the Local Government Website Starter Kit (CC0) and its setup tool;
  removed the unused Meilisearch search, Kapwa styles, Terraform and Husky setup.
- 35 service guides in 12 categories, checked against national laws and agency
  sites.
- Officials (2025–2028), offices, 30 barangays with census population,
  statistics, history, places to visit, emergency hotlines, transparency links.
- BetterNaic logo: default BetterLGU tile and sun, Naic silhouette, fish, waves
  and rice stalks from the municipal seal.
- Report form and moderator console backed by a Cloudflare Worker, D1,
  Turnstile and Workers rate limiting; announcements on the home page.
- English and Filipino interface, client-side search, sitemap, Open Graph
  image, strict security headers.
