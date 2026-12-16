---
name: add-site-talk
description: Add or update a talk on this Astro site, including its event, date, summary, and public materials. Use for requests to add a talk, slides, or a recording to the Talks page.
---

# Add or update a site talk

Edit `src/data/talks.json`. The Talks page displays entries in file order. Place new talks in reverse chronological order and update an existing entry when it refers to the same session.

- Fill in `title`, `event`, `date` (`YYYY-MM-DD`), `summary`, and `links`. Use the user's material or the organizer's agenda to confirm the title and date.
- Write a short English summary of the session's overall scope. When a full deck is available, use it to identify the main themes. Describe the speaker's role according to what the user confirms.
- Each link has `href` and `label`. Use `Slides (PDF)` for the complete public deck and `Recording` for video, with the language when useful. Use `[]` when there are no public materials to link. Use public sources for details tied to work under review.

Run `npm run build` and check that the entry and its links render in `dist/talks/index.html`.
