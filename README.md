# animated-woman

## Playback and replay flow

In [`main.js`](main.js), pressing the generated play button launches the video and fades out the button. The video’s `ended` listener fades the button in again. When adapting the prototype, test playback all the way to the end rather than assuming a successful start proves replay also works.
