---
name: redirects-in-theme
description: Site redirects live in the theme (functions.php $ix_canon map plus a 302 fallback), not in a plugin; the Redirection plugin is installed but inactive
metadata:
  type: project
---

- `functions.php` has a `template_redirect` action with the `$ix_canon` array (old path => new slug,
  `''` means the home page) that sends a 301. It also holds the 302 fallback for unbuilt industry
  pages.
- The Redirection plugin is installed but **inactive** (found 19 Nov 2026). Any check that expects it
  active will flag it; that is expected.
- 19 Nov 2026 (commit 192c71f, owner yes, from Search Console 404s): `/home/` -> `/`; the old Duoplane
  post -> the wholesaler case study; any `/contact-us/http...` -> `/book-a-free-appointment/`.

**How to apply:** URLs and redirects need the owner's yes per URL. Confirm the target returns 200
signed out and matches the intent; queue the map entry through SHIP; after deploy, check the old URL
gives one 301 hop. A published post that is also redirected stays in the sitemap; set it to draft
(owner yes) so the sitemap stops listing it.
