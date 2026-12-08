# Making mock, dashboard and diagram images

Publishing a page turns each of these PNGs into an image that follows the reader's Confluence theme, light or dark. That only works if the image is made the way below. Follow all five rules.

## 1. Start from an HTML page

Every image has an HTML page behind it, its source page. Detailed mocks and dashboards are plain HTML. Rough wireframes and diagrams are inline `<svg>` inside an HTML page, not an `<img>` of a separate SVG file, so the page's colors reach them.

The source page sets its own size, such as the width and height of its main frame. Pass that size to `shoot` in rule 3.

## 2. Take every color from the product's color file

- Colors live in `~/.claude/reference/mock-colors/<product>.css`, for example `new-relic.css` for New Relic screens.
- Copy the file next to the source page and link it with `<link rel="stylesheet" href="new-relic.css">`.
- Use `var(--name)` for every color: backgrounds, text, borders, and the fill and stroke of SVG shapes (set in CSS, not typed into the shape). Type no color value into the page.
- The file gives each color two values: the dark one as the default, and the light one inside `@media (prefers-color-scheme: light)`. Publishing relies on this.
- If the color you need isn't in the file, add it there with both values, each read from a real screen in that theme. Never guess a light value from the dark one. Then copy the file next to the page again. If you can't get a value from a real screen, say so.

## 3. Take screenshots with `shoot`

```
python3 -I ~/.claude/skills/publish-to-confluence/scripts/confluence_rest.py shoot "<page.html>" "<out.png>" <width>x<height> [--scale <n>]
```

It renders the page in the dark theme at that window size, scale 2 unless you pass `--scale`, and records the page's path and the size inside the PNG. The document references this PNG. Don't screenshot any other way, and don't edit, move or rename the page or its color copy afterward without shooting again: publishing renders the page again, and if it differs from the PNG, the PNG uploads as it is.

## 4. Check screenshots at 1x or as a crop

A full 2x screenshot costs up to 4,784 tokens to look at. A 1x copy of a 1440 × 930 page costs about 1,770. To check one, run `shoot` with `--scale 1` into the scratch folder and look at that copy, or look at a crop of the part you're checking. The PNG the document references stays the 2x one.

## 5. Make no light version

Publishing makes it. Don't render, mock up or check a light theme while drafting.
