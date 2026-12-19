# Image Studio

Our editor helps a school yearbook team turn raw student photos into clean, ready-to-use portraits.

## How to run it
1. Clone the repo and open the folder.
2. Make sure `opencv-python` and `numpy` are installed (`pip install opencv-python numpy`).
3. Run `python main.py`.

## Edits & preset
- Grayscale (`apply_grayscale`)
- Resize / crop (double-check exact name in the code)
- Text caption
- Brightness / contrast
- Settings you can tweak: `blur_level`, `brightness`, `contrast`
- Preset order: resize/crop -> grayscale -> caption

## Who did what
- [Raven Mina]: set up the repo/folder and started the Python file
- [Abdulaziz Dashti]: README, finishing/checking the code, running tests, demo

## Test results (will fill in after running on PC)
1. Portrait photo (preset): expecting crop, grayscale, and caption to show up. Result: pending
2. Landscape photo (all 4 edits): expecting all 4 saved in `outputs/`. Result: pending
3. Change same setting twice: expecting two different outputs. Result: pending
4. Missing image filename: expecting an error message and letting us try again. Result: pending
5. Invalid menu choice: expecting an error message and looping back to the menu. Result: pending
