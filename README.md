# Papier

A light theme for [Standard Notes](https://standardnotes.com): warm, slightly yellowed paper, a single terracotta accent, and [Ioskeley Mono](https://github.com/ahatem/IoskeleyMono) across the whole interface.

## Install

1. In Standard Notes, open **Preferences → Plugins**.
2. Scroll to **Install Custom Plugin**, paste the URL below and click **Install**:

   ```
   https://cdn.jsdelivr.net/gh/borkomir/sn-papier-theme@main/ext.json
   ```

3. Pick **Papier** from the themes in the quick settings menu.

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
- **Markdown plugin** (`org.standardnotes.advanced-markdown-editor`): plugin editors ignore that setting, so the theme sets a line height of 1.7 for this editor. Change `--papier-line-height` in `theme.css` to adjust it.

Other editor plugins keep their own line height.

## Customizing

Fork the repo and edit the `PALETTE` and `FONT` sections at the top of `theme.css`; every other variable derives from them.

## Releasing a new version

1. Bump `version` in `ext.json` and the `@vX.Y.Z` tag in the `url` field and in the `@font-face` URLs in `theme.css`.
2. Commit, then tag: `git tag vX.Y.Z && git push --tags`.
3. Purge the jsDelivr cache so clients pick up the new `ext.json`:
   `https://purge.jsdelivr.net/gh/borkomir/sn-papier-theme@main/ext.json`

## Credits

- Font: [Ioskeley Mono](https://github.com/ahatem/IoskeleyMono) by ahatem, licensed under the SIL Open Font License 1.1 (see `fonts/LICENSE`).
- Palette inspired by the [NexQL Claudy Day](https://vscodethemes.com/e/ric-v.nexql-themes/nexql-claudy-day) VS Code theme.

## License

Theme code (CSS, JSON): [MIT](LICENSE). Font files in `fonts/`: [SIL OFL 1.1](fonts/LICENSE).
