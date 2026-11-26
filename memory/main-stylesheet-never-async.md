---
name: main-stylesheet-never-async
description: Never load components.css asynchronously; a customer saw the home page unstyled on slow loads (30 Oct 2026, fixed in b535b70)
metadata:
  type: project
---

From 15 Sep the theme loaded `components.css` asynchronously (`media=print` plus `onload`) for a
faster first paint. On slow connections or after a purge-all, everything below the first screen
showed unstyled and partner logos at full image size for seconds. A customer reported it (30 Oct).

**Rule:** the main stylesheet stays in the head and render-blocking (`style_loader_tag` filter in
`functions.php`). No `media=print` trick and no LiteSpeed "Load CSS Asynchronously" for it. A correct
page beats a faster first paint.

**Check after every SHIP and every purge:** signed-out cold load of the home page and each changed page
at 390 and 1366 px: stylesheet blocking in the head, no image wider than the screen, no sideways
scroll, logos and cards at their designed size.
