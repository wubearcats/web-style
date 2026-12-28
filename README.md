# Willamette web tool style guide

- `STYLE_GUIDE.md`: the rules, written for Claude (and people).
- `index.html`: the visual version, at https://wubearcats.github.io/web-style/. To preview changes, open it in a browser; there is no build step. It needs internet access for Bootstrap.
- `assets/site.css`: the theme to copy into tools. The site runs on this same file.
- `examples/`: complete pages to start from. The people and events in them are made up.

To use it, tell Claude: "Follow https://raw.githubusercontent.com/wubearcats/web-style/main/STYLE_GUIDE.md" (or the path to a
local copy), or put that line in a tool's `CLAUDE.md`.

When something changes, edit `assets/site.css` first, then the matching rule in `STYLE_GUIDE.md`, and check `index.html`.
Tools hold their own copy of `site.css`, so they change only when the file is copied to them again.
