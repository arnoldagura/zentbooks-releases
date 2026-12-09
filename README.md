# zentbooks-releases

ZentBooks desktop app downloads and update feed.

- `index.html`: the download page, served by GitHub Pages. Its button finds the newest published release's `x64-setup.exe` by itself.
- `guide.html`: the client trial guide, copied from `docs/client-trial-guide.html` in the app's repo. Copy it again when that changes.
- Releases (installers and `latest.json`, which installed apps read for updates) are made by the app repo's `desktop-release.yml`.
