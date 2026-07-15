# Local Images Plus (Custom)

A custom fork of [obsidian-local-images-plus](https://github.com/Sergei-Korneev/obsidian-local-images-plus)
with a modified naming scheme for images downloaded from web pages.

## What's changed

In the stock plugin, images downloaded from web pages (HTML paste / external `<img>` links)
are saved using an **MD5 hash** filename, e.g. `1f65a58ce..._MD5.png`.

This fork names them using the **note name + millisecond timestamp + 2-char random suffix**:

```
<notename>-<Date.now()>-<2-char base36>.png
```

Example: `test-doc-1784085195245-a1.png`

This matches the style produced by directly pasted clipboard images (via Image Converter's
`{notename}-{timestamp}` preset), so both paths now use a consistent, human-readable name.

The random suffix is 2 base36 chars (1296 combinations). `Date.now()` is millisecond-level,
so even multiple images saved within the same second are distinguished; the 2-char suffix
covers the rare same-millisecond edge case.

Other defaults changed from stock:
- `useCaptions: false` — no caption line on converted tags
- `addNameOfFile: false` — no `Open: filename` line appended under pasted images

All other features (localization, folder organization, compression, MD5 for local pastes, etc.)
are unchanged.

## Install via BRAT (recommended)

1. Install the **BRAT** plugin in Obsidian (Community plugins).
2. BRAT settings → **Add a beta plugin** → paste this repo's GitHub URL.
3. Enable **Local Images Plus (Custom)** in Community plugins.
4. If migrating from the stock plugin, disable the original `Local Images Plus` to avoid
   double-processing the same notes.

## Install manually

Copy `manifest.json`, `main.js`, `styles.css` into:

```
<vault>/.obsidian/plugins/obsidian-local-images-plus-custom/
```

## Updating the fork

Edit `main.js` locally, commit, and push. With BRAT installed, use BRAT's
**Update** / **Check for updates** to pull the new build into your vault.

## License

Forked from `obsidian-local-images-plus`; retains the upstream license
(see the upstream repo for the full LICENSE text).
