# 3D knob sketcher

A single-page, three-dimensional two-knob drawing toy built with three.js (loaded from cdnjs).
Open `index.html` in a browser.

- Drag to spin the toy, right-drag or Shift-drag to move it, scroll or pinch to zoom, double-click to reset.
- Turn the knobs (or use the arrow keys) to draw; shake it by dragging back and forth quickly to erase.
- The strip printed on the frame picks one of 20 scenes, plays/pauses, sets speed (0.25×–40×), imports an image, and shakes.
- Imported grayscale or black-and-white images are drawn as one continuous line without AI:
  contrast-stretched, stippled with error-diffusion dithering, then joined with a nearest-neighbour tour improved by 2-opt.

## Phone remote

Works on the web (GitHub Pages) the same way as Rubens Tube's remote:

1. Open the sketcher on the TV, or cast it. A small pill in the corner shows the remote address and a six-digit code.
2. On a phone, open `remote.html` from the same site and enter the code (or open `remote.html?code=123456`).
3. Draw mode shows just the two dials. The Scenes button switches to previous/next, play/pause, speed and shake.

The code pill hides as soon as a phone connects. `link.js` is a small port of Rubens Tube's `src/shared/link.js`:
it uses the same relays (`marktheartist-rubens-tube-relay`, falling back to `marktheartist-boxsmith-relay`),
plus a BroadcastChannel for a remote in the same browser. `?relay=wss://host/ws` on either page overrides the relay.

When the page is opened as a claude.ai artifact, it uses claude.ai's live room instead: open the link with `#remote` on the phone.

Keyboard: Space play/pause, `[` `]` scene, `+` `-` speed, `S` shake, `O` import image.

## Install it on a phone

The site is an installable web app (manifest, icons and a service worker), so it opens full screen like an app and works offline after the first visit.

- **iPhone / iPad (Safari):** Share button, then **Add to Home Screen**.
- **Android (Chrome):** menu (⋮), then **Install app** (or **Add to Home screen**).

The phone remote (`remote.html`) installs as its own app, **Sketch Remote**.
## Seen the tour? Suggest a change

This app gets better with ideas from the people who use it.

- **Suggest a change:** tap the button in the app, or [open a suggestion](https://github.com/markplaga/knob-sketcher/issues/new?template=suggestion.yml). Approved ideas get built, with your name on them.
- **Show what you made:** post it in [Show and tell](https://github.com/markplaga/knob-sketcher/discussions/categories/show-and-tell), or tag Mark's Workshop on Instagram.

### Ideas from the community

<!-- Add one line per shipped suggestion: - Feature name, suggested by @username (#issue) -->
_Yours could be first._
