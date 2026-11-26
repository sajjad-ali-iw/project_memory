---
name: inline-script-no-lt-gotcha
description: A "<" inside an inline script in a theme pattern makes WordPress encode every later "&&" as "&#038;&#038;" and the script stops parsing (contact form, 19 Nov 2026)
metadata:
  type: project
---

**What happened:** commit ef202a1 added `for (i = 0; i < sel.options.length; i++)` to the contact
form's inline script. WordPress then encoded every later `&&` as `&#038;&#038;`. The browser could not
parse the script: help prompts, preselect, draft restore, nonce refresh and the Turnstile loader all
stopped, while the form still posted. Fixed in 6d545ec.

**Rule:** no `<` (and no `&` tricks) in inline scripts inside patterns or page content. Write loops as
`for (i = 0; list[i]; i++)`, or move the code to an enqueued `assets/js/*.js` file. After deploy, test
the script in a real browser (the parsed script), not only the source.
