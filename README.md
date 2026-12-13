# Hand Gesture Magic (GestureOS)

Touchless control lab: live hand-gesture recognition in the browser using MediaPipe.

## Features
- Live hand recognition (MediaPipe Gesture Recognizer)
- Camera preview with hand landmark overlay
- Mobile interface simulator
- Local audio/video player
- Virtual computer with hand-controlled cursor and pinch-to-click
- Gesture event log
- Confidence indicator and live FPS

## Gestures
Open palm = pause · Closed fist = play · Thumbs up = confirm · Victory = switch mode / skip +10s · Pointing up = toggle cursor · Pinch = click

## Run
Camera access needs HTTPS or localhost:

    python3 -m http.server 8000

then open http://localhost:8000/hand%20gesture%20magic.html . Everything runs on-device; no camera footage is uploaded.
