# animated-woman

Source: [index.html](index.html).

## Rendering continues while the poster is visible

[main.js](main.js) calls `render()` unconditionally and schedules itself via `requestAnimationFrame`; hiding the canvas during the poster state only changes opacity. Once the missing dependencies are connected, profile idle rendering before playback and after `ended`. If optimizing, make render-loop ownership explicit so hiding the canvas does not leave unnecessary GPU work running.
