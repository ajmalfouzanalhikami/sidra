# Sidra (സിദ്റ)

Premium website for women.
Built from the Manara women section content (129 articles). Manara itself is unchanged.

## Structure
- `index.html` home: Sidra Circle, daily dua, 4 courses, categories, search, tracker note, founder
- `articles/index.html` all articles with client side search, grouped by category
- `articles/<slug>/index.html` one page per article
- `courses/index.html` 4 women courses with lesson links, exam and 90 percent certificate note
- `assets/style.css` rose, blush and gold theme, mobile responsive

## Deploy
Static site, no build step. Upload the folder as is to Cloudflare Pages, GitHub Pages or any static host.
Live at https://sidra-women.pages.dev/.
Regenerate with `~/workspace/sites/sidra-build.py` after Manara women content changes.

## Notes
- Fatwa scholar attribution links kept exactly as in source.
- Verse and hadith markers render as styled reference placeholders, no invented text.
- Exam and certificate currently run on Manara women courses page, linked from courses page.
- Tracker links to the private Manara tracker, data stays on the user device.
