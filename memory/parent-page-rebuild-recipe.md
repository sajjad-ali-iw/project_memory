---
name: parent-page-rebuild-recipe
description: The /odoo-partner/ method for rebuilding a category parent (hub) page, reused for /erp-consultant/ in Nov 2026; every category parent gets this same full treatment
metadata:
  type: project
---

Owner rule (24 Nov 2026): the parent page of every category (Odoo, ERP, bookkeeping, data and AI,
industries) gets the same full treatment as /odoo-partner/, using the page's audit tab (keywords,
SERP snapshot, competitor compare). "We have a very detailed audit sheet, competitor analysis and
keyword research, we are just not utilizing it properly."

## Before building

1. Read the page's audit tab: primary and secondary keywords, People Also Ask, the SERP snapshot,
   the competitor compare and the open fix rows. Refresh the live top 10 and AI answers for the
   primary keyword.
2. Agree the primary keyword with the owner if the tab is unsure (ERP hub: "erp consulting
   services", 24 Nov). The old keyword stays as a section heading or FAQ.
3. Collect the facts from [[fact-rules]] only. Missing fact: ask, or leave the claim out.

## Sections that worked on /odoo-partner/ (live 19 Nov) and the ERP hub draft (Nov)

Keep the page's existing designed components; change what is inside them.
- **Hero:** H1 with the primary keyword; first sentence states the service in plain words.
- **Trust strip:** confirmed numbers only.
- **Definition block** right after the hero: H2 "What is <topic>?", one bold 40 to 60 word answer,
  one H3 follow-up ("What does an ERP consultant do?").
- **Compare table:** us vs the two other kinds of provider buyers consider (ERP: independent advisor,
  software reseller, Index World). Scrolls sideways inside its box on phones.
- **"Questions to ask any <provider>, and our answers"** table (replaces a generic "Why us"): each
  answer links to the section that proves it (anchors such as `#ixe-services`).
- **Reviews:** 3 Clutch quotes, verbatim, role and company type only, link to all reviews.
- **Cost and timeline** cards with the confirmed anchors only, plus one "Book a Free Demo" button.
- **FAQ:** cut questions the page already answers; add the real gaps (for example "ERP consulting
  vs ERP implementation"); named reviewer and date.

## Build and ship

1. Generate the new content from the live content with a script (keep slices of the untouched
   sections byte for byte), run the checker (dashes, banned words, repeated sentences, one H1).
2. Clone the live page as a draft, load the new content with hash checks ([[live-edit-method]]).
3. Preview at 1366 and 390 ([[phone-check-390-iframe]]); compare phone height with the live page.
4. Send desktop and phone screenshots to the owner. Wait for his yes.
5. Go live: copy draft content into the live page, set the Rank Math title and description, queue the
   visible-FAQ SHIP edit if needed ([[visible-faq-schema-filter]]), purge, signed-out check, five
   records, a short note to Waqas on the portal task, move it to Func review, trash the draft (owner
   OK).

## Lessons

- The 11 Nov "very flat" rebuild: never swap designed sections for plain cards.
- Repetition crept in across hero, intro, cards and FAQ: list each fact and where it appears before
  showing a draft.
- The /odoo-partner/ phone "why" redesigns (A to F) were all rejected; the original stacked cards
  stayed. Do not redesign phone layouts unasked.
