# shuntman.github.io

The page at https://shuntman.github.io/, about [shuntman](https://github.com/shuntman/shuntman).

Plain static files, no build and no scripts. To look at it locally:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

- `index.html` names no version, so a release needs no change here. The set-up steps and the limits repeat the README of shuntman in short: change them when those change.
- After a change of the text, set `lastmod` in `sitemap.xml`.
- `assets/social.png` is 1280 × 640, for link previews.
