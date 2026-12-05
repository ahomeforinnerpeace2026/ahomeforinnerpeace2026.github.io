# A Home for Inner Peace

A free, hand-coded static website for a warm online community of care. There is no build step, no framework, and no JavaScript required.

The site includes a welcome page, a resource hub of national organizations, a page of anonymous community notes, an about page, and a get-involved page.

## Preview the site on your computer

Open `index.html` in a browser, or serve the folder with any static file server. For example:

```bash
cd a-home-for-inner-peace
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Publish to GitHub Pages

This project is ready to upload as-is. These steps do not require a paid plan.

1. Create a free [GitHub](https://github.com/signup) account if you do not already have one.
2. Create a new public repository (for example, `a-home-for-inner-peace`).
3. Upload every file and folder in this directory to the **root** of that repository, so `index.html` is not nested inside an extra folder. You can use GitHub’s “uploading an existing file” page, or Git:
   ```bash
   git init
   git add .
   git commit -m "Add A Home for Inner Peace site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```
4. In the repository, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to “Deploy from a branch.”
6. Choose the `main` branch and the `/ (root)` folder, then save.
7. After a minute or two, the site will be available at:

   `https://YOUR-USERNAME.github.io/YOUR-REPO/`

If you name the repository `YOUR-USERNAME.github.io`, GitHub will instead publish it at `https://YOUR-USERNAME.github.io/`. You can add a custom domain later in the same Pages settings.

## Before you go live

- Skim the resource list on `resources.html` and remove or update any link that no longer feels right.
- This site shares public information and community plans only. It is not a substitute for professional or emergency care.

## What’s in this folder

- `index.html` — home and welcome
- `resources.html` — resource hub, including a “Start here” guide
- `community.html` — anonymous community notes (reviewed before they are shared)
- `thank-you.html` — confirmation after leaving a note
- `about.html` — the project’s story
- `get-involved.html` — volunteer and support
- `privacy.html` — plain-language privacy page
- `styles.css` — shared styles
- `sitemap.xml` and `robots.txt` — search engine files
- `assets/logo.svg` and `assets/favicon.svg` — simple house mark
- `assets/og-image.png` — preview image used when the site is shared
- `es/` — Spanish copies of every page (`es/index.html`, `es/resources.html`, `es/community.html`, `es/about.html`, `es/get-involved.html`, `es/privacy.html`, `es/thank-you.html`)
- `assets/intro.es.vtt` — Spanish subtitles for the intro video
