---
version: alpha
name: MarkeThink
description: Marketing app for small businesses. Prism combines navy DM Sans type, blue actions, mint status indicators and a lavender canvas.
colors:
  background: "#e8eaff"
  foreground: &navy "#121437"
  card: &white "#ffffff"
  card-foreground: *navy
  primary: &prism-blue "#0840f5"
  primary-foreground: *white
  primary-hover: "#0739dc"
  primary-pressed: "#0632bf"
  muted: "rgba(15, 18, 19, 0.04)"
  muted-foreground: "#5a5e5f"
  border: "rgba(15, 18, 19, 0.08)"
  input: "rgba(15, 18, 19, 0.14)"
  ring: "rgba(15, 18, 19, 0.6)"
  ink: *navy
  brand: "#0de5ce"
  brand-hover: "#0dd4c2"
  brand-pressed: "#0cbeae"
  brand-foreground: "var(--ink)"
  brand-inverse: &lime "#d6fd3a"
  olive: *prism-blue
  wash: "#eee8ff"
  success: "#4a6200"
  neutral: "#b4b6b6"
  sand: "#e8dcc8"
  sage: "#dfe5dd"
  paper: "#fafaf6"
  danger: "#b42318"
  placeholder: "#666a6d"
  surface-hover: "#f6f7f6"
  sidebar: "#dcdef4"
typography:
  caption: { fontSize: 0.75rem, lineHeight: 1.4, letterSpacing: 0.01em }
  meta: { fontSize: 0.8125rem, lineHeight: 1.45, letterSpacing: 0.004em }
  small: { fontSize: 0.875rem, lineHeight: 1.5 }
  control: { fontSize: 0.9375rem, lineHeight: 1.4 }
  body: { fontSize: 0.9375rem, lineHeight: 1.5 }
  body-lg: { fontSize: 1rem, lineHeight: 1.5 }
  lead: { fontSize: 1.0625rem, lineHeight: 1.45 }
  title: { fontSize: 1.125rem, lineHeight: 1.4, letterSpacing: -0.008em }
  heading: { fontSize: 1.25rem, lineHeight: 1.36, letterSpacing: -0.01em }
  display: { fontSize: 1.375rem, lineHeight: 1.333, letterSpacing: -0.016em }
  display-lg: { fontSize: 1.625rem, lineHeight: 1.16, letterSpacing: -0.02em }
  page: { fontSize: 1.75rem, lineHeight: 1.12, letterSpacing: -0.023em }
  page-lg: { fontSize: 2.125rem, lineHeight: 1.08, letterSpacing: -0.027em }
  page-xl: { fontSize: "clamp(2.5rem, min(3.75vw, 10dvh - 2.5rem), 4.25rem)", lineHeight: 1.06, letterSpacing: -0.03em }
  story: { fontSize: "clamp(2.5rem, 1.25rem + 3vw, 4.25rem)", lineHeight: 1.04, letterSpacing: -0.03em }
rounded:
  action: 9999px
  mark: 10px
  nav: 12px
  nav-lg: 14px
  row: 16px
  card: 18px
  menu: 20px
  popover: 22px
  sheet: 24px
  dialog: 28px
  panel: 22px
spacing:
  card: 24px
motion:
  ease-out: { timingFunction: "cubic-bezier(0.23, 1, 0.32, 1)" }
  ease-out-soft: { timingFunction: "cubic-bezier(0.22, 1, 0.36, 1)" }
# Extensions this project's scripts read (not part of the DESIGN.md spec).
# The six overlapping lenses of the Prism mark.
x-brand:
  prism: { spring: "#42e865", mint: "#00dfc4", blue: "#0055fe", violet: "#ae8afe", cyan: "#00baff", lilac: "#a780fc" }
  tint: "#a17ffd"
