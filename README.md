# animated-woman

Source: [index.html](index.html).

## Separate animation coordinates from viewport dimensions

[main.js](main.js) normalizes pointer coordinates by `window.innerWidth` and `window.innerHeight` and uses them directly for plane position and tilt. This assumes a full-window canvas. When embedding the scene in a smaller container, normalize coordinates against the canvas rectangle instead; test the center and four corners after resizing.
