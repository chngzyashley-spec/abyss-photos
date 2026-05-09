# Black Abyss Photo Gallery

A 3D web application where photos float in a black abyss, controllable by hand gestures.

## Features
- **3D Environment**: Powered by Three.js.
- **Hand Gesture Controls**: Powered by MediaPipe.
  - **Fist**: Pan around the environment.
  - **Point Up**: Zoom In.
  - **Point Down**: Zoom Out.
- **Photo Persistence**: Photos and their positions are saved locally in your browser using IndexedDB.
- **Interaction**: Click photos to move or delete them.
- **Webcam Overlay**: Small preview in the bottom-left corner.

## How to use
1. Open `index.html` in a web browser.
2. Grant camera permissions.
3. Click "Upload Photos" to add images to the abyss.
4. Use hand gestures to navigate.
5. Click a photo to see options (Move/Delete).
