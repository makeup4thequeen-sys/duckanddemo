# Duck & Demolish — CEF Desktop Builds

This repository packages the Duck & Demolish HTML game in the Chromium Embedded Framework (CEF), not Microsoft WebView2.

## Project layout

- `game/index.html` — the game (add the supplied `Duck-and-Demolish.html` here and rename it to `index.html`).
- `.github/workflows/cef-build.yml` — builds Windows x64 and Linux x64 packages using the official `chromiumembedded/cef-project` sample build.
- `launch-windows.bat` — starts the CEF browser with the local game page.

## Build

Push the game to `game/index.html`, then open **Actions → Build CEF desktop packages → Run workflow** (or push a commit). The workflow downloads the official CEF project and its matching CEF binary distribution, compiles the `cefsimple` host, and uploads platform ZIP artifacts.

CEF's upstream sample supports loading a local HTML file through its `--url=file://...` argument. The Windows launcher supplies that argument. On Linux, run the included launcher script.

## Notes

- CEF packages are large because Chromium's runtime libraries, resources, and locale files must ship beside the executable.
- The game currently imports Three.js, Cannon-es, PeerJS, and fonts from CDNs, so those features still need internet access. The HTML itself is packaged locally.
- Windows and Linux packages are separate. A Windows EXE is not a native SteamOS executable; use the Linux package on Steam Deck.
- This is a first packaging pass. The workflow must complete successfully before any artifact can be called a tested release.

## Upstream

- [Chromium Embedded Framework](https://github.com/chromiumembedded/cef)
- [Official CEF sample project and build instructions](https://github.com/chromiumembedded/cef-project)
- [CEF tutorial: loading a local file](https://chromiumembedded.github.io/cef/tutorial)
