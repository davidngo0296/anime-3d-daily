# Anime Image-to-3D: Daily Top 10 X Posts

Static archive of the daily top 10 posts on X about turning one anime image into a posable, cloth-layered, 3D-printable 3D model.

The site is plain HTML, Markdown, and JSON. A browser can use the calendar. A script or other reader can fetch the files below, or read `index.html`, and get every post without running JavaScript or signing in.

## Live URLs

GitHub Pages serves this repository from the `main` branch at the root (`/`).

- Site: https://davidngo0296.github.io/anime-3d-daily/
- JSON: https://davidngo0296.github.io/anime-3d-daily/data.json
- Markdown feed: https://davidngo0296.github.io/anime-3d-daily/feed.md
- One day: https://davidngo0296.github.io/anime-3d-daily/days/2026-12-17.html and https://davidngo0296.github.io/anime-3d-daily/days/2026-12-17.md

`data.json` is the source of truth. `feed.md` and `days/` are generated. Every day’s full posts are also written into `index.html`, so a non-JavaScript fetch of the page still contains the text, links, dates, and counts.

## Add a new day

1. Edit `data.json`. Insert the new day at the start of the `days` array (newest first):

```json
{
  "date": "YYYY-MM-DD",
  "posts": []
}
```

2. Each post object uses the original wording and numbers:

- `rank` (integer)
- `author` (string, including `@`)
- `url` (string, the X post URL)
- `date` (string, the post time in ICT, for example `2026-12-04 13:00 ICT`)
- `likes`, `reposts`, `bookmarks` (integers)
- `stages` (array of strings)
- `text` (string, the full post, with its original line breaks)

3. Rebuild, then commit `data.json` and the generated files:

```bash
python3 scripts/build.py
```

`scripts/build.py` only uses the Python 3 standard library. It reads `data.json` and rewrites `index.html`, `feed.md`, `days/`, and `.nojekyll`. It does not edit `data.json`. Do not hand-edit the generated HTML or Markdown.
