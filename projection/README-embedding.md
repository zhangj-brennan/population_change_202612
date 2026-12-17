# Embedding this map

Live URL: https://zhangj-brennan.github.io/population_change_202612/projection/index.html

The page centers itself and is at most 880px wide (plus 10px padding each
side), the same as the main index page's graphic. Use this snippet wherever
the map is embedded:

```html
<style>
  .bc-reapportionment { container-type: inline-size; }
  .bc-reapportionment iframe { display: block; width: 100%; border: 0; height: 875px; height: min(calc(64.5cqw + 295px), 875px); }
  @container (width < 500px) { .bc-reapportionment iframe { height: calc(64cqw + 335px); } }
  @container (max-width: 370px) { .bc-reapportionment iframe { height: calc(65cqw + 370px); } }
</style>
<div class="bc-reapportionment">
  <iframe src="https://zhangj-brennan.github.io/population_change_202612/projection/index.html"
    width="100%" frameborder="0" scrolling="no"
    title="Projected 2030 Congressional Reapportionment"></iframe>
</div>
```

## Why container queries

Heights keyed to `@media` breakpoints follow the browser window, but the
iframe sits in Drupal's narrower content column, so the page inside it is
shorter than the height assumes and the gap shows as white space. The
wrapper `div` is a size container, so `cqw` (1% of the wrapper's width) and
`@container` rules size the iframe from the width it actually gets. The map
scales with width, so its height is close to a straight line in width.

## Notes

- Fitted from heights measured in headless Chrome with Benton loaded
  (2026-12-17, before the footnote went from 10px to 11px): 857px at 900px wide and up, 793px at 800, 728px at 700,
  664px at 600, 612px at 520; below 500px the map opens as the cartogram
  (585px at 360). Tested at 320–1000px: never clipped, usually about 15px spare.
- If you change the page's layout or add content (e.g. a longer footnote),
  re-measure and refit, or the bottom will be clipped.
- Browsers without container-query support (before 2023) fall back to a
  fixed 875px height.
- Requires a text format that doesn't strip `<style>` tags (Drupal's "Full
  HTML", not a restricted format).
