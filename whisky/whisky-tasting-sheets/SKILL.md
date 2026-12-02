---
name: whisky-tasting-sheets
description: Research a list of whiskies and produce a printable PDF of tasting sheets, one A4 landscape page per whisky, with the distillery's story, how it's made (malt, peat, stills, casks), tasting notes (with and without water), a 1–5 flavour profile, food pairings, key facts and a small map with a dot on the distillery. Use when the user asks for whisky or whiskey tasting sheets, a dram card, a tasting booklet, a whisky evening with friends, or "fiches de dégustation" for whiskies (Scotch, Irish, Japanese, Belgian, American…), in any language, as a colour version or an ink-saving print version.
---

# Whisky tasting sheets

Turns a list of whiskies into a PDF of tasting sheets: one A4 landscape page per whisky.

Each page has two parts:

- **Side panel**:
  - the whisky's name, distillery, region, country and ABV;
  - a map with a dot on the distillery. Scottish distilleries get a map of Scotland, not of the whole UK;
  - a short list of key facts.
- **Main column**:
  - a one-sentence hook;
  - the story;
  - how it's made;
  - tasting notes: eye, nose, palate, finish, and with a few drops of water;
  - a 1–5 profile and a "did you know?" box;
  - three pairings and one thing to avoid.

The tooling needs only:

- **Python 3**, standard library only.
- **A Chromium-family browser** (Chrome, Chromium, Edge or Brave) to print the PDF. If none is installed, the HTML can be printed by hand.

Nothing in this skill depends on a particular agent or harness.

## Files

- `scripts/build_sheets.py`: turns the whisky data (JSON) into one HTML file.
- `scripts/render_pdf.py`: prints that HTML to PDF with a headless browser.
- `assets/sheet.css`: the layout and both themes.
- `references/data-format.md`: the JSON format, with length budgets for every field. Read it before writing the data.
- `examples/four-whiskies.fr.json`: a complete example with four Scotch single malts, in French.

## Inputs to settle first

1. **The whiskies.** For each one: the distillery or brand, and the exact bottling (age, edition, batch, cask strength or not). The person may give a photo, a list or a shop link.
   - If the bottling is ambiguous and the versions differ a lot, ask. Examples: a standard release or its cask-strength version, an old label or the current one.
   - If you cannot identify a bottle at all, say so. Don't make up a sheet for it.
2. **The language.** Use the language the person asks for. If they don't say, use the language they are writing in. The built-in section labels cover `fr`, `en`, `nl`, `es`, `de` and `it`. For another language, add a block to `STRINGS` in `build_sheets.py`.
3. **The theme.**
   - `color`: a side panel tinted by the whisky's style.
   - `print`: white paper, thin lines, colour only in small text. Uses very little ink.

   If the person doesn't choose, build both.

Ask only for what you cannot infer. Don't ask the person about casks, peat or anything else you can research.

## Workflow

### 1. Research each whisky

Use whatever web search and page-reading tools you have. Prefer sources in this order:

1. The distillery's or brand's official page for that bottling, and the label itself.
2. Whiskybase, for the exact bottling: ABV, batch, cask types, release year.
3. Reference sites on distilleries: scotchwhisky.com (Whiskypedia), Difford's Guide, Undiscovered Scotland, Malt Madness.
4. Critics and competitions: Whisky Advocate, Whisky Magazine, Whiskyfun, IWSC, World Whiskies Awards.
5. Retailers, such as The Whisky Exchange or Master of Malt. Use them for official tasting notes, ABV and price when nothing better exists.
6. Wikipedia, only for history.

Collect, for each whisky:

- **The distillery**: founding year, founders and owners, and a story worth telling.
- **The place**: region (Speyside, Islay, Highlands…), water source, and the exact location for the map.
- **How it's made**:
  - malt and peat level (ppm), and who malts it;
  - fermentation time;
  - number, shape and heating of the stills, and the condensers (worm tubs or shell-and-tube);
  - double, triple or "2.5" distillation.
- **The casks**: bourbon, sherry (which type), wine, finishes, percentages, age.
- **The bottling**: ABV, cask strength, chill filtration, added colouring, batch.
- **Tasting and pairings**: official notes, critics' notes, any pairings the distillery suggests.
- **Recognition and price**: scores, medals, and a typical local price.

