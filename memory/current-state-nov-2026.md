---
name: current-state-nov-2026
description: Where the Index World site, theme and SEO work stand on 26 Nov 2026 (read at session start; the latest Handoff row in the Autopilot Log is newer)
metadata:
  type: project
---

Snapshot written 26 Nov 2026. For anything after this date, read the latest Handoff row.

## Environment

- Live site: https://indexworld.net/ on the `indexworld-blocks` block theme, Rank Math, LiteSpeed.
- Theme repo: `sajjad-ali-iw/indexworld-blocks` (private), working copy on the owner's PC. Theme code
  changes go only through SHIP (see [[ship-queue-rules]]); a push to `main` auto-deploys.
- Content is edited on the live site through the WordPress connector or the logged-in work Chrome
  ([[live-edit-method]]).
- Site backups: daily full-account backups in the hosting panel (owner restores; nothing in WordPress).
- Redirects live in the theme ([[redirects-in-theme]]); the Redirection plugin is inactive.

## Work since October 2026 (not in this repo before this update)

- Every page has an SEO audit tab in the master sheet (keywords, SERP snapshot, competitor compare, fix
  list). A nightly scheduled run checks one area and writes an approval packet; nothing goes live from
  a scheduled run.
- Owner rules for content and design: [[owner-rules-content-and-design]]. Facts: [[fact-rules]].
- Odoo group (IWWR-209): all 19 page tasks in Func review with Waqas (24 Nov).
- /odoo-partner/ (782) rebuilt and live 19 Nov: hero line, 9 why cards, "What to ask" table, 3 Clutch
  reviews, cost section, 7 FAQs. It is the model for every category parent page
  ([[parent-page-rebuild-recipe]]).
- /hire-odoo-developer/ (728): hero button "Hire an Odoo Developer" opens the contact form with that
  answer chosen ([[contact-form-enquiry-preselect]]). Owner keeps that label.
- /odoo-vs-netsuite/ (1138): FAQ, table note and hero button fixes live 24 Nov.
- Site-wide: closing CTA band is "Book a Free Demo" only (16 Nov); office map links fixed (19 Nov);
  3 redirects for Search Console 404s (19 Nov); contact form "Hire Odoo developers" option (19 Nov).

## In progress (26 Nov)

- ERP group (IWWR-210, overdue): /erp-consultant/ (page 1215) rebuild saved as **draft page 7040**,
  previews sent to the owner, waiting for his yes. Primary keyword is now "erp consulting services"
  (owner, 24 Nov). Going live also needs one SHIP edit adding 1215 to the visible-FAQ list
  ([[visible-faq-schema-filter]]). Then the 8 ERP child pages, then the other category parent pages
  (bookkeeping, data and AI, industries).
- About 30 pages still carry wording older than the 24 Nov fact rules ("experts", "Clutch and
  Google", "Elite", Sage partner). Nightly packets list them; fix after owner approval.

## Open owner questions (26 Nov)

- Lahore address: Google profile says 27-H, site says 54-H. Owner to decide which is right.
- Whether any "certified" wording can be used (question 929; until answered, none).
