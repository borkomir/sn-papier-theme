# Papier

A light theme for [Standard Notes](https://standardnotes.com): warm, slightly yellowed paper, a single terracotta accent, and [Ioskeley Mono](https://github.com/ahatem/IoskeleyMono) across the whole interface.

## Install

1. In Standard Notes, open **Preferences → Plugins**.
2. Scroll to **Install Custom Plugin**, paste the URL below and click **Install**:

   ```
   https://cdn.jsdelivr.net/gh/borkomir/sn-papier-theme@main/ext.json
   ```

3. Pick **Papier** from the themes in the quick settings menu. The installed theme syncs to your other devices, but the active theme is chosen per device, so pick it on each one (web app included).

**Install from the desktop or mobile app, not the web app.** The web app can't download self-hosted plugins and shows *"Error downloading package details"*. A theme installed on desktop syncs to your other devices.

If you still get that error, paste the contents of [`install-code.txt`](install-code.txt) into the same field instead of the URL. It contains `ext.json` embedded as a base64 `data:` URL, so nothing has to be downloaded at install time.

Tested on desktop. Reports from the web app and iOS are welcome, especially if the font doesn't load.

## Palette

| Role | Color |
|---|---|
| Background | `#fbf8ef` |
| Sidebars | `#f5f0e3` |
| Selection / hover | `#ece5d3` |
| Text | `#2a2620` |
| Secondary text | `#5a5246` |
| Accent | `#a9442b` |

All text colors meet WCAG AA contrast against the main background.

## Line height

- **Super and plain text notes**: the theme leaves line height to you. Set it in **Preferences → Appearance → Line height** (a per-device setting).
- **Markdown plugin** (`org.standardnotes.advanced-markdown-editor`): plugin editors ignore that setting, so the theme sets a line height of 1.6 for this editor. Change `--papier-line-height` in `theme.css` to adjust it.

Other editor plugins keep their own line height.

## Customizing

Fork the repo and edit the `PALETTE` and `FONT` sections at the top of `theme.css`; every other variable derives from them.

## Font

The theme uses [Ioskeley Mono](https://github.com/ahatem/IoskeleyMono) everywhere. Where it comes from depends on the app:

- **Desktop**: the app's security policy blocks web fonts, so **install Ioskeley Mono on your computer** and restart Standard Notes. Without it you get the colours and a system monospace font.
- **Web**: the font is downloaded automatically.
- **iOS**: not verified yet. If the font doesn't show, installing it on the device should help.

## Updates

- **Desktop** downloads a local copy of the theme (`download_url` in `ext.json`) because its security policy only allows stylesheets served by the app itself. It checks `latest_url` for newer versions on its own.
- **Web and mobile** load `theme.css` from `@1`, which jsDelivr resolves to the newest `v1.x.x` tag. jsDelivr may take up to a day to notice a new release; restart the app after that.

If you installed Papier before 1.3.0, uninstall it and install it again once.

## Releasing a new version

1. Bump the version in `ext.json` (`version` and the tag in `download_url`) and in `package.json`, and the `@vX.Y.Z` tag in the `@font-face` URLs in `theme.css`.
2. Regenerate `install-code.txt` (base64 of a `data:application/json;base64,…` URL holding `ext.json`).
3. Commit, then publish a GitHub release with a new tag `vX.Y.Z`.
4. Purge the jsDelivr cache:
   - `https://purge.jsdelivr.net/gh/borkomir/sn-papier-theme@1/theme.css`
   - `https://purge.jsdelivr.net/gh/borkomir/sn-papier-theme@main/ext.json`

A breaking change would go to `v2.x.x` and need `@2` in `ext.json`, so existing installs would stay on 1.x.

## Credits

- Font: [Ioskeley Mono](https://github.com/ahatem/IoskeleyMono) by ahatem, licensed under the SIL Open Font License 1.1 (see `fonts/LICENSE`).
- Palette inspired by the [NexQL Claudy Day](https://vscodethemes.com/e/ric-v.nexql-themes/nexql-claudy-day) VS Code theme.

## License

Theme code (CSS, JSON): [MIT](LICENSE). Font files in `fonts/`: [SIL OFL 1.1](fonts/LICENSE).