Rules:

- **Never invent a fact.** If something is missing, leave it out, or mark it clearly in the target language, for example "(estimate)" or "(estimation)".
- **Mark peat levels as estimates unless the distillery publishes them.** Most ppm figures circulate unofficially.
- **Check the batch or edition.** For example: "Batch 8 (2024)", or "NAS" for a whisky with no age statement.
- **When sources disagree, say so on the sheet**, for example: "Founded 1828 per the distillery; some sources say 1830."
- **Prices are local and change.** Write the country and "estimate" unless you saw the price in a shop.
- **The 1–5 profile is your own judgement** from the notes. The sheet already labels it as indicative.

### 2. Write the data file

Write one JSON file following `references/data-format.md`. Rules for the text:

- Write every text field directly in the target language: the labels in `technique`, `profile` and `facts` too.
- Stay within the length budgets. The page fits a fixed A4 sheet.
- **Use the same five profile labels for every whisky**, so people can compare them. The default is peat, fruit, sweetness, spice and maritime.
- **Put the whiskies in tasting order**, from lightest to heaviest:
  1. light and unpeated;
  2. fruity, from bourbon casks;
  3. sherried;
  4. lightly peated or coastal;
  5. heavily peated.

  Within a style, lower ABV before cask strength. Tell the person the order you chose.
- **Pick a `style` for each whisky:** `light`, `fruity`, `sherry`, `coastal` or `peated`. It sets the side panel's colour.

### 3. Build and render

Run these from any folder. Replace `SKILL_DIR` with this skill's folder.

```bash
python3 SKILL_DIR/scripts/build_sheets.py whiskies.json --out out/sheets-color.html --theme color
python3 SKILL_DIR/scripts/render_pdf.py out/sheets-color.html out/sheets-color.pdf
python3 SKILL_DIR/scripts/build_sheets.py whiskies.json --out out/sheets-print.html --theme print
python3 SKILL_DIR/scripts/render_pdf.py out/sheets-print.html out/sheets-print.pdf
```

- **Language:** `--lang en` overrides the language set in the JSON.
- **Country outlines:** the first run downloads them, about 3 MB of public-domain Natural Earth data, into `~/.cache/whisky-tasting-sheets/`. It reuses the wine skill's copy if there is one. Without network access, pass `--geo path/to/ne_50m_admin_0_countries.geojson`.
- **Browser:** `render_pdf.py` looks for Chrome, Chromium, Edge or Brave, or uses `$CHROME_PATH`. If none is found, tell the person to open the HTML in a browser and print it to PDF with these settings:
  - Layout: Landscape.
  - Margins: None.
  - Background graphics: on.

### 4. Check the result

- **Look at every page if you can view images.** For example, convert pages with `pdftoppm -png -r 60` or PyMuPDF, or open the PDF.
- **Long text is shrunk automatically.** The page shrinks text down to 78 % to make it fit.
  - If a page still looks cramped, shorten that whisky's longest fields and rebuild.
  - If you cannot look at the pages, compare each field with the length budgets.
- **Check the map:**
  - the dot sits on the distillery;
  - the labels don't overlap. If they do, drop `ref`;
  - if the dot is in the sea, recheck the coordinates.

### 5. Deliver

- Give the paths of the PDFs and the tasting order.
- Say which facts are estimates, and which bottles you could not identify or had to guess the edition of.
- Keep the JSON file next to the PDFs. The person can then ask for edits or for another language later.
- **Another language:** translate the JSON and rebuild. Don't research again.

## Design notes

- **Side panel colours** by `style`:
  - `light`: pale straw;
  - `fruity`: gold;
  - `sherry`: mahogany;
  - `coastal`: sea grey;
  - `peated`: peat-smoke black.

  The `print` theme ignores them.
- **Maps.** A distillery in Scotland gets a map of Scotland automatically, and one in Northern Ireland a map of the whole island of Ireland. `map.view` can set any other window (see `references/data-format.md`). Other countries show the mainland and nearby islands, cropped around the dot for very long countries such as Chile.
- **Fonts**: Cormorant Garamond and DM Sans, loaded from Google Fonts. Offline, the page falls back to Georgia and Arial; it still works, but looks plainer.
