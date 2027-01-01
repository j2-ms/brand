# Stacksmith artwork

Use the [horizontal logo and standard icons](../README.md#product-logos) in most places. For the social preview, use the [dusk cover](../covers/stacksmith.jpg). It replaces the [original card](https://github.com/j2-ms/stacksmith/blob/a859e45d4df3b37d3bd4e70a4ac63f02cf5e4613/assets/brand/social/social-preview.png).

## Other sizes and shapes

| Use | Files |
| --- | --- |
| Stacked logo for narrow spaces | [On light](../marks/stacksmith-lockup-stacked.svg) · [On dark](../marks/stacksmith-lockup-stacked-on-dark.svg) · [One color](../marks/stacksmith-lockup-stacked-mono.svg) |
| Wordmark alone | [One color](../marks/stacksmith-wordmark.svg) |
| App icon | [192 px PNG](../marks/stacksmith-app-icon-192.png) · [Ember tile](../marks/stacksmith-app-icon-ember.svg) |
| Home screen | [180 px Apple touch icon](../marks/stacksmith-apple-touch-icon.png) |
| Browser tab | [16 px PNG](../marks/stacksmith-favicon-16.png) · [32 px PNG](../marks/stacksmith-favicon-32.png) · [ICO](../marks/stacksmith-favicon.ico) |

## The anvil

Three slabs make up the anvil. On the 64-unit grid each slab is 10 units high with a 4-unit gap. The horn tapers over 14 units. The heel has a 5-unit radius.

Center a standalone or stacked mark on the middle slab. In the horizontal logo the gap from the heel to the name is 30% of the mark’s width. Leave one slab height of clear space around the logo.

Use the full logo at least 80 px wide and the anvil alone at least 16 px wide. From 16 through 23 px, use the [browser artwork](../marks/stacksmith-favicon.svg). Its edges align with the pixel grid.

Keep the supplied colors and proportions. Don’t recolor individual slabs, rotate the mark, add effects or set the wordmark in another typeface.

## Design tokens

[CSS variables](tokens.css) · [JSON values](tokens.json)

The CSS defines light and dark colors for the surface, text, border and accent. It follows the reader’s theme. To select a theme explicitly, set `data-theme="light"` or `data-theme="dark"` on the root element. The stylesheet imports the typefaces from Google Fonts.

- **Color.** Iron provides the neutrals. Ember marks the anvil’s face, primary actions and focus. Reserve status colors for service state. For text on white, use Ember 700 (`#B23E06`). On an Ember fill, use Iron 900 (`#16191F`).
- **Typography.** Use Space Grotesk for headings, Inter for body text and JetBrains Mono for commands and labels. The JSON file lists sizes, line heights and weights.
- **Spacing.** Use a 4 px grid and 44 px controls. Corner radii are 3 px for inputs, 6 px for buttons and 10 px for panels. Reserve pill shapes for status.

## Portainer

[Stacksmith’s build](https://github.com/j2-ms/stacksmith/blob/main/brand.go) embeds one copy of the dark logo. To compare the two committed files, run these commands from this repository’s root with Stacksmith checked out alongside it.

```sh
git rev-parse HEAD:marks/stacksmith-lockup-on-dark.svg
git -C ../stacksmith rev-parse HEAD:assets/brand/logo/stacksmith-lockup-on-dark.svg
```

Matching Git blob IDs mean the files are identical. If they differ, replace the first `HEAD` with the brand revision recorded in [Stacksmith’s Portainer notes](https://github.com/j2-ms/stacksmith/blob/main/assets/brand/README.md) and compare again. A match there means Stacksmith still uses the recorded version.

For an update, copy the approved SVG unchanged, record its brand revision in those notes and check the sidebar and sign-in views. The notes also explain what happens to the service checksum if you replace the mounted logo on an existing host.
