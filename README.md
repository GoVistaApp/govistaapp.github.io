# govistaapp.github.io

Static host for GoVista invite Universal Links / App Links.

## URLs

- Invite (preferred): `https://govistaapp.github.io/invite/?code=XXXXXXXX`
- Invite (legacy path): `https://govistaapp.github.io/invite/XXXXXXXX` → custom `404.html`
- AASA: `https://govistaapp.github.io/.well-known/apple-app-site-association`
- Android: `https://govistaapp.github.io/.well-known/assetlinks.json`

## Deploy

This repo is published via GitHub Pages from the `main` branch (root).

```bash
git add -A
git commit -m "Update invite landing"
git push origin main
```

Pages usually updates within 1–2 minutes.
