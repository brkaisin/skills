# Whisky skills

One skill, **whisky-tasting-sheets**: from a list of whiskies to a printable PDF of tasting sheets, one A4 landscape page per whisky. It is the sibling of [wine-tasting-sheets](../wine/), adapted to whisky.

```
list of whiskies → research (distillery, Whiskybase, critics) → whiskies.json → HTML → PDF (colour and/or print)
```

Each sheet has:

- **The whisky**: name, distillery, region and ABV.
- **A small map** with a dot on the distillery. Scottish distilleries get a map of Scotland, not of the whole UK.
- **The content**:
  - a hook and the story of the distillery;
  - how it's made: malt and peat, stills, distillation, casks;
  - tasting notes, including what a few drops of water change;
  - a 1–5 profile (peat, fruit, sweetness, spice, maritime) and a "did you know?" box;
  - three pairings and one thing to avoid;
  - a box of key facts: age, ABV, casks, peat, bottling, price.

The agent puts the whiskies in tasting order, from the lightest to the most heavily peated.

```
whisky-tasting-sheets/
  SKILL.md                         the workflow: inputs, research rules, build, check, deliver
  references/data-format.md        the JSON format, with length budgets per field
  scripts/build_sheets.py          whiskies.json → HTML (standard-library Python, maps from Natural Earth)
  scripts/render_pdf.py            HTML → PDF with headless Chrome / Chromium / Edge / Brave
  assets/sheet.css                 layout and the two themes
  examples/four-whiskies.fr.json   a complete example: four Scotch single malts, in French
```

- **Languages:** section labels are built in for `fr`, `en`, `nl`, `es`, `de` and `it`. The agent writes the content itself in the requested language.
- **Themes:**
  - `color`: tinted panels. The side panel follows the whisky's style: light, fruity, sherry, coastal or peated.
  - `print`: white paper, thin lines. Saves ink.
- **Long text:** pages shrink their text, down to 78 %, when it would overflow.

## Install

Claude Code: `/plugin install whisky@brkaisin`. Codex / Copilot: the `whisky@brkaisin` plugin. Any other agent: `npx skills add brkaisin/skills -s whisky-tasting-sheets`. Details in the [repo README](../README.md#install). Then ask your agent:

> "make tasting sheets for these whiskies" / "fais-moi des fiches de dégustation pour ces whiskies, version imprimable"

## Requirements

- **Python 3**, standard library only.
- **A browser for the PDF:** Chrome, Chromium, Edge or Brave. Without one, open the HTML and print it to PDF in landscape, with background graphics on.
- **Network access:**
  - for the research;
  - once, to download about 3 MB of country outlines. If the wine skill already downloaded them, they are reused;
  - to load the Google Fonts. Offline, the sheets fall back to Georgia and Arial.
