# react-birdie

A web version of [swift-birdie](https://github.com/claytonsulby/swift-birdie), made with React (Create React App). Hold the record button to record from the microphone with `MediaRecorder`, and the bird squawks it back at 1.5x speed through the Web Audio API. The bird image changes between idle, listening, squawking and sleepy (when the mic is blocked).

Active: 2024 to 2026.

## What's here

| Path | What it is |
| --- | --- |
| `src/App.js` | Recording, playback and the bird image states |
| `src/helper/RecordButton.js`, `LoadingScreen.js` | Record button and loading screen |
| `src/helper/logging/cloudLogger.js` | Google Cloud Logging sample code, not wired in (the call in `App.js` is commented out) |
| `src/resources/images/` | Bird images for each state |

To run it:

```
npm install
npm start
```

`npm run build` makes a production build and `npm test` runs the tests.

## Status

Archived in December 2026 in a repo cleanup.
