### Some tools to help you set up and flash the [ёRadio](https://github.com/e2002/yoradio) esp32 web-radio project
---
#### 1. ёRadio - [simple myoptions.h generator](https://e2002.github.io/docs/myoptions-generator.html)
<img src="images/myoptions-generator.jpg" width="830" height="auto">


**myoptions.h** file generator for the [ёRadio](https://github.com/e2002/yoradio) project.
It is a single html file that runs in a browser (chrome, firefox, opera) or online.
After some actions with which, using the mouse and keyboard, the output is the configuration file **myoptions.h**, completely ready for use in the project.

https://e2002.github.io/docs/myoptions-generator.html

---

#### 2. ёRadio - [glyph-editor](https://e2002.github.io/docs/yoradio-glyph-editor.html)
<img src="images/glyph-editor.jpg" width="830" height="auto">


It is a single html file that runs in a browser (chrome, firefox, opera) or online.

##### Features

- Codepage switch: **CP1250 / CP1251 / CP1252 / CP1254**.
- Palette of all 256 glyphs with filter:
  - `0x80–0xFF` — letters and punctuation;
  - all `0x00–0xFF`;
  - changed glyphs only.
- Quick jump by character or hex code: enter `Ü`, `ą` or `0xDC` in `char or 0xNN` and press `Go`.
- 5×8 editor: click/drag pixels; row 6 is highlighted as baseline, row 7 is below baseline.
- Buttons:
  - `Clear` — clear the glyph;
  - `Reset glyph` — restore the original glyph;
  - `Copy C++` / `Paste bytes` — exchange 5 bytes through the clipboard;
  - arrows `↑ ↓ ← →` — shift the whole glyph;
  - `Bytes` field — direct 5-byte editing, e.g. `0x7E 0x11 0x11 0x11 0x7E`.
- Arbitrary text preview at `2×–8×` with a baseline guide; each codepage has its own sample with Polish/Turkish/French/Russian letters.
- `Load .h…` — load an existing `glcd_cpXXXX.h` as the new baseline.
- `Load overrides…` — apply a saved `glyph_overrides.json`.
- `Reset all` — discard all edits.
- `Download .h` — download the updated `glcd_cpXXXX.h`.
- `Download overrides` — download `glyph_overrides.json` containing changed glyphs only.

##### Recommended workflow

1. Open https://e2002.github.io/docs/yoradio-glyph-editor.html
2. Pick a codepage and edit glyphs.
3. Click **Download .h** and save it as `yoRadio/src/displays/fonts/glcd_cpXXXX.h`.

##### More info:
[using-the-visual-editor](https://github.com/e2002/yoradio/blob/main/yoRadio/fonts/README_EN.md#using-the-visual-editor)
