# animated-woman

## Identify a video-loading failure behind the poster

The initial `.lady` image in [index.html](index.html) and MP4 assigned by [main.js](main.js) are separate requests. If the poster shows but the animation does not start, confirm the MP4 itself loads before editing the opacity timeline. A working image request does not establish that the video is available.
