# Interface

## All interfaces support Light and Dark modes

If providing a control, use the following arrangement:

Appearance: [Auto, Light, Dark]

Auto by default. 

## Everything grayscale with one accent colour when needed

If providing a control, use the following arrangement:

"Colour" [<eight colours in spectrum order>]

Red by default. Each has a light and a dark version, the most vivid colour of its hue at a brightness that stands out from that background. Target contrast is at least 3 : 1; yellow on light stops at a gold (2.4 : 1), since a darker yellow turns mustard. A single colour picked freely cannot suit both backgrounds, so the choice is limited to this set:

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

## One typeface for all text and numbers

If providing a control, use the following arrangement:

Typeface: Family: [Roboto, Source, Noto] Style: [Sans serif, Serif, Mono]

Roboto is the default, so an app reads like a standard Android app. All nine are served with the app, and a browser fetches only the default and the one in use. (does this need to fetch the default, or only the one in use?). The combination of selections correlates to one of the following:

(rearrange the fonts into a matrix of resulting font) Roboto, Roboto Serif, Roboto Mono; Source Sans 3, Source Serif 4, Source Code Pro; Noto Sans, Noto Serif, Noto Sans Mono. 

## Motion follows the device until the user chooses

If the app has animations, provide the following control: 

Motion: [Auto, Full, Reduced]

Match the device's reduce-motion setting (`prefers-reduced-motion`) by default. Reduced means no zooming, sliding or blinking: a change shows at once or fades.

## Settings are in the ⋯ menu in the upper right corner

(should the following be subsections of the settings menu? Should settings menu be moved up instead since much of this falls under it?)

Controls stay against the right-edge of their container, and sit across their label when there is room or drop to the next line, still against the right edge, when there
is not. Controls that step through values move left and right so scrolling up and down doesn't change values.

If there are any controls, the menu contains a "Reset to Defaults" control to returns every setting to factory defaults. 

An About section at the bottom shows the version and links to the privacy policy.

## Numbers are typed on the number pad

Dates, times and durations are typed into small labelled boxes that open the phone's number pad, never picked from a
scrolling picker. A value is taken only when its field is finished, so a half-typed value is never saved, and one
that cannot exist is refused with a message.

## A picture that carries information has a spoken summary

Screen readers get the picture's meaning in a sentence, refreshed as it changes.

## An app opens offline and shows a deploy on the next launch (is this actually UI?)

A service worker saves the app on install. Opening the app asks the network first and waits up to three seconds
before answering from the saved copy, so a deploy shows on the very next launch; everything else is answered from the
saved copy and refreshed in the background. Answering the app from the saved copy first would open faster but show a
deploy only on the second launch. Only `./` is saved for the app itself, never `./index.html`, which Cloudflare
redirects, and a redirected response cannot answer a page navigation.
