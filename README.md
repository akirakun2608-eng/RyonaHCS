# RyonaHCS

Personal creative portfolio for AI content, indie games, visual storytelling, and development updates. Built with HTML, CSS, and vanilla JavaScript for GitHub Pages.

## Preview locally

Run `py -m http.server 8000` from this folder, then open http://localhost:8000/RyonaHCS/ if served from the parent folder, or http://localhost:8000/ when serving this folder directly. Static pages should be served over HTTP so the browser can load `data/content.json`.

## Edit content

- Profile, intro, social URLs, email, projects, characters, devlog, gallery, and download URLs: edit `data/content.json`.
- Social links and email are blank by default; add real URLs. Blank values render as placeholders.
- Replace avatar and cover placeholders by adding your own images under `assets/images/` and updating the relevant paths in the content data and page markup.
- Add projects to the `projects` array, then create a project page under `projects/` if it needs a dedicated page.
- Add devlog entries to `devlog`; the empty state is shown until content is authored.
- Add gallery items to `gallery`; use official assets and provide descriptive alt text.
- Enable game downloads by setting `downloads.phoenixEye.url` to a real GitHub Releases or itch.io URL and updating the download page when you publish.

## GitHub Pages

In the repository settings, enable GitHub Pages from the `main` branch and `/ (root)`. Relative links and asset paths support the `/RyonaHCS/` repository path. The `.nojekyll` file disables Jekyll processing.

## Content notes

No personal identity details, social accounts, release dates, game artwork, or development announcements are fabricated. Placeholders remain until official details are provided.

## Publishing a devlog entry

Add an object to the devlog array in data/content.json with 	itle, date (YYYY-MM-DD), project (Phoenix Eye or Anime Fantasy-Tech War Film), summary, and optional image, imageAlt, and content fields. Use only existing project assets for images. Entries are sorted newest-first; the empty-state message appears while the array is empty.
