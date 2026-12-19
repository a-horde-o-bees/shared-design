# Interface

## Light and dark

Every interface works in both a light and a dark appearance.

## Settings menu

Settings live in the ⋯ menu in the upper right corner. Each control sits against the right edge of the menu, across
from its label when there is room and on the next line when there is not. Controls that step through values move left
and right, so scrolling the menu never changes a value.

A menu with any setting has Reset to Defaults, which returns every setting to its default. It changes settings only;
what the user has created stays. An About section at the bottom shows the version and links to the privacy policy.

### Appearance

Where an app lets the user choose its appearance, the control is `Appearance: [Auto, Light, Dark]`, Auto by default.
Auto follows the device (`prefers-color-scheme`).

### Accent colour

Everything is greyscale except what needs to stand out, which takes the accent colour. Where an app lets the user
choose it, the control is `Colour: [Red, Orange, Yellow, Green, Cyan, Blue, Violet, Pink]`, Red by default.

Each colour has a light and a dark version: the most vivid colour of its hue at a brightness that stands out from that
background, at a contrast of at least 3 : 1. Yellow on light stops at a gold (2.4 : 1), since a darker yellow turns
mustard. A single colour picked freely cannot suit both backgrounds, so the choice is limited to this set:

| Colour | Light | Dark |
|---|---|---|
| Red | `#FA001C` | `#FF413C` |
| Orange | `#DC6700` | `#FF7800` |
| Yellow | `#BB9700` | `#FECF00` |
| Green | `#009C00` | `#00FF00` |
| Cyan | `#0095A1` | `#00E5F7` |
| Blue | `#0072F6` | `#4390FF` |
| Violet | `#8A38FF` | `#A37AFF` |
| Pink | `#F50088` | `#FF4298` |

### Typeface

One typeface sets all text and numbers. Where an app lets the user choose it, the control is
`Typeface: Family [Roboto, Source, Noto] Style [Sans serif, Serif, Mono]`, Roboto sans serif by default, so an app
reads like a standard Android app. With the control, all nine faces ship with the app:

| Family | Sans serif | Serif | Mono |
|---|---|---|---|
| Roboto | Roboto | Roboto Serif | Roboto Mono |
| Source | Source Sans 3 | Source Serif 4 | Source Code Pro |
| Noto | Noto Sans | Noto Serif | Noto Sans Mono |

Apply the saved typeface before the first paint, or text flashes in Roboto before it switches.

### Motion

An app that animates has the control `Motion: [Auto, Full, Reduced]`, Auto by default. Auto follows the device's
reduce-motion setting (`prefers-reduced-motion`). Reduced means no zooming, sliding or blinking: a change shows at once
or fades.

## Number entry

Dates, times and durations are typed into small labelled boxes that open the phone's number pad, never picked from a
scrolling picker. A value is taken only when its field is finished, so a half-typed value is never saved, and one
that cannot exist is refused with a message.

## Screen readers

A picture that carries information has a spoken summary: screen readers get its meaning in a sentence, refreshed as it
changes.
