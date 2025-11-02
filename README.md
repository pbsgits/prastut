# Greenfield High School - Demo Website

This is a simple static school website (HTML + CSS) created as a demo.

Files included:

- `index.html` — Main page for the school.
- `styles.css` — Styles used by the page.

How to open locally:

1. Open `index.html` in your browser (double-click or right-click → Open with).
2. Or, run a tiny static server from this folder (recommended for consistent behavior):

```powershell
# start a quick static server (requires Python 3)
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Notes:

- The demo uses an embedded Google Maps iframe which requires an internet connection.
- Replace the placeholder `logo.png` with your school's logo in the same folder to show the logo.
- The admissions form in this demo only shows a JavaScript alert — it doesn't submit data to a server.

Customizing ideas:

- Add dedicated pages (staff, academics, calendar) and link them from the top navigation.
- Wire the form to a backend endpoint (PHP/Python/Node) or a form service to collect real submissions.
- Add images for banners, student activities and modify color tokens in `styles.css` to match your school's branding.

If you'd like, I can:

- Convert this to a multi-page site with a navigation template.
- Add a small Node/PHP endpoint to receive real form submissions.
- Provide alternate color palettes or a printable brochure page.

Additional files:

- `form.html` — A standalone Admission/Contact form demo.
- `form.css` — Styles for `form.html`.

Previewing the form:

1. Open `form.html` directly in your browser, or run a local server as described above.
2. The form performs client-side validation and shows a demo confirmation — it does not submit data to a server.
