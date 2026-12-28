# animated-woman

Source: [index.html](index.html).

## Validate the coordinate space of the custom lighting shader

In [main.js](main.js), the vertex shader assigns `v_normal = normalMatrix * normal` (view space) but assigns `v_position` from `modelMatrix` (world space). The fragment shader compares that normal with a direction derived from `u_lightPos - v_position`. If changing the camera orientation, keep the normal and light direction in the same coordinate space; test with a fixed light and a rotated camera.
