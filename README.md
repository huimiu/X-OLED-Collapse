# X OLED Collapse

An ISC-licensed derivative of
[Kristijan1001/X-OLED-Collapse](https://github.com/Kristijan1001/X-OLED-Collapse).
This repository is not the official upstream project.

## Install

Install the userscript in Tampermonkey from the raw URL:

https://raw.githubusercontent.com/huimiu/X-OLED-Collapse/main/X-OLED-Collapse.user.js

## Controls

- **Alt+Q** toggles the left rail, right rail, top bar/composer, and floating
  controls between hidden and shown.
- **Alt+W** cycles through the supported timeline widths.
- The Tampermonkey menu still exposes the original per-feature toggles and
  timeline width control.

Automatic hover or screen-edge expansion is disabled. Collapsed areas return
only when explicitly shown, including through **Alt+Q**.

## Behavior

The userscript supports both X's modern layout and the older layout fallback.
On the modern layout, hiding the left navigation collapses it to an icon rail
and hiding the right rail lets the content grid and timeline expand into the
available space. It also retains the original controls for the sticky header,
inline composer, floating controls, true-black backgrounds, black outlines,
timeline centering, and timeline width.

## Security

The userscript runs on `x.com` and `twitter.com` and can read and modify the
page DOM. Review this source and any updates before enabling or updating it.

## Attribution and license

Based on **Kristijan1001/X-OLED-Collapse**, with original attribution
preserved. The project is distributed under the ISC license; see [LICENSE](LICENSE).
