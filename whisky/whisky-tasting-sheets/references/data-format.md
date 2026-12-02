# Data format

One JSON file describes the whole booklet. All text is plain Unicode. Don't use HTML or Markdown in it.

Write the text exactly as it should appear, in the target language. Use that language's punctuation: in French, `« »` and a space before `: ; ? !`. The build script adds the non-breaking spaces itself.

```json
{
  "lang": "en",
  "theme": "color",
  "title": "Whisky evening, 4 drams",
  "whiskies": [ { ...one object per whisky, in tasting order... } ]
}
```

- `lang`: one of `fr`, `en`, `nl`, `es`, `de`, `it`. It sets the section labels. The `--lang` option overrides it.
- `theme`: `color` or `print`. The `--theme` option overrides it.
- `title`: the PDF's document title. Optional.

## One whisky

The budgets below are for a sheet that fits without shrinking. A little over is fine, because the page shrinks text down to 78 %. Far over means you must shorten the text.

| Field | Type | Budget | Notes |
|---|---|---|---|
| `style` | string | | `light`, `fruity`, `sherry`, `coastal` or `peated`. Sets the side panel colour. |
| `number` | string | | Optional. Defaults to `01`, `02`… in file order. |
| `type_label` | string | ≤ 18 chars | Shown as a pill, for example "Peated · Islay", "Sherry · Cask strength". |
| `name` | string | ≤ 22 chars | Name and age, for example "Lagavulin 16". About 16 characters fit on one line; longer names wrap to two, which is fine. |
| `distillery` | string | ≤ 30 chars | The distillery, with the owner or bottler if useful: "Talisker (Diageo)". |
| `origin` | string | ≤ 40 chars | Region, country and ABV, for example "Islay · Scotland · 43%". |
| `hook` | string | ≤ 190 chars | One sentence: the most surprising true thing about this whisky or its distillery. |
| `story` | array of 2 strings | ≤ 340 chars each | First paragraph: the distillery's history. Second: what makes it special today, or the region. |
| `technique` | array of 5 `{label, text}` | label ≤ 12, text ≤ 125 chars | Pick from: water, malt, peat, fermentation, stills, distillation, condensers, casks, bottling. |
| `tasting` | `{eye, nose, palate, finish, water}` | ≤ 110 chars each, `water` ≤ 80 | The labels are added for you in the right language. `water` is optional: what a few drops change. |
| `profile` | array of 5 `{label, value}` | label ≤ 11 chars, value 1–5 | Use the same five labels for every whisky. Default: peat, fruit, sweetness, spice, maritime. Swap one for sherry, oak or power if it tells the whiskies apart better. |
| `did_you_know` | string | ≤ 170 chars | Optional. A fact that starts a conversation. |
| `pairings` | array of 3 `{kind, dish, note}` | kind ≤ 22, dish ≤ 24, note ≤ 45 chars | Cheese, chocolate, smoked fish, desserts… `kind` is the course or the source, for example "Cheese" or "The distillery’s pick". |
| `avoid` | string | ≤ 75 chars | Optional. The "Avoid:" label is added for you. |
| `facts` | array of 6 `{label, value}` | label ≤ 12, value ≤ 30 chars | Usually: age, ABV, casks, peat, stills or bottling (non-chill-filtered, natural colour), price. |
| `map` | object | | See below. |
| `sources` | string | ≤ 150 chars | Short source names, separated by ` · `. Add batch or edition notes here. |

### `map`

```json
{
  "country_iso3": "GBR",
  "country_label": "Scotland",
  "place": "Lagavulin, Islay",
  "lat": 55.636, "lon": -6.126,
  "caption": "The distillery on Lagavulin Bay, on Islay's south coast.",
  "ref": { "name": "Edinburgh", "lat": 55.953, "lon": -3.188 }
}
```

- `country_iso3`: the ISO 3166-1 alpha-3 code of the country in Natural Earth: `GBR` for Scotland, England, Wales and Northern Ireland, `IRL`, `JPN`, `USA`, `BEL`, `FRA`, `IND`, `TWN`…
- `country_label`: the name printed on the map, in the target language: "Scotland", not "United Kingdom".
- `place`: the label next to the dot. At most 24 characters.
- `lat` and `lon`: decimal degrees, south and west negative. Use the distillery itself. Look them up; don't guess.
- `caption`: one line under the map saying what the dot is. At most 90 characters.
- `ref`: optional. A reference city to help people find their way, usually the capital. Leave it out if it would sit on top of the dot.
- `view`: optional. Sets the map window:
  - With `GBR`, a distillery in Scotland gets a map of Scotland automatically, and one in Northern Ireland, such as Bushmills, a map of the whole island of Ireland.
  - `"scotland"` or `"ireland"` forces one of those windows.
  - `[lon_min, lon_max, lat_min, lat_max]` sets a custom window, for example Kentucky inside the USA: `[-90, -81.5, 36, 39.5]`.

## Example

`examples/four-whiskies.fr.json` is a complete, real example: four Scotch single malts, in French.
