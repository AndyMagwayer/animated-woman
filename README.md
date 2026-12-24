# animated-woman

## Separate successful playback from the entrance timeline

The click handler in [main.js](main.js) fades away the poster and button before calling `video.play()` through `tl.call(playVideo)`. The promise returned by `play()` is not handled. If playback is rejected, the user can lose the poster and control without seeing a video. A production version should only finalize the entrance state after playback succeeds and restore a usable retry control on rejection.
