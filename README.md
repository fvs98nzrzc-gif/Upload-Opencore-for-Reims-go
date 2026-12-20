# OpenCore Assets Plugin (opencore.assets)

**English** | [简体中文](README.zh-CN.md)

An importable plugin (L3 sidecar process) for [Reims-Go](https://github.com/Nwflower/Reims-Go) that prepares the two pinned packages `reims-util` downloads from GitHub while it builds a macOS VM's OpenCore image:

| File | Upstream source | SHA-256 |
| :--- | :--- | :--- |
| `OpenCore-1.0.8-RELEASE.zip` | `acidanthera/OpenCorePkg` 1.0.8 release | `2011e8b7216ecb2645d97ea710df965947edd406846e92050b9bc4190be6d27b` |
| `OcBinaryData-32500d5e3313f11cad00351ba1c6f9a4aa6cb0f7.zip` | archive of `acidanthera/OcBinaryData` commit `32500d5e` | `1ced15b42352a3a6c1b76ca95951f337fa79899acfb4ed80f329191716623741` |

The digests are the pinned values of `reims-util` 0.1.0 (commit `7867384`). The plugin stores files that pass verification in `<data root>/cache/reims-util/`, the cache location `reims-util` itself reads.

## Why it exists

Creating a macOS VM needs those two packages. If GitHub is unreachable or very slow, creation stalls on the download. The plugin offers three ways to prepare them:

1. **Direct download** from GitHub, verified against the pinned digest.
2. **Mirror retry**: when the direct download fails, it tries the mirror prefixes `https://gh-proxy.org/`, `https://ghfast.top/`, and `https://gh-proxy.com/` in order. Whatever a mirror returns must still match the SHA-256 above; a mismatch moves on to the next mirror.
3. **Local import**: pick a zip you already downloaded. The plugin identifies which package it is by its SHA-256 and copies it into the cache once verified.

Whatever route is used, a file that is already in the cache with the right digest is never downloaded again.

## Install

1. Download [`opencore.assets-1.0.3.zip`](opencore.assets-1.0.3.zip) from the repository root.
2. In Reims-Go, open the **Plugins** page, choose to install a plugin archive, and pick the zip.
3. Installed plugins stay disabled by default. Enable it and confirm the notice: this is an L3 plugin that ships a native executable running with your Windows account's privileges; its only declared permission is `ui:slot` (view and command entries).
4. Once enabled, **Settings → Network** shows an "OpenCore Assets" row with the status of both packages, what is missing, and an **Import package** button. The full status view is also available from the Plugins page.

Equivalent CLI commands:

```powershell
reims-go plugin install opencore.assets-1.0.3.zip
reims-go plugin enable --approve-high-risk opencore.assets
reims-go plugin run opencore.assets status
```

## Usage

In the plugin view you can:

- see each pinned package's name, whether it is ready (green dot), its SHA-256, the current missing list, and the cache directory;
- **Refresh** to re-read the status;
- **Download packages** to fetch what is missing. When the direct download fails it retries through the mirrors while "Retry through mirrors when direct download fails" is checked, showing the file name, current host, and percentage or downloaded megabytes;
- **Import local package** to open the system file picker, choose a local zip, and see "Imported …" with a refreshed status once the digest matches;
- **Copy directory** to copy the cache path.

The plugin only handles `OpenCore-1.0.8-RELEASE.zip` and `OcBinaryData-32500d5e….zip`. Newer Reims-Go versions (`>=0.3.1-alpha`) also prepare the OVMF package; that is handled by Reims-Go's own pre-fetch and is out of scope here.

## Compatibility

- Platform: `windows-x64`
- Reims-Go: `>=0.2.16`
- Plugin APIs: `pluginApi >=1.3.0 <2.0.0`, `uiApi >=2.2.0 <3.0.0`, `bridgeApi >=1.0.0 <2.0.0`
- It shares the pinned digests and the cache directory with Reims-Go's built-in "OpenCore Assets" plugin, so whichever fills the cache first is fine; this plugin also works alone when the built-in one is disabled.

## Repository layout

```
opencore.assets-1.0.3.zip          importable plugin archive for Reims-Go
plugins/opencore-assets/
  plugin.json                      manifest (ID, permissions, commands, view)
  README.md                        build and pack instructions
  index.html                       package-root redirect (meta refresh to view/index.html)
  view/index.html                  plugin view
  sidecar/main.go                  sidecar process: status / prepare / import commands
  sidecar/main_test.go             sidecar tests
  sidecar/dialog_windows.go        system file picker used by import
  sidecar/dialog_other.go          stub for non-Windows builds
LICENSE
README.md                          this file
README.zh-CN.md                    Chinese README
```

## Building (optional)

Run from the root of a Reims-Go source tree (needs Go and the tree's `pkg/pluginsdk`, module `github.com/Nwflower/reims-go`):

```powershell
go build -trimpath -ldflags "-s -w" -o plugins/opencore-assets/bin/opencore-assets.exe ./plugins/opencore-assets/sidecar
reims-go plugin pack --out opencore.assets-1.0.3.zip plugins/opencore-assets
```

The archive contains `plugin.json`, the view pages, the sidecar sources, `README.md`, `bin/opencore-assets.exe`, and `SHA256SUMS`. `plugin pack` runs the static scan and manifest checks.

Releases are built and published by the public workflow in [`.github/workflows/release.yml`](.github/workflows/release.yml) when a `v*` tag is pushed; the zip committed here is the same file as the `v1.0.3` release asset.

## How it works and boundaries

- The sidecar walks up from its private data directory `<data root>/plugins/data/opencore.assets/` to find the data root and uses `<data root>/cache/reims-util/` as the cache directory.
- The view calls `command/invoke` through the host plugin bridge (`postMessage` RPC): `status`, `prepare {allow_mirror}`, and `import {path}`; without a path, `import` opens the native file picker.
- The view maps the palette the host sends in `reims:theme` / `theme.changed` messages onto its own variables, so it stays readable in dark, light, and system themes; it does not rely on CSS variables injected by the host.
- Downloads and imports are verified against SHA-256 and leave no temporary files on failure. The plugin does not modify VM configuration and sends nothing except to GitHub and the listed mirrors.
- Import only accepts the two packages whose digests match the table above; other files are rejected with a message.
- Disabling the plugin removes the settings entry; cached packages remain for `reims-util` to reuse.
- The view entry is declared as `entry.panelDir: "view"` plus view `entry: "index.html"` (that is `view/index.html`). The `index.html` at the package root is only a redirect page, so hosts that resolve `entry` relative to the package root also show the page.

## Checksum

SHA-256 of `opencore.assets-1.0.3.zip`:

```
7a039b06fed2986e7b15494f0635895a50766a434180486dd66918d4ca2347c4```

## License

The plugin manifest declares `Apache-2.0`; the repository's `LICENSE` file remains the MIT license created with the repository.
