---
name: add-site-resume-entry
description: Add or update an experience, education, or award entry in the résumé summary on this Astro site's homepage.
---

# Add or update a résumé entry

Edit `src/data/profile.json`. Insert an entry at its intended display position. The homepage follows the order in each array.

- An `experience` or `education` entry has `name`, `description`, and `start` in `YYYY-MM` format. Add `role` and `end` when known. Omit `end` when only the start month is confirmed. `startLabel` can customize the wording for an open-ended entry.
- An `honors` entry has `name` and a numeric `year`. Preserve the official distinction between an individual award and a team award. Place a degree-specific distinction in the education description when the user asks to combine them.
- Use concise English, confirmed dates and roles, and the institution's or award's published English name when available. Summarize the scope of the work and use the Projects page for technical detail.

Run `npm run build` and check that the entry renders in the intended section of `dist/index.html`.
