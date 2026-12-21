# animated-woman

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Separate the pointer effect from the lighting shader

In [main.js](main.js), the mouse handler translates and tilts the video plane; it does not move the light. The fragment shader instead uses `u_lightPos` from `ShaderMaterial`. For a new lighting preset, adjust that uniform; moving the separately created `THREE.PointLight` does not change this shader’s calculation.
