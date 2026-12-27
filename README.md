# georgeqle.github.io

George Le's personal site: a single React page built with webpack and hosted on
GitHub Pages at <https://georgeqle.github.io>.

## Change the content

The page is described by JSON files in `src/configurations/`, which the browser
loads when the page opens. Text, links and cards can be edited there without
rebuilding.

- `app-config.json` lists the sections of the page.
- `content-section-config.json` and `card-config.json` hold the content.

Images are in `assets/`.

## Change the code

```bash
npm ci
npm run build    # writes dist/
```

Commit `dist/` with your change. The root `index.html` redirects visitors to
`dist/`, so a code change only appears on the site once the rebuilt files are
on `master`.

To preview, serve the repository root, because the page loads `src/` and
`assets/` from beside `dist/`:

```bash
npx http-server .
```

Then open <http://localhost:8080/dist/>.

There are no automated tests; CI only checks that the site builds.
