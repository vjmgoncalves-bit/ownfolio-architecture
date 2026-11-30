# 10 · Visual identity and theme

**Status:** draft · **Issues:** [#12](https://github.com/vjmgoncalves-bit/ownfolio-app/issues/12), [#29](https://github.com/vjmgoncalves-bit/ownfolio-app/issues/29)

## Direction

OwnFolio looks like a Swiss-style ledger built from bento tiles: a cool
off-white canvas, white cards on a strict grid, crisp 1 px hairline borders
instead of shadows, and figures that line up. The tone is calm, utilitarian
and high-trust, with no glows, gradients or decoration; visual interest comes
from the data itself. Primary actions are solid obsidian, like ink on paper.
One cobalt "signal" colour is used sparingly, for links, active and selected
states, keyboard focus and the logo's top face. Gains are a muted emerald and
losses a muted crimson, each with a soft tint for pills.

The palette and design language come from a "Swiss Bento Ledger" brief the
owner supplied in #29. Only its tokens and design language apply; its
landing-page sections and copy do not. That brief is light only; the dark
theme below is derived from it with the same roles: the obsidian ink becomes
the canvas, the primary button turns light on dark, and the accents are
lifted so they keep their contrast. It replaces the earlier near-black and
mint palette from #12.

## Tokens

| Role | Light | Dark |
| :--- | :--- | :--- |
| Canvas | `#F7F8FA` | `#0F1115` |
| Surface (cards) | `#FFFFFF` | `#161A20` |
| Surface subtle (hover, chips, table headers) | `#F0F2F5` | `#1E232B` |
| Hairline (borders, dividers) | `#E2E5EC` | `#2A303A` |
| Strong border (hover, active) | `#C5CBD6` | `#424B5A` |
| Text | `#0F1115` | `#F3F5F8` |
| Secondary text | `#4A5160` | `#B4BBC8` |
| Muted text | `#666D7C` | `#8B93A5` |
| Primary (button fill) | `#0F1115` | `#F3F5F8` |
| Primary hover | `#262B36` | `#DDE1E8` |
| Text on primary | `#FFFFFF` | `#0F1115` |
| Signal (links, active, focus, logo top) | `#0052FF` | `#6B9BFF` |
| Gain | `#0C7C46` | `#4CC98A` |
| Gain tint (pill fill) | `#E8F6EF` | `#10291D` |
| Loss, errors | `#C33939` | `#FF7B7B` |
| Loss tint (pill fill) | `#FBECEC` | `#341A1D` |
| Amber, warnings and "Example" badges | `#935F10` | `#FFC67A` |
| Amber container (warning notices) | `#FFF1DC` | `#3A2F1E` |
| Text on amber container | `#5A3A08` | `#FFE2B8` |

Three light values are a small step darker than in the brief so small text
passes `UI-008` on every surface it sits on: muted text (brief `#7A8294`,
3.4 to 3.9:1), gain (brief `#0D8A4E`, 3.9 to 4.4:1) and loss (brief
`#C93B3B`, 4.4 to 4.5:1). The brief has no warning colour, so amber is kept
from the earlier palette, a step darker in light (was `#9A6411`) so it also
passes on the subtle surface.

Type: Inter only (400, 600, 700), bundled under the SIL Open Font License
1.1. Headings use weight 600 with tight tracking (-0.03 em at display sizes,
-0.025 em for section headings, -0.01 em for card titles); body text is 15 px
with 1.55 line height; micro-labels are 11 px, weight 600, tracked
+0.08 em. Figures use Inter's tabular figures.

Spacing steps are 4, 8, 12, 16, 24, 32 and 48, and the gap between cards is
16. Radii are 4 for buttons, inputs, badges and chips and 8 for cards; nothing
is pill-shaped. Elevation is zero everywhere. Fixed sizes: list icons 20,
small icons 16, and asset tag wells at least 36 square. Keyboard focus is a
2 px signal-colour ring, and a focused text field has a 2 px signal border.
Chart lines are 1.5 px strokes in the signal colour with at most a 6 % area
fill, and chart animations, if any, last 250 ms or less.

## Rules

- **UI-001** Screens take colours, text styles, spacing and radii from the
  app theme (`ThemeData` and its OwnFolio extension). Hex values appear only
  in the token definitions.
- **UI-002** The app has a light and a dark theme with the same roles, and
  follows the device setting.
- **UI-003** Fonts are bundled with the app. The app never downloads fonts or
  any other asset at runtime (`CORE-001`); web builds use
  `--no-web-resources-cdn` so CanvasKit and fallback fonts are served locally.
  The one exception is a bank's logo, which comes with the bank directory
  search and is then kept in the ledger (`ACCT-048`, ADR 0009).
- **UI-004** A gain or loss is never shown by colour alone: it also carries a
  sign and an up or down arrow.
- **UI-005** Monetary amounts use tabular figures, are right-aligned in lists
  and tables, and show the currency.
- **UI-006** Sample figures shown before the user has data are labelled
  "Example" and are hidden from screen readers behind a single description,
  so they cannot be mistaken for the user's own numbers. Their words are in
  the chosen language and their figures follow the formatting locale
  (`L10N-021`).
- **UI-007** The start screen shows the OwnFolio logo, a one-line promise, the
  two ways in ("Create a new ledger", "Open ledger folder") and where the data
  is stored, stated truthfully for the current build. On phone it is one column; at 840 logical pixels and wider it
  uses two columns, with an example of the home screen on the right.
- **UI-008** Body text meets a contrast ratio of at least 4.5:1 against its
  background in both themes, and every tap target is at least 48 by 48
  logical pixels.

- **UI-009** Cards, sections, inputs and table rows are separated by 1 px
  hairline borders, not shadows: every surface has zero elevation. An
  interactive card or row shows hover and selection by changing its border to
  the strong border colour, not by lifting.
- **UI-010** The signal colour is reserved for links, active and selected
  states, keyboard focus, chart lines and the logo. Primary actions use the
  primary (obsidian) fill; gains, losses and warnings keep their own colours.

- **UI-011** Every platform's app icon is the OwnFolio logo (`UI-007`) on a
  plain canvas-coloured square in the light theme's canvas colour, with no
  text, gradient, shadow or extra decoration. Each platform gets its own
  required sizes and shapes (Android adaptive icon with a separate
  foreground and background, iOS and macOS masks, Windows and Linux icons,
  the web favicon), made from one source drawing, and the logo keeps a
  margin so no platform mask cuts it.
- **UI-012** The splash (launch) screen shows only the logo, centred, on the
  canvas colour of the theme the device is in (`UI-002`), and lasts no longer
  than the app takes to start: it never adds a delay, a progress bar or
  text. Platforms without a theme-aware launch screen use the light theme.

## Open questions

- Platform app icons and the splash screen: decided by the owner,
  2026-11-30 (release 0.1.0 question 7), from the existing logo
  (`UI-011`, `UI-012`).
