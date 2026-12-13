# Tillo releases

App updates for Tillo POS. The app checks
`https://github.com/jackallalone-dev/tillo-releases/releases/latest/download/update.json`
and installs new versions from here.

Each release holds:

- `tillo-<version>.apk`: the signed app
- `update.json`: version, download link, SHA-256 and release notes

Made with `tools/tillo-license.py release` in the app project.
