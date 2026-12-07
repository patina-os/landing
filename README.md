# landing

The landing page of [patina](https://github.com/patina-os/patina), the stylish, free
alternative to Windows for x86-64 and ARM, with its own assistant,
[kortex](https://github.com/patina-os/kortex).

A static page with no build step and no outside requests: no CDN, no analytics, no
Google Fonts. Everything it loads is in this repository.

```text
index.html            the page
press/index.html      the press kit: descriptions, facts, logos, screenshots and mockups
assets/site.css       aurora's light palette, the layout, the self-hosted fonts
assets/site.js        kortex's diagrams (the hero's, the models, the palette beside the panel), the contour lines and the rings around the wordmark (nothing talks to a server)
assets/fonts/         Sora, Source Sans 3 and JetBrains Mono (latin, latin-ext), with their OFL licences
assets/wordmark-*.svg the wordmark from patina's branding/export/, light and dark
assets/kortex-*.svg   kortex's diagrams as animated SVGs, light and dark, for patina's README
assets/welcome.jpg    the welcome at a first login, from patina's desktop workflow
assets/installer.jpg  the installer screenshot from patina's docs/screenshots/
assets/photocraft.jpg PhotoCraft's photocraft-filters.jpg (storytold/photocraft, MIT OR Apache-2.0; the painting is public domain)
assets/press/         the press kit's files: the marks from patina's branding/export/ (and the light
                      wordmark as a 1024 px PNG), the screenshots of patina's docs/screenshots/ as JPG,
                      the same screens in a laptop (mockup-*.jpg, drawn for this page) and thumbs/;
                      screenshot-elitebook.jpg is the maintainer's from an HP EliteBook 845 G7 (0.1.0-alpha.17),
                      the user's name blurred
```

## Preview

```sh
python3 -m http.server 8000    # then open http://localhost:8000
```

Opening `index.html` directly works too, but browsers block the font preloads on
`file://`, so the console shows harmless errors there.

## Publish

`.github/workflows/pages.yml` publishes `main` to GitHub Pages on every push, as is. Once,
in Settings → Pages, set Source to "GitHub Actions". The site is at
https://patina-os.github.io/landing/.

GitHub Pages lets browsers keep `assets/site.css` for ten minutes, so both pages link it
with a version (`site.css?v=…`): change that version in `index.html` and
`press/index.html` whenever the stylesheet changes. The press page's status line names
the current release; update it with each one.

## Keeping it in step with patina

- The colours are aurora's light palette (`themes/aurora/theme.yaml`, the `light:` block).
- The wordmark is `branding/export/wordmark-blocks.svg`; `wordmark-light.svg` is the same
  drawing with the letters in aurora light's ink. Copy them again when patina's change.
- The screenshots are CI's, scaled to 1600 and 1400 px as JPEG, nothing else changed;
  refresh them per release. `welcome.jpg` is `welcome.png` from the `desktop-amd64`
  artifact of patina's `desktop` workflow (`desktops/plasma/screenshot.sh`, which
  `docs/screenshots/` does not keep); `installer.jpg` is patina's
  `docs/screenshots/installer-amd64.png`.
- The ArtCraft apps are the ones listed at [craftingapps.org](https://craftingapps.org).
  The page calls them all ready for early use, the maintainer's call (October 2026), ahead
  of the labels on that site, which still list most as in development. The PhotoCraft
  screenshot is `docs/images/photocraft-filters.jpg` from [PhotoCraft](https://github.com/storytold/photocraft),
  scaled to 1400 px; its sources are in that directory's `SOURCES.md`.
- The ARM rows and the Apple Silicon note follow patina's `docs/hardware.md`, the roadmap
  steps its `docs/roadmap.md`.
- The downloads point at the latest releases by file name:
  `patina-amd64.hybrid.iso` and `SHA256SUMS` of patina (and, from the ARM section's
  Snapdragon card, `patina-arm64.hybrid.iso`, in the release since `v0.1.0-alpha.15`),
  `TryPatina.exe` and `TryPatina.exe.sha256` of
  [win-emulator](https://github.com/patina-os/win-emulator). Change them when a name changes.
- kortex's diagrams are examples in `assets/site.js`; nothing real runs. The hero's
  requests are what people ask an assistant for, after `kortex ›`, as the command palette
  shows them once Windows+A opened it on kortex (the `ask` key in patina's
  `defaults/keybindings.yaml`); the kortex section names that key and Windows+Shift+A (the
  `agent` key), which docks kortex's panel. The models follow patina's
  `defaults/settings.yaml` (`ai.local`, `ai.cloud`), the services named in the intro its
  `defaults/services.yaml`. "See every step" draws kortex 0.7's palette and panel: rows
  that ask in the agent's words, the command under them only for a step that runs
  `patina` or as root (kortex's rule), and the run kortex's README demo recorded.
- `kortex-ask-*.svg` (the hero's diagram) is the same diagram drawn as an SVG that
  animates without a script, with the fonts inside, in aurora's light and dark palettes,
  so patina's README can show it. Draw it again when the diagram changes.
  `kortex-things-*.svg` (what kortex works with) is drawn the same way; its card left the
  page in November 2026 for "See every step", and patina's README still shows it.

## Licence

GPL-3.0-or-later, like patina. The fonts, also those inside `assets/kortex-*.svg`, are
under the SIL Open Font License 1.1 (`assets/fonts/OFL-*.txt`).
