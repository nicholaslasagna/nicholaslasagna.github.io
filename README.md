# Nicholas Lasagna · Portfolio

Personal portfolio at https://nicholaslasagna.com, hosted by GitHub Pages.
Plain HTML, CSS, and JavaScript; no package installation or build step.

## Preview

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open http://127.0.0.1:8765. Before publishing, check desktop and narrow layouts,
light/dark themes, keyboard navigation, project disclosures, and all local links.

## Checks

```sh
python3 tests/check_site.py
node --check script.js
```

Keep degree dates and availability consistent across the page and metadata.
Preserve project permalinks. Clearly distinguish implemented features from research
goals, identify AI assistance where relevant, and avoid unverified metrics or
sole-authorship claims. The linked PDF résumé is maintained separately.

Project images show real output, so recapture them rather than redrawing them.
`realforge-review.webp` (and its `-phone` version, captured at phone width) is the
app's own patch review with a sample change,
`realforge-demo.mp4` is a window recording of RealForge 0.16.8, trimmed, with the
waiting sped up,
`realfiction-map.webp` comes from the public map at https://map.realfiction.live,
`reallang-diagnostic.svg` excerpts what `realc --emit-c` prints for a function named
`double`, and `riscv-encoder.svg` is the encoding of `beq x5, x6, +12`.

GitHub activity is an optional enhancement: the rest of the site remains usable
when JavaScript, external fonts, or the contribution service is unavailable.

## Security release checks

- When changing `index.html`, keep the Content Security Policy allowlist as narrow
  as possible. The `script-src` hash covers the executable theme bootstrap, not
  the JSON-LD metadata. If the bootstrap changes, update the hash using the exact
  script text between the tags, including whitespace, and run
  `python3 tests/check_site.py`. That check also parses the JSON-LD separately.
  Do not add `unsafe-inline` to make a failing check pass.
- When changing `script.js` or the GitHub activity provider, keep the chart optional.
  The response is capped at 96 KiB and the daily data at 371 entries. Smoke-test
  the page with the provider available and again with that request blocked in a
  local browser: the chart should render on success and stay hidden on failure.
  Check that the résumé link, theme toggle, and project details still work.
- After publishing, confirm the Pages run for the intended commit succeeded and
  open the live site to check the chart and any unexpected policy errors in the
  browser console. A successful build does not replace that live check.
