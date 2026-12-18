# Mrs. Mackey’s English: Class Hub

A single-page class website for high school English (grades 9–12): agenda, current unit and reading list, study guides, grammar tutorials, a writing studio, skill-building games, resources, rubrics, and contact info.

Everything is in **`index.html`**, one file with no build step.

## Editing content
Open `index.html` and find the `SITE` object near the top of the `<script>` (marked **✏️ EDIT ME**). Update teacher info and the week (`weekOf`, `upcoming`). Each grade (9, 10, 11, 12) lives under `grades` with its own course, agenda, unit, reading list and study guides. The Lit Feed (`feed`) rotates 6 picks automatically every Monday; add new items any time, and paste an image URL into `img` to use a photo.

## Hosting on GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.

## Embedding in Google Sites
Insert → Embed → **By URL** → paste your GitHub Pages URL, then resize the embed box to be tall.
