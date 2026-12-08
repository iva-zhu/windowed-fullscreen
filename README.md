# Video Windowed Fullscreen (macOS)

A userscript for Chromium browsers on macOS: on YouTube, videos go full screen **in the
Space you are already in** — no native macOS fullscreen, no new Space, no animation.

![YouTube with the script](screenshot.jpg)

Works in Chrome, Brave, Edge, Vivaldi, Opera, Helium, Ardia, Arc — any Chromium browser that
runs userscripts (Tampermonkey / Violentmonkey), or the built-in userscripts in Ardia.

## The problem

On macOS, Firefox has a pref for this:

```
full-screen-api.macos-native-full-screen = false
```

Chromium has no equivalent — not a flag, not a pref, not a fork option. Every fullscreen
request goes to AppKit (`toggleFullScreen()`), so the video is moved to its own Space, the
screen animates, and coming back costs another animation. The Chrome team calls it
intentional (the "immersive" toolbar behaviour); Brave closed the same request as
"follow Chromium".

## What the script does

Whichever element asks for fullscreen, the script answers the call itself instead of letting
it reach AppKit:

- the element is pinned over the window (`position: fixed`, `inset: 0`, `z-index` on top,
  black background), page scroll locked;
- a `resize` is dispatched so the player recomputes its video geometry for the new box;
- a second request for the same element, `document.exitFullscreen()`, or `Esc` puts
  everything back.

`document.fullscreenElement` stays `null` and no Space is created.

Scope: **YouTube only** (`youtube.com`, `www.youtube.com`, `m.youtube.com`). The trick depends
on the page's own stacking and layout — YouTube's player cooperates, most other sites don't,
and pinning their elements over the window breaks them. Everything else keeps the real macOS
fullscreen.

Which requests are hijacked on YouTube:

| Request | Result |
| --- | --- |
| anything containing a `<video>`, or the `<video>` itself | windowed fullscreen |
| `<html>`/`<body>` (YouTube asks with these) | windowed, pinned to the player |
| anything with **Shift** held | real macOS fullscreen |
| any site other than YouTube | real macOS fullscreen, untouched |

On YouTube the masthead and the "below the player" column (title, channel, buttons) are
hidden while expanded, because they live in higher stacking contexts and would paint over the
pinned player. Real fullscreen hides them too.

## Install

**Tampermonkey / Violentmonkey** — install the extension, then open
**[install the script](https://raw.githubusercontent.com/iva-zhu/windowed-fullscreen/main/windowed-fullscreen.user.js)**
and confirm.

**Ardia** (built-in userscripts, no extension):

```sh
git clone https://github.com/iva-zhu/windowed-fullscreen
ardia scripts install windowed-fullscreen/windowed-fullscreen.user.js
```

**Anything else** that reads a `// ==UserScript==` block.

## Use

- YouTube: double-click the video or the `⛶` button; `Esc` or another double-click collapses.
- Any other player on any other site: its own fullscreen button / `f` key / double-click —
  that is native macOS fullscreen, the script does not touch it.
- Need the real macOS fullscreen on YouTube (a second display)? Hold **Shift** and hit the
  same button, or disable the script for that site.

## Notes

- **It fills the browser window, not the physical screen.** That is the trade-off: the page
  cannot move or resize the window, and doing that through AppKit is exactly what creates a
  Space. So make the window cover the screen *without* native fullscreen first — with
  [AeroSpace](https://github.com/nikitabobko/AeroSpace), for example:
  `fullscreen --no-outer-gaps` (or bind it: `cmd-ctrl-alt-f = 'fullscreen --no-outer-gaps'`).
  Any tiling WM with an emulated fullscreen works.
- Black bars are normal: a 16:9 video in a non-16:9 window is letterboxed exactly as it
  would be in native fullscreen.
- A few players only relayout on `fullscreenchange` instead of on `resize`; those may keep
  their pre-fullscreen video size inside the expanded box. YouTube's player is fine — others
  are out of scope anyway.
- Single-letter keys (`f`, etc.) belong to Vimium-like extensions when they are installed.

## Known-good

| Browser | Version | OS |
| --- | --- | --- |
| Ardia | 0.2.45 (Chromium 1xx) | macOS 26 |
| Tampermonkey | 5.x | — |

Tested player: the YouTube watch page (also embeds-free YouTube Shorts and `m.youtube.com`).

## License

MIT — see [LICENSE](LICENSE).
