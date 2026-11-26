---
name: contact-form-enquiry-preselect
description: Any page can link to the contact form with an answer already chosen via /contact-us/?enquiry=<slug>#contact-form (added 19 Nov 2026)
metadata:
  type: project
---

- The contact form lives in the theme (`patterns/contact.php` plus `ix_contact_services()` in
  `functions.php`). Each "What can we help with?" answer has its own help prompts and
  confirmation-email copy.
- `?enquiry=<answer as lowercase words joined by hyphens>` preselects that answer, for example
  `/contact-us/?enquiry=hire-odoo-developers#contact-form` (used by the /hire-odoo-developer/ hero
  button "Hire an Odoo Developer", commit ef202a1, fixed in 6d545ec).
- Adding a new answer is a theme change (SHIP). Forms and their logic are protected: owner yes first.
- The form's inline script must not contain `<` ([[inline-script-no-lt-gotcha]]).
