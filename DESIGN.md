---
name: pixelfx
version: 0.3.0
theme: single dark play field
palette:
  canvas: "#000000"
  surface: "#111111"
  stage: "#15131d"
  border: "#333333"
  accent: "#f53cd1"
  text: "#ffffff"
  muted: "#999999"
typography:
  display:
    family: "Patch Pixel"
    fallback: "ui-monospace, SFMono-Regular, monospace"
    weight: 400
    sizes:
      h1: "54px/66px"
      section: "27px/33px"
      sheet: "36px/44px"
  text:
    family: "Funnel Sans"
    fallback: "system-ui, -apple-system, Segoe UI, sans-serif"
    weights: [400, 500]
    sizes:
      body: "15px/1.5"
      lead: "17px/1.4"
      caption: "14px/1.4"
      tile: "14px/1.3"
  mono:
    family: "Red Hat Mono"
    fallback: "ui-monospace, SFMono-Regular, Menlo, monospace"
    weights: [400, 500]
    sizes:
      micro: "11px/1"
      ui: "12px/1"
      link: "13px/1"
      facts: "12px/1.5"
    letterSpacing: "0.04em"
spacing:
  unit: 4px
  scale: [4, 8, 12, 16, 20, 24, 28, 32, 40, 48]
  layoutMaxWidth: 1240px
  gridMinColumn: 176px
  gridGap: 12px
radii:
  all: 0
  rationale: square pixel edges only
---

# Design

## Visual Atmosphere & Philosophy

The interface is a dark play field, not a themed app. The effects are the only color; the chrome recedes into
black, one-pixel lines and small monospaced labels. Play is black in every context, so the gallery has a single
theme by design rather than a missing light mode.

The visual reference is a sprite sheet or an arcade contact sheet: a dense, even grid of stages, each effect
isolated and readable at 1×. Nothing in the interface should compete with the pixels inside a stage.

Three principles:

1. **The effect is the subject.** No gradients, glows, shadows or decorative surfaces behind it.
2. **Pixel discipline.** Crisp edges, square corners, integer spacing, no blur on artwork.
3. **Quiet chrome.** White text, grey metadata, one accent for the brand mark only. Labels are short and
   lowercase where the product voice allows it.

The accent (`#f53cd1`) belongs to the Patch mark and brand moments. It is not a button color, a hover state or a
chart color. Status and selection are expressed with the text color and the border color.

## Component Guidelines

### Play field and grid

- Canvas is `#000000`; a stage sits on `#15131d` so transparent effects remain visible.
- The content column is at most `1240px`, centered, with at least `16px` side padding and safe-area insets.
- The grid uses `repeat(auto-fill, minmax(176px, 1fr))` with a `12px` gap and dense flow.
- Each cell holds one effect at its native aspect ratio, scaled with `image-rendering: pixelated`.
- Do not put text over a stage. Captions sit below the canvas.

### Header

- Display type at `54px/66px` for the `pixelfx.` wordmark; the mark is a 42×42 crisp-edged SVG.
- The subtitle uses `17px/1.4` text in `#999999`, never in pure white.
- Navigation links are `13px/1` mono, muted, with a one-pixel bottom border that turns white on hover.

### Category bar and chips

- The bar is sticky, black, with a single `1px` `#333333` bottom border.
- Chips are square, transparent, `1px` border, `12px/1` mono, `6px 10px` padding.
- Selected chip inverts: white background, black text. Counts inside a chip are muted; on a selected chip they
  use `#555555`.
- Hover raises the border to `#999999`; it does not fill the chip.

### Effect tile

- No card, no radius, no shadow. The stage is the visual container.
- Name uses `14px/1.3` text at weight 500; metadata uses `11px/1.3` mono in `#999999`.
- Hover may lift the border or brighten the caption; it must not animate the artwork.
- Long names truncate with an ellipsis rather than wrapping into the next row.

### Detail sheet

- The sheet is a full-viewport dialog on black, with a large stage, facts list and controls.
- Title uses `36px/44px` display; the id line is `12px/1.4` mono in `#999999`.
- Facts use a two-column grid (`auto 1fr`) with `4px 16px` gaps and `12px/1.5` mono.
- Controls are rows of square buttons. Labels are `11px/1` mono, muted, fixed at `64px` where alignment matters.
- The source/code block is monospaced, on `#111111`, with no syntax color beyond text and muted.

### Buttons and inputs

- Buttons: `1px` border, transparent or `#111111` fill, `12px/1` mono, `6px 9px` padding, no radius.
- Hover changes border and text; pressed inverts like a selected chip.
- Inputs match the button height and use the same border. Placeholder text is `#999999`.
- Focus is always visible: `2px` solid white outline with `2px` offset. Never remove it.

### Empty and loading states

- Empty state is one muted sentence at `40px` block padding; no illustration.
- Loading uses the same grid skeleton, not a spinner with brand color.
- Errors are plain text in the interface, with the failing command or id when known.

### Motion

- Interface motion is limited to hover color and border changes; no parallax, bounce or reveal animation.
- Motion belongs to the effects. Respect `prefers-reduced-motion` by pausing autoplay previews, not by
  restyling the page.

## Do's and Don'ts

### Do

- Keep the canvas black and the chrome monochrome.
- Use one-pixel borders and square corners everywhere.
- Use the mono face for ids, counts, labels and code.
- Keep metadata muted so the effect name reads first.
- Let palettes inside effects provide color.
- Use `image-rendering: pixelated` on every effect canvas.
- Keep tap targets at least 32×32 px and focus outlines visible.

### Don't

- Don't add gradients, glows, drop shadows or glass panels to the chrome.
- Don't round cards, buttons, inputs or dialogs.
- Don't use the accent for interactive states or large fills.
- Don't place copy over a playing effect.
- Don't animate the layout or the grid.
- Don't introduce a light theme that changes the play field.
- Don't add a second display face or a decorative script font.

## Implementation notes

Tokens above mirror `gallery/style.css` (`--ground`, `--panel`, `--stage`, `--ink`, `--quiet`, `--line`,
`--patch`). Display type is loaded from `gallery/fonts/PatchPixel-Regular.woff2`; text and mono faces load from
Google Fonts with system fallbacks. Effect palettes are content, not UI tokens: they come from
`src/core/color.js` (`PAL`) or the caller's `palette` option and must never be hard-coded into the interface.
