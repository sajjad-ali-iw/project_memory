---
name: visible-faq-schema-filter
description: FAQPage schema on key pages is built from the FAQ visible on the page by a filter in inc/rank-math-schema.php; a page must be on its list or Google keeps the old Rank Math FAQ
metadata:
  type: project
---

`inc/rank-math-schema.php` has `ix_visible_faq_entities( $post_id )`, which reads the question and
answer pairs from the page's visible FAQ, and a `rank_math/json_ld` filter (priority 101) that:
- runs only for the pages in `$pages` (26 Nov 2026: 728, 362, 782, 645, 678, 912, 925, 1138, 1166,
  646) and single post 13;
- replaces the `mainEntity` of Rank Math's FAQPage with the visible questions, or adds a FAQPage
  (`ixVisibleFaq`) when Rank Math has none.

**Why it matters:** Rank Math FAQ data is stored in post meta and goes stale when the visible FAQ
changes (and the connector cannot edit it). Pages not on the list keep printing the old questions.
On 11 to 16 Nov this filter removed old "HERO support plans" wording from Google's FAQ data.

**How to apply:**
- When a page's FAQ is rewritten, check its FAQPage output signed out. If it does not match, queue a
  SHIP edit adding the page ID to `$pages` (one unique find on the array line).
- /erp-consultant/ (1215) must be added when its rebuild goes live (11 old questions in Rank Math,
  6 visible after the rebuild).
- Inline `<script type="application/ld+json">` in page content is stripped; do not rely on it.
