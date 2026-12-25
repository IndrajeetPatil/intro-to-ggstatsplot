---
version: alpha
name: Statistical Visualizations with {ggstatsplot}
description: >-
  Monochrome presentation design inspired by Vercel's Next.js page: Geist type
  with tight tracking, an off-white canvas, hairline frames, and blue wireframe
  charts that cast light.
colors:
  canvas: "#fafafa"
  surface: "#ffffff"
  ink: "#171717"
  secondary: "#4d4d4d"
  statement: "#666666"
  underline: "#8f8f8f"
  hairline: "#e5e5e5"
  tint: "#f2f2f2"
  diagram-line: "#c9c9c9"
  blue: "#0068d6"
  blue-tint: "#e9f4ff"
  wireframe: "#52a8ff"
typography:
  hero:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 76px
    fontWeight: 450
    lineHeight: 1
    letterSpacing: -0.055em
  section:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 80px
    fontWeight: 450
    lineHeight: 1
    letterSpacing: -0.055em
  heading:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 48px
    fontWeight: 450
    lineHeight: 1
    letterSpacing: -0.055em
  lede:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 18px
    fontWeight: 500
  mono:
    fontFamily: Geist Mono, Menlo, monospace
    fontSize: 16px
rounded:
  frame: 6px
  pill: 999px
components:
  page:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
  frame:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.frame}"
    padding: 12px
  pill:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.pill}"
  code-highlight:
    backgroundColor: "{colors.blue-tint}"
---

# DESIGN.md

The visual design specification of the Statistical Visualizations with {ggstatsplot} presentation deck.

## Overview

The design is inspired by Vercel's [Next.js on Vercel](https://vercel.com/frameworks/nextjs) page. The interface is monochrome, so the only saturated colours on a content slide come from the plots and pictures being discussed.

The one expressive element is the **wireframe**: a statistical chart drawn in thin blue outlines that casts light down the slide. The title slide holds violin plots inside the package's hexagon, and section dividers use other chart types.

The deck is a 1280 × 720 Quarto RevealJS presentation (`theme: simple`), restyled in `style.css`. The front matter above mirrors the values used there.

## Colours

| Token | Value | Use |
| --- | --- | --- |
| `canvas` | `#fafafa` | Slide background |
| `surface` | `#ffffff` | Frames, code blocks, and pills |
| `ink` | `#171717` | Headings, lists, and key phrases |
| `secondary` | `#4d4d4d` | Ledes, labels, captions, and footers |
| `statement` | `#666666` | Running text of the conclusion |
| `underline` | `#8f8f8f` | Link underlines and dashed diagram outlines |
| `hairline` | `#e5e5e5` | One-pixel borders and list dividers |
| `tint` | `#f2f2f2` | Diagram groups |
| `diagram-line` | `#c9c9c9` | Diagram node outlines |
| `blue` | `#0068d6` | Current fragment, link hover, and focus rings |
| `blue-tint` | `#e9f4ff` | Highlighted code lines and secondary diagram nodes |
| `wireframe` | `#52a8ff` | Wireframe artwork only; too light for text |

## Typography

- **Geist** sets all text, and **Geist Mono** sets code and function names. Both are self-hosted variable fonts in `media/fonts/`, next to their SIL Open Font License.
- Headings use weight 450, line height 1, and tight negative tracking. They are never bold.
- Hierarchy comes from size and from ink against grey, with weight 500 marking key phrases.

## Layout

- **Hero and section dividers:** text stays in the left half; the wireframe fills the background on the right.
- **Split (`.split`):** the heading, `.lede`, and `.context` stack in the left third, and `.stage` holds the evidence in the right two-thirds.
- **Columns:** equal halves for comparisons, with one `.label` above each.

## Components

| Class | Purpose |
| --- | --- |
| `.frame` | White, hairline-bordered container for a figure, screenshot, or table; plot output gets it automatically |
| `.label` | Small grey title above a block |
| `.caption` | Takeaway below a frame, with its key phrase in bold |
| `.pills` | Short, unordered options |
| `.figure-stat` | A headline number and its qualifier |
| `.statement` | Large grey text with key phrases in ink |
| `.steps` | List whose current item turns blue |
| `.paired`, `.compact` | Stacked code-and-figure rows, and smaller code |

## Wireframes

- The SVG files live in `media/wireframes/` and are set with `background-image` on the slide heading.
- They share a 1600 × 900 canvas, a light source above the frame, `#52a8ff` outlines, and rays that fade to transparent.
- They are decorative: never put information in them that the slide text does not carry.

## Do's and Don'ts

- **Do** put every raster image and plot in a frame, with an explicit image size.
- **Do** check that a slide fits in 720 pixels with all fragments shown.
- **Don't** add coloured cards, coloured borders, accent bars, or drop shadows.
- **Don't** restyle the plots: they demonstrate the package's own defaults.
- **Don't** use emoji as icons; add a mask icon to `style.css` instead.
- **Don't** open a div with a level-three heading: Pandoc turns it into an extra slide. Use `.label`.