# The three editable colors use six-digit hex for native color inputs.
x-brand-preview:
  # Local design experiments only. These colors never replace the published Prism palette.
  edgeComparison:
    accents: { Lime: "#cafa18", Gold: "#ffb224", Coral: "#ff715b" }
    grounds: { Cloud: "#fbfbff", Mist: "#f4f6ff", Periwinkle: "#edf0ff" }
  # Keep the former identity available for comparison with the live Prism theme.
  palettes:
    Original:
      brand: *lime
      ink: "#0f1213"
      background: "#eef0ef"
      sidebar: "#e4e7e6"
      placeholder: "#6a6e6f"
      hover: "#c6ee2a"
      text: "#4a6200"
      wash: "#f2f8d6"
      shadow: "rgb(130 170 0)"
  directions:
    Punch: { brand: "#ff4635", ink: "#251916", background: "#fff4e9", shape: Square, depth: Offset }
    Tide: { brand: "#12d9c4", ink: "#07334a", background: "#edf9fa", shape: Soft, depth: Line }
    Press: { brand: "#a3213d", ink: "#301720", background: "#f9f4ec", shape: Square, depth: Line }
    Signal: { brand: "#3055ed", ink: "#101d40", background: "#eff3ff", shape: Sharp }
    Solar: { brand: "#ffcf24", ink: "#182747", background: "#fcf7e9", shape: Round, depth: Offset }
    Bloom: { brand: "#ff8cb4", ink: "#47132b", background: "#fff2f5", shape: Round }
    Slate: { brand: "#455974", ink: "#141c28", background: "#eaf0f6", shape: Sharp, depth: Line }
    Grove: { brand: "#a4ec94", ink: "#12362e", background: "#eff6ef", shape: Soft }
    Pixel: { brand: "#713cff", ink: "#20143b", background: "#f5f0ff", shape: Square, depth: Offset }
    Orbit: { brand: "#ff893c", ink: "#2d174a", background: "#f6f1ff", shape: Round }
    Mint: { brand: "#00a871", ink: "#0d342c", background: "#e9faf0", shape: Round, depth: Line }
    Field: { brand: "#f5ec47", ink: "#093924", background: "#f6f7ee", shape: Sharp, depth: Offset }
    Muse: { brand: "#ceb2ff", ink: "#312344", background: "#f8f5fd", shape: Petal }
    Ember: { brand: "#d34417", ink: "#371d16", background: "#faf1e8", shape: Sharp, depth: Line }
    Wave: { brand: "#ff7e7b", ink: "#102953", background: "#ebf7ff", shape: Round, depth: Offset }
    Noir: { brand: "#191919", ink: "#101010", background: "#f6f6f6", shape: Square, depth: Line }
    Peach: { brand: "#ffa772", ink: "#562435", background: "#fff3eb", shape: Petal, depth: Line }
    Kite: { brand: "#0067cc", ink: "#122845", background: "#f6faff", shape: Soft, depth: Offset }
    Fern: { brand: "#507045", ink: "#26331e", background: "#f2f5e9", shape: Petal }
    Iris: { brand: "#e0369a", ink: "#29164d", background: "#fbf1fc", shape: Soft, depth: Line }
    Bolt: { brand: "#fdff43", ink: "#302188", background: "#f0efff", shape: Sharp, depth: Offset }
    Clay: { brand: "#c57b55", ink: "#3b231f", background: "#f8f2e8", shape: Soft }
    Echo: { brand: "#86c6ff", ink: "#16253b", background: "#f0f5f9", shape: Round, depth: Line }
  depth:
    Line:
      ctl: "0 0 0 1px color-mix(in srgb, var(--ink) 17%, transparent)"
      card: "0 0 0 1px color-mix(in srgb, var(--ink) 13%, transparent)"
    Offset:
      ctl: "0 0 0 1px var(--ink), 0 2px 0 var(--ink)"
      card: "0 0 0 1px var(--ink), 2px 3px 0 var(--ink)"
  shapes:
    Sharp: { mark: 2px, nav: 4px, nav-lg: 5px, row: 6px, card: 8px, menu: 12px, popover: 12px, sheet: 14px, dialog: 18px, panel: 14px, action: 5px }
    Soft: { mark: 6px, nav: 8px, nav-lg: 10px, row: 12px, card: 14px, menu: 16px, popover: 18px, sheet: 20px, dialog: 24px, panel: 18px, action: 12px }
    Round: { mark: 16px, nav: 20px, nav-lg: 22px, row: 24px, card: 26px, menu: 28px, popover: 30px, sheet: 32px, dialog: 36px, panel: 28px }
    Square: { mark: 0px, nav: 0px, nav-lg: 0px, row: 0px, card: 0px, menu: 8px, popover: 8px, sheet: 4px, dialog: 12px, panel: 4px, action: 0px }
    Petal: { mark: "12px 3px", nav: "16px 4px", nav-lg: "18px 6px", row: "20px 6px", card: "22px 6px", menu: "24px 12px", popover: "26px 12px", sheet: "28px 14px", dialog: "32px 18px", panel: "24px 15px", action: "20px 5px" }
