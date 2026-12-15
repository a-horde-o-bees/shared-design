# Interface

## The layout follows the screen

One column on a phone, a wider column on a tablet, and on a phone turned sideways the controls sit beside the
picture.

## Appearance is Auto, Light or Dark

Auto, the default, follows the device (`prefers-color-scheme`).

## Grey, with one colour

Everything is grey except what is happening now, which takes the now colour. There are eight, in spectrum order, red
by default: the colour of an alert, and the one that stands out most. Each has a light and a dark version, the most
vivid colour of its hue at a brightness that stands out from that background, reaching a contrast of at least 3 : 1;
yellow on light stops at a gold (2.4 : 1), since a darker yellow turns mustard. A single colour picked freely cannot
suit both backgrounds, which is why the choice is from this table:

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

## One typeface for everything

The Typeface setting changes every word and number together. It is a family (Roboto, Source or Noto) and a style
(sans serif, serif or mono), nine faces: Roboto, Roboto Serif, Roboto Mono; Source Sans 3, Source Serif 4, Source Code
Pro; Noto Sans, Noto Serif, Noto Sans Mono. Roboto is the default, so an app reads like a standard Android app. All
nine are served with the app, and a browser fetches only the default and the one in use.

## Motion follows the device until the user chooses

The Motion setting starts out matching the device's reduce-motion setting (`prefers-reduced-motion`) and Full or
Reduced overrides it either way. Reduced means no zooming, sliding or blinking: a change shows at once or fades.

## Settings are in the ⋯ menu

Controls sit beside their label when there is room and drop to the next line, still against the right edge, when there
is not; controls that step through values move left and right. Reset to Defaults returns every setting to a fresh
install's and keeps what the user made. An About section at the bottom shows the version and links to the privacy
policy.

## Numbers are typed on the number pad

Dates, times and durations are typed into small labelled boxes that open the phone's number pad, never picked from a
scrolling picker. A value is taken only when its field is finished, so a half-typed value is never saved, and one
that cannot exist is refused with a message.

## A picture that carries information has a spoken summary

Screen readers get the picture's meaning in a sentence, refreshed as it changes.

## An app opens offline and shows a deploy on the next launch

A service worker saves the app on install. Opening the app asks the network first and waits up to three seconds
before answering from the saved copy, so a deploy shows on the very next launch; everything else is answered from the
saved copy and refreshed in the background. Answering the app from the saved copy first would open faster but show a
deploy only on the second launch. Only `./` is saved for the app itself, never `./index.html`, which Cloudflare
redirects, and a redirected response cannot answer a page navigation.
