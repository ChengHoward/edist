# Custom Electron distributions

## cloudbypass

Foundation customizations: UA / Client Hints, networking, trusted input, DOM automation, file input, and JavaScript dialogs.

Current prerelease: [46.0.0-cloudbypass.1](https://github.com/ChengHoward/edist/releases/tag/v46.0.0-cloudbypass.1), Windows x64 only. Runtime base: Electron 46.0.0-alpha.14, Chromium 160.0.8168.0, Node 26.13.1, ABI 154. Six native suites passed 55/55 cases, followed by isolated npm installation and public TypeScript checks. This is an alpha-based custom distribution; no Linux or macOS binary is published for 46.0.0-cloudbypass.1.

Source: [ChengHoward/electron at 6dbd935](https://github.com/ChengHoward/electron/commit/6dbd935aea3cc86023d9486d9829393f6afb019a), tagged [v46.0.0-cloudbypass.1](https://github.com/ChengHoward/electron/tree/v46.0.0-cloudbypass.1). The same-named edist tag identifies this distribution repository's metadata commit, not the Electron source commit. Exact attribution and compact acceptance evidence accompany the release.

## desktop

Includes the cloudbypass foundation plus native panels, menus, page information, certificate UI, virtual cursor, and desktop interaction enhancements.

Current release: [45.0.0-desktop.3](https://github.com/ChengHoward/edist/releases/tag/v45.0.0-desktop.3). Available binary: Windows x64 only. Adds native scrollbar corner avoidance; upstream scrollbar appearance is unchanged. desktop.2 was the unchanged-binary rename of cloudbypass.11 and remains available.

## Installation

The npm package name remains `electron`. Select an exact distribution version; the two editions have independent release numbers.

```ini
electron_mirror=http://127.0.0.1:8787/electron/
electron_custom_dir=v{{ version }}
electron_use_remote_checksums=1
```

```powershell
# cloudbypass prerelease (Windows x64)
npm install --save-dev http://127.0.0.1:8787/electron/npm/electron/-/electron-46.0.0-cloudbypass.1.tgz
# desktop (Windows x64)
npm install --save-dev http://127.0.0.1:8787/electron/npm/electron/-/electron-45.0.0-desktop.3.tgz
```

GitHub npm packages: [cloudbypass prerelease](https://github.com/ChengHoward/edist/releases/download/v46.0.0-cloudbypass.1/electron-46.0.0-cloudbypass.1.tgz), [desktop](https://github.com/ChengHoward/edist/releases/download/v45.0.0-desktop.3/electron-45.0.0-desktop.3.tgz).

For installation from GitHub, select edist as the binary mirror before npm runs the official package installer:

```powershell
$env:ELECTRON_MIRROR = 'https://github.com/ChengHoward/edist/releases/download/'
$env:ELECTRON_CUSTOM_DIR = 'v{{ version }}'
$env:electron_use_remote_checksums = '1'
npm install --save-dev 'https://github.com/ChengHoward/edist/releases/download/v46.0.0-cloudbypass.1/electron-46.0.0-cloudbypass.1.tgz'
```

The npm distribution version is 46.0.0-cloudbypass.1; `process.versions.electron` remains 46.0.0-alpha.14. Rebuild native modules for ABI 154. The installer otherwise searches the official electron/electron repository, which does not contain this custom tag.

## Historical releases

Earlier releases remain available for compatibility. [45.0.0-cloudbypass.2](https://github.com/ChengHoward/edist/releases/tag/v45.0.0-cloudbypass.2) remains available with Windows x64 and Linux x64 binaries. Its Linux evidence is primarily static inspection; do not infer full runtime parity or apply that evidence to version 46.

Versions 45.0.0-cloudbypass.3 through .11 are legacy combined distributions, separate from the foundation-only 45.0.0-cloudbypass.2 and 46.x releases. Historical assets, manifests and reports retain their original identifiers.

## Local mirror

Start the local service from the mirror directory with `npm run serve:local`. The optional existing tunnel serves the same files at https://mirror.cloudbypass.com/electron/ . Local service health: http://127.0.0.1:8787/electron/healthz .

Registry tags: `cloudbypass` points to the Windows x64 prerelease 46.0.0-cloudbypass.1; `desktop` and `latest` point to 45.0.0-desktop.3. GitHub's latest release also remains desktop.3; version 46 is marked prerelease. Historical exact-version URLs, including the previous Linux binaries, remain available.
