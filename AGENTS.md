## Cursor Cloud specific instructions

This is a static HTML site with no build system, no package manager, and no dependencies.

### Running the dev server

```
python3 -m http.server 8080
```

Serves the site at `http://localhost:8080/`. Any static HTTP server works.

### Linting

HTML can be validated with `tidy -q -e index.html`. Note that `tidy` reports false-positive warnings for URL query-string ampersands and modern HTML attributes (`loading`, `decoding`); these are safe to ignore.

### Deployment

Production deployment is handled by GitHub Actions (`.github/workflows/pages.yml`) to GitHub Pages on push to `main`. No manual deploy steps are needed.
