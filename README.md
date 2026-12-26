# animated-woman

Source files: [index.html](index.html).

## Keep the hidden play control out of the playback interaction

[main.js](main.js) makes the dynamically created button transparent by animating `opacity: 0`; it does not disable the button or remove it from pointer and keyboard interaction. Try activating it again while the video is playing. A future revision should make the control inactive during the entrance and playback states, then re-enable it when replay becomes available, so the timeline is not queued by repeated activation.
