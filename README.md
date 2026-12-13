# 3D knob sketcher

A single-page, three-dimensional two-knob drawing toy built with three.js (loaded from cdnjs).
Open `index.html` in a browser.

- Drag to spin the toy, right-drag or Shift-drag to move it, scroll or pinch to zoom, double-click to reset.
- Turn the knobs (or use the arrow keys) to draw; shake it by dragging back and forth quickly to erase.
- The strip printed on the frame picks one of 20 scenes, plays/pauses, sets speed (0.25×–40×), imports an image, and shakes.
- Imported grayscale or black-and-white images are drawn as one continuous line without AI:
  contrast-stretched, stippled with error-diffusion dithering, then joined with a nearest-neighbour tour improved by 2-opt.

Keyboard: Space play/pause, `[` `]` scene, `+` `-` speed, `S` shake, `O` import image.
