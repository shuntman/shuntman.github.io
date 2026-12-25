# shuntman.github.io

The page at https://shuntman.github.io/, about [shuntman](https://github.com/shuntman/shuntman).

Plain static files, no build and no scripts. To look at it locally:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

- `index.html` names no version, so a release needs no change here. The set-up steps and the limits repeat the README of shuntman in short: change them when those change.
- `fallback-to-github-hosted-runners/` and `one-runner-for-several-repositories/` answer one question each. The files of the same names in shuntman's `docs/` only point here.
- After a change of the text, set the page's `lastmod` in `sitemap.xml`, and on a question page also the visible date and `dateModified`.
- `assets/social.png` is 1280 × 640, for link previews.
