# Siddhant Nanda — Portfolio

Personal site: https://siddhant-nanda.github.io/portfolio/

A single static page with no build step and no dependencies: `index.html`, `styles.css`, `script.js` and `assets/`.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Update the CV

Put the latest PDF at `assets/Siddhant_Nanda_CV.pdf`. The "Download CV" button links to it.

## Deploy (GitHub Pages)

1. Copy these files to the root of the `siddhant-nanda.github.io` repository, or enable Pages for this repo.
2. In GitHub, open **Settings → Pages**, set the source to **Deploy from a branch**, then choose `main` and `/ (root)`.
3. Delete the old `gh-pages` branch and the `gh-pages` package; they aren't needed any more.