x-fonts:
  sans: '"DM Sans", ui-sans-serif, system-ui, sans-serif'
  client: '"Inter", "Inter Fallback", ui-sans-serif, system-ui, sans-serif'
  serif: '"Instrument Serif", "Instrument Serif Fallback", ui-serif, Georgia, serif'
x-shadows:
  ctl: "0 0 0 1px rgb(0 0 0 / 7%), 0 1px 2px rgb(0 0 0 / 5%), 0 3px 6px -3px rgb(0 0 0 / 7%)"
  card: "0 0 0 1px rgb(0 0 0 / 4%), 0 1px 3px rgb(0 0 0 / 5%), 0 6px 14px -6px rgb(0 0 0 / 8%)"
  float: "0 0 0 1px rgb(0 0 0 / 6%), 0 2px 5px rgb(0 0 0 / 6%), 0 12px 28px -10px rgb(0 0 0 / 16%)"
  overlay: "0 0 0 1px rgb(0 0 0 / 6%), 0 3px 8px rgb(0 0 0 / 7%), 0 24px 52px -16px rgb(0 0 0 / 24%)"
  brand: "inset 0 0 0 1px color-mix(in srgb, var(--brand-text) 24%, transparent), 0 1px 2px rgb(0 0 0 / 6%), 0 4px 12px -6px color-mix(in srgb, var(--brand-shadow) 32%, transparent)"
  brand-hover: "inset 0 0 0 1px color-mix(in srgb, var(--brand-text) 28%, transparent), 0 1px 3px rgb(0 0 0 / 7%), 0 6px 16px -8px color-mix(in srgb, var(--brand-shadow) 45%, transparent)"
  brand-ring: "0 0 0 5px color-mix(in srgb, var(--primary) 45%, transparent)"
# CSS variables the app already reads, kept by name: variable -> color token.
x-weights: { normal: 400, medium: 500, semibold: 600, bold: 700 }
x-layers:
  backing: -1
  raised: 10
  shade: 15
  panel: 20
  sticky: 30
  rail: 40
  dropdown: 50
  modal: 60
  menu: 70
  confirm: 80
  tooltip: 90
  toast: 100
  picker: 110
x-root-vars:
  scrollbar-thumb: "rgb(0 0 0 / 20%)"
  scrollbar-thumb-inverse: "rgb(255 255 255 / 20%)"
  radius: "0.875rem"
  hairline: "1px"
  hairline-dense: "0.5px"
  redline: "#d2263d"
  image-edge: "rgb(0 0 0 / 10%)"
  image-edge-inverse: "rgb(255 255 255 / 10%)"
  avatar-shadow: "drop-shadow(0 1px 0.75px rgb(0 0 0 / 10%)) drop-shadow(0 3px 3px rgb(0 0 0 / 7%))"
  elevation-inverse: "0 0 0 1px rgb(255 255 255 / 10%)"
  material-bar: "color-mix(in srgb, var(--background) 72%, transparent)"
  material-raised: "rgb(255 255 255 / 84%)"
  material-blur: "blur(20px) saturate(180%)"
  scrim-blur: "blur(6px)"
  background: background
  sidebar: sidebar
  ink: ink
  placeholder: placeholder
  foreground: foreground
  card: card
  card-foreground: card-foreground
  primary: primary
  primary-foreground: primary-foreground
  primary-hover: primary-hover
  primary-pressed: primary-pressed
  muted: muted
  muted-foreground: muted-foreground
  border: border
  input: input
  ring: ring
  brand: brand
  brand-hover: brand-hover
  brand-pressed: brand-pressed
  brand-foreground: brand-foreground
  brand-inverse: brand-inverse
  brand-shadow: "#2115cd"
  eric: brand-inverse
  brand-text: olive
  wash: wash
  success: success
  neutral: neutral
