# Embedding this map

Live URL: https://zhangj-brennan.github.io/population_change_202612/projection/index.html

The page centers itself and is at most 880px wide (plus 10px padding each
side), the same as the main index page's graphic. Use this snippet wherever
the map is embedded (for the Spanish version, change `index.html` to
`index_spanish.html`; the main page at `.../population_change_202612/` takes
the same snippet):

```html
<style>
  .bc-reapportionment { container-type: inline-size; }
  .bc-reapportionment iframe { display: block; width: 100%; border: 0; height: 734px; height: min(calc(52.9cqw + 258px), 734px); }
  @container (width < 500px) { .bc-reapportionment iframe { height: calc(53cqw + 305px); } }
</style>
<div class="bc-reapportionment">
  <iframe src="https://zhangj-brennan.github.io/population_change_202612/projection/index.html"
    width="100%" frameborder="0" scrolling="no"
    title="Projected 2030 Congressional Reapportionment"></iframe>
</div>
<script>
  // Fit each embed to its content: the page posts its height whenever it changes.
  if (!window.bcEmbedResize) {
    window.bcEmbedResize = true;
    window.addEventListener("message", function (e) {
      if (e.origin !== "https://zhangj-brennan.github.io") return;
      if (!e.data || e.data.type !== "bc-embed-height") return;
      document.querySelectorAll("iframe").forEach(function (f) {
        if (f.contentWindow === e.source) f.style.height = e.data.height + "px";
      });
    });
  }
</script>
```

## How the height works

Each page (main, projection, Spanish projection) runs a small script that,
when it is inside an iframe, posts its content height to the host page on
load, after fonts load and whenever it resizes. The `<script>` in the snippet
sets the iframe to exactly that height, so there's no white space below the
map and nothing is clipped, whatever the column width or fonts. The listener
is safe to paste with every embed on a page; it only registers once.

The `<style>` block is only a fallback for when the script is stripped or
blocked: a height fitted to the English projection page, keyed to the
wrapper's width with container queries (`cqw` is 1% of the wrapper's width)
rather than the window's. Without the script it leaves a little white space
on wide columns and can clip the Spanish page, which is taller.

## Notes

- The CSS fallback was fitted from heights measured in headless Chrome with Benton loaded
  (2026-12-17): 726px at 900px wide and up, 673px at 800, 620px at 700,
  568px at 600, 525px at 520; below 500px the map opens as the cartogram
  (486px at 360). Tested at 320–1000px: never clipped, usually 7–10px spare.
- With the script in place, layout changes need no refitting. Only the CSS
  fallback heights would need re-measuring.
- Browsers without container-query support (before 2023) fall back to a
  fixed 734px height.
- Requires a text format that doesn't strip `<style>` or `<script>` tags
  (Drupal's "Full HTML", not a restricted format).
