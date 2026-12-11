# Maxxine — CTF Writeups

A [Hugo](https://gohugo.io/) site using the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, for publishing walkthroughs of vulnerable machines (VulnyX and others).

## Requirements

- Hugo **extended** v0.146.0 or later (tested on v0.154.5)
- Git, to pull the PaperMod theme as a submodule/subtree if you ever update it

## Project structure

```
.
├── hugo.yaml              # Site config: theme, menu, home page, search
├── content/
│   ├── posts/              # One folder per writeup (page bundle)
│   │   ├── vulnyx-network/
│   │   │   ├── index.md
│   │   │   └── image*.png
│   │   └── vulnyx-build/
│   │       ├── index.md
│   │       └── image*.png
│   ├── search.md           # Search page
│   └── archives.md         # Archive page
├── static/
│   └── avatar.png          # Home page profile picture
└── themes/PaperMod/        # Theme files (do not edit directly)
```

## Running locally

From the project root:

```bash
hugo server
```

Then open `http://localhost:1313/`. The server watches `content/` and `hugo.yaml` and rebuilds on save.

## Adding a new writeup

1. Create a new folder under `content/posts/`, e.g. `content/posts/vulnyx-newbox/`.
2. Add an `index.md` with front matter:

   ```yaml
   ---
   title: "VulnyX: NewBox"
   date: 2026-12-12
   draft: false
   summary: "One or two sentences on the vulnerability and the path to root."
   ShowToc: true
   TocOpen: false
   cover:
     image: "image.png"
     alt: "VulnyX NewBox machine"
     relative: true
   ---
   ```

3. Drop any screenshots in the same folder and reference them as `![alt text](image.png)`.
4. Set `date` to today or earlier — Hugo hides posts dated in the future until that date arrives.

## Building for production

```bash
hugo --minify
```

This outputs the static site to `public/`, which is what you deploy (e.g. to GitHub Pages, Netlify, or any static host). Before deploying, set the real `baseURL` in `hugo.yaml`.

## Site configuration

Most site-wide settings live in `hugo.yaml` under `params`:

- `profileMode` — the home page: title, bio text, and the "Blog Posts" / "GitHub" buttons
- `socialIcons` — icons shown under the bio
- `menu.main` — the top navigation (Blog Posts, Search, Archive)

## Updating the theme

PaperMod is vendored under `themes/PaperMod`. To update it, replace that folder with a newer release that's compatible with your installed Hugo version (check `themes/PaperMod/theme.toml` for the `min_version` it requires).
# ctf-writeups
