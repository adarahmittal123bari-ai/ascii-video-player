# Real-Time Video-to-ASCII Renderer (CMD + Web)

Play any `.mp4` video or live webcam feed as smooth, full-color ASCII art inside Windows CMD (Python + OpenCV) or directly in your browser (HTML5 Canvas).

## Live Web Demo
Try it with your own video or webcam: [Live Demo on Netlify](https://legendary-empanada-739bfc.netlify.app/)

## Features
- **Python CLI (`ascii_video.py`):** Vectorized NumPy luminance mapping, 24-bit TrueColor ANSI rendering, zero-flicker `\033[H` cursor reset, and live webcam mode.
- **Browser CMD Player (`index.html`):** Real-time HTML5 Canvas ASCII rendering with Color, Matrix Green, Classic B&W, HD character ramp, audio playback, and webcam support.

## Run Locally (Python CMD)
```bash
pip install opencv-python
python ascii_video.py video.mp4 --color --hd --loop
python ascii_video.py webcam --color
