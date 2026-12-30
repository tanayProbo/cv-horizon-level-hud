# CV Horizon Level HUD

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **Aviation-style artificial horizon roll detector built with Hough line geometry.**

Category: **Computational Photography & Geometry**

## Features

- Detects dominant near-horizontal edges via Canny + HoughLinesP
- Renders a crisp fighter-jet style center reticle and pitch ladder
- Smoothed roll-angle readout in degrees

## Installation

```bash
git clone https://github.com/tanayProbo/cv-horizon-level-hud.git
cd cv-horizon-level-hud
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- Point at any horizon or architectural line
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
