---
name: records-five-per-change
description: The five records every live change gets, where they live (Google Sheets, named not linked because this repo is public), and the record-keeping traps
metadata:
  type: project
---

Since October 2026 the SEO and content work is recorded in Google Sheets, not in this repo. Ask the
owner for access if you do not have the links. Five records per live change, the same session:

1. **Change log** (master SEO sheet): one row per change: date, page, before, after, status, who
   approved, check result, undo token.
2. **Live changes** (master sheet and the reviewer sheet): one plain-words row per live change.
3. **Page tab fix row** (the page's audit tab in the master sheet): Done "Yes" with the date in its
   date column, and the "Fixes done" count updated.
4. **Handoff** (Autopilot Log): one row per finished step, not only at the end of a session. The
   latest Handoff row is the start point for the next session.
5. **Runs** (Autopilot Log) for scheduled runs; owner corrections go to the **Corrections** tab as
   rules.

## Traps

- Never write a row by a computed row number: read the last filled row right before writing, or
  append (two writers overwrote each other on 9 Nov).
- After inserting a row inside a table, re-read the table and fix any cell that moved.
- A "No" fix row never carries a date; "Done?" cells hold only Yes or No.
- Sheet-only changes are status "setup", never "live".
- Read back every write.
- The checker `iw_check.py` (modes: text, tab, changelog) must pass on the tab and the Change log.
