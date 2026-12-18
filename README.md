# QOOOOO

A book-cover entrance to a personal archive of games and other projects. The site is static: no framework, build step, backend, or external services are required.

## Website structure

```text
Cover — a leather journal
  ├── About — opens the book to the archive's About section
  ├── Game gallery inside the cover — horizontally scrolling artwork and a wandering visitor
  └── Open the collection
      └── Archive
          ├── Other projects
          ├── About
          └── Contact
```

The games, projects, biography, contact information, and game images are placeholders. Placeholder games are not links.

## Files

```text
index.html          Book-cover entrance and game gallery
archive.html        Projects, about, and contact
style.css           Layout, artwork frames, and motion
site.js             Translations, language choice, and interactions
assets/             Local placeholder game preview illustrations
tests/site.html     Browser-based checks
```

## Run locally

From the repository directory:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/). Stop the server with Ctrl+C. Game repositories are deployed separately, so their paths will not exist on this local server unless you serve them separately.

To run the dependency-free browser checks, open [http://localhost:8000/tests/site.html](http://localhost:8000/tests/site.html) while the server is running. The page reports PASS or FAIL.

## Edit the collection

- Replace the placeholder artwork in `assets/` with your own images, and update the corresponding image `src` and descriptive alt text in `index.html` and `site.js`. Keep image files small enough for the web.
- Edit the game titles, descriptions, project, biography, and contact copy in `site.js` for all three languages. The English text in `archive.html` and `index.html` is the fallback before JavaScript runs.
- To make a game playable, replace that game's `<div class="artwork">` and its closing `</div>` in `index.html` with an `<a class="artwork" href="/game-repository/" aria-label="Play game title">` and closing `</a>`, substituting the actual repository path and title. Update or remove its “coming soon” text. The linked game must already be deployed at that path.
- Paths such as `/game-repository/` are relative to the **domain root**, not the hub's `/qooooo/` project path. For example, the default GitHub Pages URL would be `https://QooX129.github.io/game-repository/`. Give each game repository its own GitHub Pages deployment; do not put its files inside this repository.

## Languages and accessibility

The browser language determines the initial language: Japanese selects Japanese; Traditional Chinese (`zh-Hant`, `zh-TW`, `zh-HK`, or `zh-MO`) selects Traditional Chinese; other locales select English. A user can choose another language using the selector on either page. The choice is saved locally in the browser when storage is available and carries between the cover and archive. No IP lookup is used.

The initial page shows the whole book cover fitted to the window. Scroll or focus a cover control to enlarge it. The gallery expands to fill the window as you scroll into it. A fast wheel or touch gesture pauses at the gallery; scroll again to continue. Scrollbars are hidden throughout the site, but scrolling remains available. The gallery supports horizontal touch/trackpad scrolling, a keyboard-focusable scrolling region, and previous/next buttons. On touch devices, the full-screen gallery extends its background beyond the viewport, and long-press selection and callouts are disabled. On short screens, scroll within the enlarged gallery to see its lower content. The decorative visitor wanders through the gallery and walks from its current position toward the visible area when it scrolls. Cover and About links open the archive at the top; returning closes the book and reveals the full cover. The archive's Games link closes the book and opens the full-screen gallery directly. Reduced-motion preferences disable the wandering, animated zooms, and scroll pause; navigation remains available as normal links.

## GitHub Pages

1. Push this repository to GitHub. Under **Settings → Pages**, choose **Deploy from a branch**, select the branch containing the site and `/ (root)`, and save.
2. Once published, the current project site is expected at `https://QooX129.github.io/qooooo/`. The site's own assets and archive page use relative paths so they also work under that prefix.
3. Publish each game separately from a repository owned by the same account. Its default project URL is `https://QooX129.github.io/<repository-name>/`. Link to its root path from the gallery as described above.

Publishing requires enabling GitHub Pages in the repository settings; it is not enabled by these files. See [GitHub's Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

## Future domain and hosting

`qooooo.io` is a placeholder: it is not registered or configured by this project. After registering it, verify the domain and configure DNS and HTTPS according to [GitHub's custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages).

GitHub automatically shares a user or organization site's custom domain with that account's project sites. A user-site source repository must be named `<owner>.github.io`; the current `qooooo` repository is a project site, so keeping its name does not provide that automatic arrangement. Renaming it or choosing another routing approach is a future decision. Keep game paths distinct from the hub's pages and asset paths.

Cloudflare is a possible later move, not a current deployment. Separately deployed projects are not automatically joined under paths on one domain: plan explicit same-domain path routing, such as a Worker or other supported routing setup, before migrating.
