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
| Gesture | Action |
|---|---|
| Open palm | Pause / stop |
| Closed fist | Play / resume |
| Thumbs up | Confirm / select |
| Victory | Switch mode / skip +10s |
| Pointing up | Toggle virtual cursor |
| Pinch (thumb + index) | Click in the virtual desktop |

## Run on a PC (Command Prompt)
The camera only works on `localhost` or HTTPS, so do not just double-click the file. Start a small local server instead. You need an internet connection (the MediaPipe library and model load from a CDN) and a webcam.

1. Install Python from https://www.python.org/downloads/ (tick "Add Python to PATH").
2. Download this repo (green **Code** button, then **Download ZIP**) and unzip it.
3. Open Command Prompt in that folder. For example:

       cd C:\Users\YourName\Downloads\hand-gesture-magic-main

4. Start the server:

       python -m http.server 8000

5. Open Chrome or Edge and go to:

       http://localhost:8000/hand%20gesture%20magic.html

6. Click **Start camera**, allow camera access, and show one hand.
7. Press `Ctrl + C` in Command Prompt to stop the server.

If `python` is not found, try `py -m http.server 8000`. Prefer Node? Run `npx serve .` instead.

## Run on a phone (Android)
Camera access needs HTTPS or localhost. Two ways:

**A. Termux (runs fully on the phone)**
1. Install Termux from F-Droid.
2. In Termux run:

       pkg update && pkg install git python -y
       git clone https://github.com/DAKSHAYKUMAR-0803/hand-gesture-magic
       cd hand-gesture-magic
       python -m http.server 8000

   (The repo is private by default, so make it public first or log in to GitHub when asked.)
3. Open Chrome on the phone and go to `http://localhost:8000/hand%20gesture%20magic.html`.
4. Tap **Start camera** and allow the camera.

**B. GitHub Pages (any phone, any PC)**
1. Make the repo public, then open Settings, then Pages, and deploy from the `main` branch.
2. Open `https://DAKSHAYKUMAR-0803.github.io/hand-gesture-magic/hand%20gesture%20magic.html` on your phone.

## Privacy
Camera frames are processed in your browser. Nothing is uploaded or saved.

## Notes
This is an experimental web prototype. A browser cannot control Android system navigation or other apps; gestures act only inside this page.
