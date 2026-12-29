# azurlane-card-images

Dock card images (shipyard art) for the Azur Lane Dock app
(github.com/soleki/azurlane-tauri).

Files mirror the layout of the source collection
github.com/Fernando2603/AzurLane — `images/skin/<skinId>/shipyard.png` —
so the app can load card art from:
`https://raw.githubusercontent.com/soleki/azurlane-card-images/main/images/skin/<skinId>/shipyard.png`

All artwork © Manjuu / Yostar (Azur Lane). Extracted assets belong to
their respective owners; this repo is a fan-app mirror for convenience.

## App updates

This repo also hosts `latest.json` (the Tauri updater manifest, served
directly from raw.githubusercontent.com with no redirect) so the app can
check for updates even when GitHub's release-asset redirect is
unreachable:

`https://raw.githubusercontent.com/soleki/azurlane-card-images/main/latest.json`

The manifest's download URL still points at the signed NSIS installer
on the GitHub Release. Regenerate it on each release (CI does this via
`.github/workflows/release.yml` in soleki/azurlane-tauri).
