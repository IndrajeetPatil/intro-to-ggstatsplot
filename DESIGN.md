---
version: alpha
name: Statistical Visualizations with {ggstatsplot}
description: >-
  Dark, monochrome presentation design inspired by Vercel's Next.js page: Geist
  type with tight tracking, a black canvas, unframed pictures, and a cool white
  beam of light on the title and section slides.
colors:
  canvas: "#000000"
  surface: "#0a0a0a"
  ink: "#ededed"
  secondary: "#a1a1a1"
  underline: "#707070"
  hairline: "#2e2e2e"
  node: "#1f1f1f"
  paper: "#ffffff"
  blue: "#52a8ff"
  blue-tint: "#10233d"
  beam: "#c8d2ff"
typography:
  hero:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 76px
    fontWeight: 450
    lineHeight: 1
    letterSpacing: -0.055em
  section:
    fontFamily: Geist, Arial, sans-serif
    fontSize: 96px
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
    fontSize: 20px
    fontWeight: 500
  mono:
    fontFamily: Geist Mono, Menlo, monospace
    fontSize: 16px
rounded:
  block: 6px
  pill: 999px
components:
  page:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
  code-block:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.block}"
  plot:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.block}"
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

The design is inspired by the dark theme of Vercel's [Next.js on Vercel](https://vercel.com/frameworks/nextjs) page. The interface is black, white, and grey, so the colour on a slide comes from the plots and pictures being discussed.

The one expressive element is a **beam of light**, drawn with CSS gradients, that falls from the top of the title and section slides. On the title slide it lights the package logo.

The deck is a 1280 × 720 Quarto RevealJS presentation (`theme: black`, `highlight-style: github-dark`), restyled in `style.css`. The front matter above mirrors the values used there.

## Colours

| Token | Value | Use |
| --- | --- | --- |
| `canvas` | `#000000` | Slide background |
| `surface` | `#0a0a0a` | Code blocks, pills, and diagram groups |
| `ink` | `#ededed` | Headings, lists, and key phrases |
| `secondary` | `#a1a1a1` | Ledes, captions, code comments, footers, and footnotes |
| `underline` | `#707070` | Link underlines, and diagram node outlines and edges |
| `hairline` | `#2e2e2e` | Borders of code blocks and pills, and list and table dividers |
| `node` | `#1f1f1f` | Diagram nodes |
| `paper` | `#ffffff` | Background the plots are drawn on |
| `blue` | `#52a8ff` | Current fragment, link hover, and focus rings |
| `blue-tint` | `#10233d` | Highlighted code lines and secondary diagram nodes |
| `beam` | `#c8d2ff` | Light beam and logo glow, at low opacity |

## Typography

- **Geist** sets all text, and **Geist Mono** sets code and function names. Both are self-hosted variable fonts in `media/fonts/`, next to their SIL Open Font License.
- Headings use weight 450, line height 1, and tight negative tracking. They are never bold.
- Hierarchy comes from size and from ink against grey, with weight 500 marking key phrases.

## Layout

- **Hero and section dividers:** large type on the left, with the beam falling on the right.
- **Split (`.split`):** the heading, `.lede`, and `.context` stack in the left third, and `.stage` holds the evidence in the right two-thirds.
- **Columns:** halves for comparisons, with a `.label` above each only when the content does not explain itself.

## Components

| Class | Purpose |
| --- | --- |
| `.picture` | A picture with an explicit size, placed directly on the canvas |
| `.covers` | Added to `.picture`: separate images in a row, with the canvas between them instead of a joined image on white |
| `.mark` | The logo on the title slide |
| `.label` | Subhead that tells two columns or examples apart; not an eyebrow above a single block |
| `.points` | Quoted findings with a run-in topic in ink, divided by hairlines |
| `.caption` | Takeaway below a picture, with its key phrase in bold |
| `.pills` | Short, unordered options |
| `.figure-stat` | A headline number and its qualifier |
| `.statement` | Large grey text with key phrases in ink |
| `.steps` | List whose current item turns blue |
| `.paired`, `.compact` | Stacked code-and-figure rows, and smaller code |

## Plots, pictures, and diagrams

Plots and pictures keep their own colours; the dark theme stops at their edges. Plots keep the white background they are drawn on. Pictures, plots, diagrams, and tables have no border, panel, or padding, and pictures and plots align left with the text.

Mermaid diagrams follow the dark theme:

| Role | Fill | Outline | Text |
| --- | --- | --- | --- |
| Main node, one per diagram | `ink` | `ink` | `surface` |
| Secondary node | `blue-tint` | `blue` | `ink` |
| Default node | `node` | `underline` | `ink` |
| Annotation | `canvas` | `underline`, dashed | `secondary` |
| Group | `surface` | `hairline` | `secondary` |

Charts about the project itself, such as the downloads chart, use a figure shape between 3:2 and 16:9, keep axis text readable at slide size, and drop titles that repeat the slide. Pictures stacked in one column share the same width.

## Do's and Don'ts

- **Do** put every picture in a `.picture` div, with an explicit image size.
- **Do** check that a slide fits in 720 pixels with all fragments shown.
- **Don't** frame pictures, plots, diagrams, or tables: a border must separate or group something.
- **Don't** add coloured cards, coloured borders, accent bars, or drop shadows.
- **Don't** recolour, invert, regenerate, or replace package plots, pictures, or the social card to suit the theme.
- **Don't** use emoji as icons; add a mask icon to `style.css` instead.
- **Don't** put small eyebrow labels above content; let the title, lede, or caption carry the information.
- **Don't** open a div with a level-three heading: Pandoc turns it into an extra slide. Use `.label`.