x-deprecated:
  "#f7f8f7": surface-hover
x-validator:
  components: [src/components/ui, src/components/bits.tsx]
  exempt: [src/components/pieces.tsx, src/pages/BrandBook.tsx, src/brand.ts, src/components/ideas.tsx, src/photos.ts, src/theme.generated.css]
---

# MarkeThink design system

Edit the tokens in the front matter here. Run `npm run ds:theme` to regenerate `src/theme.generated.css`, `public/prism.svg` and `public/prism-mark.svg`. Commit the generated changes alongside this file. Run `npm run ds:ci` to catch drift.

## Overview

Prism pairs navy DM Sans with a lavender canvas and white cards. The mark has a spring green upper-left lens and no outlines. Primary actions use blue on light surfaces and mint on navy. Use lime for Eric and highlights on navy. The wordmark ends at the final k.

Account → Prototype → Preview app branding opens the same screen with temporary overrides from `x-brand-preview`. The logo can have its own lettering. All UI type stays in DM Sans. Client artwork keeps its original colors with `data-brand-base=""`. The controls use `data-brand-base="panel"` to retain Prism while comparing other directions.

## Implementing Prism

Share the [Prism brand guide](https://ogonzal87.github.io/markethink-prototype-v2/#/brand-guide) for the approved identity and campaign examples. It always uses the published artwork. Use the [component reference](https://ogonzal87.github.io/markethink-prototype-v2/#/kitchen-sink) to check the rendered system and [Home](https://ogonzal87.github.io/markethink-prototype-v2/#/home) to see the pieces together. Logo editing is available only through the local development server.

### Logo

| Placement | React | Static asset |
| --- | --- | --- |
| Light or lavender surface | `<Wordmark />` | `public/prism.svg` |
| Dark cover | `<Wordmark variant="cover" />` | `public/prism.svg#on-dark` for white lettering |
| Navigation with the business identity | `<BrandLockup />` uses `<Wordmark variant="compact" />` | Keep the client logo separate |
| App icon or square slot | Use the `symbol` URL from `src/lib/prismAssets.ts` | `public/prism-mark.svg` |

Import both components from `src/components/BrandLockup.tsx`. Scale the full lockup proportionally. Keep the final **k** clean. The archived `markethink.svg` and `mark.svg` support the old identity and lettering source. `BrandMark.tsx` draws the sample client's logo.

Version 2 is defined in `src/lib/prismGeometry.ts`. Overall size and symbol size are 100%. The mark uses 90.5% height within a 392 × 360 viewBox. The symbol gap is 146% of 9.733 units, or 14.21 units in a 304.977 × 48 lockup. The symbol center sits 4.4 units below the lettering center. These values are already applied in the SVG.

Keep the six lenses and four joins together in their isolated multiply group. The top-left lens is spring green. The star in the middle is transparent space. Check exports on white, lavender and navy. A renderer that drops blend modes will lose the darker overlaps. Use a transparent PNG in that case. The six art colors live in `x-brand.prism`. UI mint and button blue have their own roles.

### Eric and campaign imagery

Use `<EricDisc size={40} />` from `src/components/bits.tsx` for Eric's lime smiling star. Use `sticker` for a white edge over an image. Use `pulse` while Eric works. Keep the logo and Eric as distinct assets.

Show a small business owner doing the work. For a portrait, frame a clear gesture with the tools of the trade, such as a florist wrapping a bouquet or a mechanic adjusting a bike. For an illustration, use a single recognizable object, visible paint texture and directional light. Keep faces and tools clear of text and lens overlaps. See `src/pages/brand-review/Campaign.tsx` and `public/art/` for examples. Client campaigns retain the client's own art direction.

### Actions

Use `<Button variant="brand">` once for the main action. The default variant is `white`. Use `ink` for a strong secondary action, `soft` for a quiet one and `danger` for destructive choices. Give text actions a visible fill at rest. Name icon buttons with `aria-label` and show a visible focus state.

| Surface | Rest | Hover | Press | Label and icon |
| --- | --- | --- | --- | --- |
| Light | `primary` | `primary-hover` | `primary-pressed` | `primary-foreground` |
| Navy | `brand` | `brand-hover` | `brand-pressed` | `brand-foreground` |

Put `data-surface="dark"` on the navy container. The same button then inherits mint with navy text. A white card elsewhere keeps its blue action. The dark token overrides also support `data-theme="dark"` for future use. Full app dark mode still needs a complete surface palette and testing.

## Colors

- **background** — lavender canvas behind the app.
- **sidebar** — deeper lavender for navigation and the phone menu.
- **card** — white surface for cards, menus, popovers, dialogs and white buttons.
- **card-foreground** — navy text and icons on white surfaces.
- **ink** / **foreground** — primary text, headings, the ink button and the active pill.
- **muted**: a 4% ink tint. Use: soft fills behind chips and quiet buttons.
- **muted-foreground**: secondary text. Use: sublines, timestamps, captions under a title.
- **placeholder**: text for empty chat and search inputs. It clears 4.5:1 on the canvas and the lilac wash.
- **border** — dividers that become hairlines on high-density screens.
- **input** — the edge of an input field. Keep the focus treatment visible.
- **ring**: focus. Use: focus rings only. Buttons and links show a 2px outline for keyboard users. A field you type in uses `glow-focus` instead: its own edge darkens by 1px and a soft halo appears, so it never gets a second box inside it. Put `glow-focus` on whatever draws the field's edge, and `outline-none` on an input inside it. A field with no edge, such as search, shows only its caret.
- **primary** / **primary-foreground**: blue with white labels and icons on light surfaces. Inside dark panels, use mint with navy labels and icons.
- **primary-hover** / **primary-pressed**: progressively deeper blues for pointer hover and press.
- **brand**: mint for status indicators, badges and primary buttons on navy. On white it measures 1.6:1, so use the blue accent for text, icons and thin lines.
- **brand-hover** / **brand-pressed**: deeper mint fills for hover and press on dark panels.
- **brand-foreground**: text and symbols on brand fills. Defaults to ink.
- **brand-inverse**: brand highlights on an ink background. Dark accents need a lighter tint here.
- **olive**: the legacy token name for Prism blue. Use it for accent text, icons, rings and lines on light surfaces.
- **wash**: a pale lilac fill behind blue labels.
- **success**: green text for successful outcomes.
- **danger**: errors and stop actions. Use: error text, error dots, destructive labels.
- **neutral**: grey for idle icons. Use: task-type icons at rest.
- **sand** / **sage** — neutral fills behind images while they load.
- **paper** — off-white background for paper previews.
- **surface-hover**: hover fill on white. Use: hover of white buttons and rows. Replaces the old `#f7f8f7`.

## Typography

Use the self-hosted DM Sans files in `public/fonts/` throughout the interface. Include the Latin and extended Latin subsets and their license. Use 400 for body copy, 500 for emphasis, 600 for controls and product headings, and 700 for campaign headlines. The legacy `serif` class is a heading style. Inter and Instrument Serif are reserved for the client's brand specimens and campaign content.

Sizes below assume a 16px browser default. Use the named sizes to keep line height and letter spacing in sync as the text scales.

- **caption** 12px and **meta** 13px for uppercase labels and secondary information respectively.
- **small** 14px and **control** 15px for compact labels, navigation and buttons.
- **body** 15px and **body-lg** 16px for reading text and prominent task names.
- **lead** 17px for introductory text.
- **title** 18px and **heading** 20px for row titles and headings inside a side panel.
- **display** 22px and **display-lg** 26px for card and section headings, and for numbers. Never set a sentence in a side panel this large.
- **page** 28px and **page-lg** 34px for page titles.
- **page-xl** scales from 40px to 68px for a page title that shares the screen with controls.
- Fields stay at 16px on touch screens, whatever size they ask for, so iPhones don't zoom in on focus. `src/index.css` handles it.
- **story** scales from 40px to 68px for invitation and onboarding headlines.

## Layout

Tailwind's default spacing scale, plus **card** (24px): the inner padding of large cards and panels.

## Elevation & Depth

- Use **ctl** for buttons and toggles, **card** for resting cards, **float** for menus and raised cards, and **overlay** for dialogs and sheets. Each includes its own edge. Reserve additional rings for focus and selection.
- Set `data-surface="dark"` on ink panels. The panel casts a shadow onto the page. Inside it, elevation becomes a white ring and the inset image outline changes from black to white. Dark Mode (`data-theme="dark"`) uses the same mint primary buttons with navy text and icons.
- **material-bar** and **material-raised** are the translucent layers: the top bar, then menus and the phone action bar. Use the `material-bar` and `material-raised` classes. They turn solid when someone asks for less transparency or more contrast. Never put one on another.
- Behind a dialog, use the `scrim` class: the page dims and blurs slightly, so the dialog is the only thing in focus. A native `<dialog>` gets it by itself. Sheets and drawers only dim, because the page behind them is still useful.
- Subtract the inset from the outer radius for nested corners. A menu with an 8px inset uses 20px outside and 12px inside.
- **brand** / **brand-hover**: the primary action shadow. **brand-ring**: the 5px halo around an enabled send button.

## Shapes

- **mark** 10px: small square marks (logo tile, tooltip). **nav** / **nav-lg** 12px / 14px: sidebar rows, small then large.
- **row** 16px: the account row and other full-width pressable rows. **card** 18px: cards and list cards.
- **menu** 20px: dropdown menus. **popover** 22px: popovers and the account menu. **sheet** 24px: floating panels and preview cards.
- **dialog** 28px: dialogs and the bottom action bar. **panel** 22px: the largest panels (month view, Home's ready card).
- **action**: buttons, tags and segmented controls. A pill by default. Use `rounded-full` for circles that stay round across identities.

## Motion & Micro-interaction

- Use the shared response times in `src/lib/motion.ts`. Cards and panels use 0.40 s, small controls use 0.28 s and exits take 0.15 s. Respect reduced motion by removing travel and smooth scrolling while preserving the state change. Keep selection and focus distinct, and move a selection indicator only within its navigation group.
- Things that travel use the springs in `src/lib/motion.ts`: **move** for cards, panels and pages, **quick** for menus, tabs and messages. Neither bounces. **flick** bounces slightly and is only for the end of a real swipe. **leave** is the exit. Don't write a new spring in a component.
- Anything a hand can move follows it exactly, resists past its limit, can be caught mid-movement and keeps its speed when released. Panels use `DragAway`; Home's cards use the same helpers.
- A thing leaves the way it came. A menu grows from the button that opened it.
- CSS transitions: **ease-out** for state changes, **ease-out-soft** for releases and small nudges. 150 for hover, 200 for state. A press goes down at once: `press` for buttons, plus `press-card` for wide cards. `press` sets its own transition, so don't add a `transition-*` class beside it; that cancels the movement.
- Nothing tilts, wiggles or turns for decoration. The approval stamp is the one flourish: it sits at a slight angle, lands once and draws its check.

## Components

Tabs are a white thumb on a grey track (`Segmented`). Lists of tasks are one white group with inset dividers (`task-list`). Each row uses the same `soft` button. Reserve the `brand` button for the primary action. It switches to mint inside `data-surface="dark"`.

The reusable components are `src/components/ui/` and `src/components/bits.tsx`. Everything else in `src/components/` and `src/pages/` is product code. Each component's rules live next to it in a `.meta.ts` file.

Read the component metadata before changing a call site. Use layout classes for placement, a variant for appearance and a size for dimensions. After every edit under `src/`, run `node scripts/ds-validate.ts`. Keep any automatic decrease in `ds-baseline.json`. Never increase the baseline to silence a finding.

## Do's and Don'ts

- The validator skips files that draw the client's own content or brand, not MarkeThink's interface: `pieces.tsx` (post, newsletter and blog previews), `BrandBook.tsx` and `brand.ts` (the client's brand book) and `ideas.tsx` (other companies' logo colors).
- Old raw values in the rest of the code are listed in `ds-baseline.json`. New code uses tokens.
