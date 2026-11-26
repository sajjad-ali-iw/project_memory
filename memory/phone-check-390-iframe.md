---
name: phone-check-390-iframe
description: How to check a page at a true 390 px width from the desktop work Chrome (a same-origin iframe), and what to measure
metadata:
  type: project
---

`resize_window` on the desktop Chrome does not give a true 390 px viewport (the window has a minimum
width, and `innerWidth` stays wide). Method used in Nov 2026:

1. On any indexworld.net page in the logged-in work Chrome, inject a fixed iframe 390 x 844 px with
   the page or preview URL (same origin, so the script can read its document).
2. After load, measure inside it: `contentWindow.innerWidth` is 390; `documentElement.scrollWidth`
   is at most 390; one `h1`; no broken images (`complete && naturalWidth === 0`); list elements
   whose right edge is past 392 px (off-canvas menu and admin bar items are expected).
3. Scroll the iframe to each changed section and take zoomed screenshots of the 390 px region.
4. Remove the iframe when done.

Notes: wide tables sit in an `overflow-x: auto` wrapper and scroll sideways inside their box on
phones (same on the live /odoo-partner/ table); that is not page overflow. Compare total phone height
with the live page so "shorter, never heavier" can be judged.
