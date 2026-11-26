---
name: live-edit-method
description: How to change content on the live indexworld.net safely (connector dry run, browser REST save with hash checks, purge, signed-out check at 390 and 1366) plus the traps that broke things in Oct and Nov 2026
metadata:
  type: project
---

## Gate before any live edit

The owner's yes for this exact change; not a design change (or a preview was approved); every fact is
in [[fact-rules]]; the text passed the writing rules in [[owner-rules-content-and-design]].

## Route A: WordPress connector (small text changes)

1. Read the stored content live. Copy the exact "before" string from it, never from memory or the
   rendered page.
2. The before must occur exactly once; widen it until it does (watch table cells and attributes).
3. Dry run with expected count 1. Then apply once. Keep the undo token (it expires after 72 hours) in
   the Change log row.

## Route B: logged-in work Chrome via the REST API (big edits, many hunks)

Used for the /erp-consultant/ draft (Nov 2026) when the change was too large for single replaces.
1. Build the new content offline from the live content; run the checker; make a list of hunks, each
   with unique start and end markers.
2. In the logged-in browser get a REST nonce from `/wp-admin/admin-ajax.php?action=rest-nonce`, read
   `/wp-json/wp/v2/pages/<id>?context=edit`, and compare the SHA-256 of the raw content with the hash
   of the file you built from (H0). Stop if it differs.
3. Apply the hunks **in reverse order** (last first), so text inserted by one hunk cannot collide with a
   later hunk's marker. Compare the result hash with the expected H1. Only then POST `{content}`.
4. Re-read and confirm H1. For a rebuild, save to a **draft clone** first (`wp_clone_post_as_draft`),
   preview, and copy into the live page only after the owner's yes.
5. In the browser tool, an async IIFE returns `{}`; use top-level `await` instead.

## After every live change

1. Purge that URL (LiteSpeed). Prefer single URLs over Purge All.
2. Signed-out check at **390 px and 1366 px** (screenshot or measured): new text present, old gone,
   one H1, no sideways scroll, no broken images, no PHP notices, links go to the right place (map
   links too), schema matches the visible page, changed scripts run in a real browser. Phone method:
   [[phone-check-390-iframe]].
3. Write the five records ([[records-five-per-change]]). Then tell the owner "live and checked".
4. If the check fails: undo at once, check the undo, record it, tell the owner.

## Traps

- **Cache busting:** never use a WordPress query var as the buster (`w`, `p`, `m`, `s`, `cat`,
  `page`, `year`, `monthnum`, `day`, `author`, `tag`). `?w=` returned "Page not found" (30 Oct). Use a
  made-up name such as `?ivx=<time>`.
- **Load:** max 5 uncached page reads at once. 20 at once gave "Error establishing a database
  connection" for two minutes (9 Nov). On the first 500 or 502, stop, wait a minute, read one page.
- **Inline JSON-LD** in page content is stripped on render. Schema comes from Rank Math and theme
  filters ([[visible-faq-schema-filter]]).
- **Stored vs output:** check what the page outputs signed out before "fixing" stored data.
- **Main stylesheet** must stay render-blocking ([[main-stylesheet-never-async]]).
