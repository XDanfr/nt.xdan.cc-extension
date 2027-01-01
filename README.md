# nt.xdan.cc New Tab

A Chrome and Firefox extension that replaces the new tab page with [nt.xdan.cc](https://nt.xdan.cc), a customisable Material 3 Expressive start page.

The page is bundled into the extension from the [nt.xdan.cc repo](https://github.com/XDanfr/nt.xdan.cc) (the `site` submodule), so it opens instantly and works offline. Offline, shortcut icons fall back to letters, and anything that needs the internet (searching, suggestions, optional weather, fonts other than Outfit) waits until you're back online.

## What's new in v1.1.0

- **Dynamic Axis palettes & MCU 2025 variants** — expressive Material Color Utilities schemes with custom seed colours and contrast controls.
- **Automatic wallpaper colour extraction** — derives a matching Material 3 palette directly from your chosen background image.
- **12 morphing M3E clock shapes** — click or auto-morph on the minute across expressive shapes, plus digital & analogue styles.
- **Widgets & World Clocks** — built-in Focus timer, Scratchpad, Daily Tasks, optional Open-Meteo weather badge, and multi-timezone World Clocks.
- **`Ctrl/Cmd+K` Command Palette** — jump to shortcuts, toggle widgets, cycle clock shapes, switch themes, and run actions from the keyboard.
- **Shortcut folders & `Alt+1..9` quick launch** — group shortcuts by folder and open top items instantly with keyboard shortcuts.
- **Shareable theme codes** — export, import, and share your visual theme setup in one compact code.

## Privacy & Permissions

It collects no data and asks for no permissions at install. Optional host permissions are only used when you opt in to network features:

- `suggestqueries.google.com` — live search suggestions (receives what you type when enabled).
- `api.open-meteo.com` & `geocoding-api.open-meteo.com` — optional privacy-first weather badge (only queried when enabled).

Settings are stored by the extension, separately from nt.xdan.cc in the browser; use **Make it yours → Export / Import** (or shareable theme codes) to copy them across.

## Package

```bash
git clone --recurse-submodules https://github.com/XDanfr/nt.xdan.cc-extension.git
cd nt.xdan.cc-extension
npm run package
```

The script builds the page from `site/` (or a custom local checkout via `NT_SITE_DIR=/path/to/nt.xdan.cc npm run package`), adds the manifest and icons, and writes to `dist/`:

- `chrome/` and `nt-newtab-chrome-<version>.zip`
- `firefox/` and `nt-newtab-firefox-<version>.xpi`

A GitHub Action (`.github/workflows/sync-site.yml`) checks the nt.xdan.cc repo every six hours. When it has new commits, the action updates the submodule, bumps the patch version, checks that the package builds and pushes the result. You can also run it from the Actions tab.

To do it by hand, update the submodule and bump `version` in `src/manifest.json`:

```bash
git submodule update --remote site
```

## Install locally

**Chrome (and Chromium browsers such as Helium):** open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose `dist/chrome`. The `.zip` is for the Chrome Web Store.

**Firefox:** open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and choose `dist/firefox/manifest.json`. Temporary add-ons are removed when Firefox restarts. To keep it installed, sign the `.xpi` through [addons.mozilla.org](https://addons.mozilla.org/developers/) (listed or unlisted), or use Firefox Developer Edition / Nightly with `xpinstall.signatures.required` set to `false`.

## Icons

The PNG icons come from `src/icons/icon.svg`, the nt.xdan.cc favicon. To regenerate them (needs Playwright):

```bash
npm run icons
```
