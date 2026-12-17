# Embedding this map

Live URL: https://zhangj-brennan.github.io/population_change_202612/projection/index.html

The page centers itself and is at most 880px wide (plus 10px padding each
side), the same as the main index page's graphic, so the iframe can be full
width. Use this snippet wherever the map is embedded:

```html
<style>
  .reapportionment-2030 { height: 890px; }
  @media (max-width: 800px) { .reapportionment-2030 { height: 830px; } }
  @media (max-width: 700px) { .reapportionment-2030 { height: 760px; } }
  @media (max-width: 600px) { .reapportionment-2030 { height: 700px; } }
  @media (max-width: 500px) { .reapportionment-2030 { height: 640px; } }
  @media (max-width: 400px) { .reapportionment-2030 { height: 610px; } }
</style>
<iframe class="reapportionment-2030"
  src="https://zhangj-brennan.github.io/population_change_202612/projection/index.html"
  style="border:0;display:block;width:100%;" width="100%" frameborder="0"
  scrolling="no" title="Projected 2030 Congressional Reapportionment"></iframe>
```

## Notes

- Measured content height (Benton loaded, headless Chrome, 2026-12-17):
  857px at 900px wide and up, 793px at 800, 728px at 700, 664px at 600, 599px at 500, 566px at 400,
  585px at 360 (the tabs wrap). Each tier leaves about 25–40px of margin.
  If you add content to the page (e.g. a longer footnote), re-measure and
  raise these, or the bottom will be clipped.
- Fonts load from brennancenter.org, the same way as the main index page.
- Requires a text format that doesn't strip `<style>` tags (Drupal's "Full
  HTML", not a restricted format).
