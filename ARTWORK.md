# Artwork notes

## The j2.ms emblem

Use [the original SVG](marks/j2ms-logo.svg) on a dark background. The dot in the address also sits above the last stroke of the `m`, making a second `j`. Keep the mark together. Write `j2.ms` in ordinary text wherever someone needs to learn or type the address.

The file is a copy of the [original website artwork](https://github.com/j2-ms/www/blob/240e7cd3679f8b6e24d62e90eece21a9065443d1/static/j2ms-logo.svg). The lettering began with [Planet Kosmos](https://www.dafont.com/planet-kosmos.font) by Mads Rydahl.

## The two products

The [original Stacksmith artwork](https://github.com/j2-ms/stacksmith/tree/a859e45d4df3b37d3bd4e70a4ac63f02cf5e4613/assets/brand) sets the proportions. The Stacksmith logos, icons and [design tokens](stacksmith/README.md) retain their original contents. The icon filenames include the product name. The Buzz Server symbol and lettering were drawn to sit alongside them.

- On the 64-unit grid, each speech bubble has a 38 × 15 body with a 5-unit radius at the top right. Each tail runs 14 units across and 10 down. Leave four units between messages.
- The orange face and the first message use Ember `#F2610F`. The remaining shapes and lettering use Iron `#16191F` on light surfaces or `#F6F7F9` on dark ones.
- Both names use [Space Grotesk Bold](https://fonts.google.com/specimen/Space+Grotesk). The Buzz Server lettering uses 46.54 units with −0.04 em tracking. The space between words has 2.4 extra units. The first `r` and the `v` have 1.7 extra units to keep them apart.
- Leave at least one anvil slab’s height of clear space around the visible logo. Below 24 px, use the dedicated browser icons. The one-color SVGs use `currentColor` when embedded inline.

### Light and dark themes in a README

Use the public URLs for the [light](marks/buzz-server-lockup.svg) and [dark](marks/buzz-server-lockup-on-dark.svg) versions. This example goes directly above a heading that already says “Buzz Server”.

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/j2-ms/brand/main/marks/buzz-server-lockup-on-dark.svg">
  <img alt="" src="https://raw.githubusercontent.com/j2-ms/brand/main/marks/buzz-server-lockup.svg" height="56">
</picture>
```

Keep the public paths stable. For a logo that must work offline in a build, vendor the exact file with its source revision. Stacksmith embeds the [dark logo](marks/stacksmith-lockup-on-dark.svg) for Portainer.

## The covers

The ginger cat, desk and village come from the [profile banner](art/night-shift.jpg), [first published on the j2.ms GitHub profile](https://github.com/j2-ms/.github/blob/08af6c95b0cbee761ff11146e261b373692cede4/profile/assets/night-shift.jpg). OpenAI ImageGen produced [dusk](art/dusk.png) from that scene and [midnight](art/midnight.png) from both references. The logos and text were added separately.

To lay out either cover, fit the entire 1774 × 887 illustration to a 1280 × 640 canvas. Measure from the top left in pixels.

| Element | Position | Treatment |
| --- | --- | --- |
| Product name and symbol | Left edge of the orange shape at x 64, center of the SVG frame at y 207 | Dark-background logo, 1.47 px per viewBox unit |
| Two lines of copy | Left edge at x 64, baselines at y 316 and 367 | [Inter Regular](https://fonts.google.com/specimen/Inter), 38.5 px, `#DEE5ED` |
| j2.ms emblem | Left edge at x 64, bottom edge at y 506 | Scale until the visible artwork is 77 px wide |

Use the visible edges of the shapes for alignment. The SVGs include space around the artwork.
