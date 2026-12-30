# animated-woman

Source: [index.html](index.html).

## Size the WebGL drawing buffer independently of the CSS viewport

[main.js](main.js) sets the renderer to the window dimensions and updates them on resize but never calls `setPixelRatio`. In a future high-density display variant, cap pixel ratio to balance sharpness against GPU load; compare the canvas drawing buffer dimensions with its CSS dimensions rather than changing the camera's field of view.
