# Proactive Software Monitoring Assistant System (PCMAS)

A driver monitoring system that combines computer-vision lane detection with an ESP32-based in-vehicle unit for pulse (heart-rate) monitoring, GPS location tracking, LCD status display, and GSM/SMS alerts.

## What the system does

- **Lane detection (computer vision):** Processes road video frames with OpenCV — grayscale conversion, Canny edge detection, a region-of-interest mask, and Hough line detection — to highlight lane lines. A vendored YOLOv5 setup is included for object detection on the processed video.
- **Behaviour / health monitoring:** An ESP32 reads a pulse sensor and tracks the driver's beats per minute (BPM), shown on a 20×4 I2C LCD.
- **GPS output:** A GPS module (TinyGPSPlus) provides latitude/longitude and date/time, displayed on the LCD.
- **GSM output / SMS alert:** A SIM800L GSM module sends an SMS containing pulse rate, GPS coordinates, date/time (converted to IST), and a Google Maps link when the alert button is pressed.

## Repository structure

```text
.
├── Main MC Codes/
│   ├── esp23-main/
│   │   └── esp23-main.ino            # ESP32 firmware: pulse sensor, GPS, LCD, SIM800L SMS
│   └── Real-Time-Lane-Detection-main/
│       └── Real-Time-Lane-Detection-main/
│           ├── lane.py               # OpenCV lane-line detection
│           ├── README.md             # Original lane-detection project readme
│           ├── LICENSE               # MIT License (third-party)
│           └── yolov5/               # Vendored YOLOv5 (incl. yolov5s.pt weights)
├── Prototype image/                  # Prototype and output screenshots
├── Report/
│   └── Final Report.pdf              # Project report
└── PPT.pptx                          # Project presentation
```

## Tech stack

- **ESP32** (Arduino sketch) with TinyGPSPlus, PulseSensorPlayground, and LiquidCrystal_I2C libraries
- **SIM800L** GSM module (AT commands, SMS in text mode)
- **GPS module** over UART (9600 baud)
- **Pulse sensor** on GPIO 35, alert button on GPIO 2
- **Python 3**, OpenCV, NumPy
- **YOLOv5 / PyTorch** for object detection (vendored, with `yolov5s.pt` weights)

## How to run

### Lane detection

Requirements: Python 3 with pip, OpenCV, NumPy, and PyTorch (see `Main MC Codes/Real-Time-Lane-Detection-main/Real-Time-Lane-Detection-main/yolov5/requirements.txt`). CUDA is recommended for GPU processing.

```bash
cd "Main MC Codes/Real-Time-Lane-Detection-main/Real-Time-Lane-Detection-main"
pip install -r yolov5/requirements.txt
python3 lane.py & python3 yolov5/detect.py --source ./lines.avi --view-img
```

Notes:

- `lane.py` reads `./video.m4v` by default and writes the lane-highlighted video to `./lines.avi`. Change the input path in `lane.py` to use your own road video (no sample video is included in this repo).
- The region-of-interest polygon in `lane.py` is tuned to a specific camera view; adjust the vertices for your footage.
- Press `q` to stop.

### ESP32 unit

1. Open `Main MC Codes/esp23-main/esp23-main.ino` in the Arduino IDE with ESP32 board support installed.
2. Install the libraries: TinyGPSPlus, PulseSensorPlayground, LiquidCrystal_I2C.
3. Wiring used by the sketch:
   - GPS: RX GPIO 16, TX GPIO 17
   - SIM800L: TX GPIO 18, RX GPIO 19
   - Alert button: GPIO 2
   - Pulse sensor: GPIO 35
   - LCD: I2C address `0x27`, 20×4
4. Replace `YOUR_PHONE_NUMBER` in the sketch with the number that should receive SMS alerts.
5. Upload to the ESP32 and open the serial monitor at 115200 baud.

## Prototype images

| Prototype | Behaviour monitoring |
| --- | --- |
| ![PCMAS prototype](Prototype%20image/PCMAS1.jpg) | ![Behaviour monitoring](Prototype%20image/Behaviour%20monitoring.png) |

| GPS output | GSM output |
| --- | --- |
| ![GPS output](Prototype%20image/GPS%20output.png) | ![GSM output](Prototype%20image/Gsm%20output.jpg) |

More photos and screenshots are in the [`Prototype image/`](Prototype%20image/) folder.

## Report and presentation

- [Final Report (PDF)](Report/Final%20Report.pdf)
- [Presentation (PPTX)](PPT.pptx)

## Third-party components

- Real-Time Lane Detection code and YOLOv5 are included as vendored third-party projects; see their bundled `LICENSE` files (`Main MC Codes/Real-Time-Lane-Detection-main/Real-Time-Lane-Detection-main/LICENSE` and `.../yolov5/LICENSE`). YOLOv5 is by Ultralytics: https://github.com/ultralytics/yolov5

## TODO

- TODO: Add a sample road video (or a download link) for `lane.py`.
- TODO: Document the exact ESP32 board model, GPS module model, and power supply used.
- TODO: Add wiring diagram / circuit schematic.
- TODO: Confirm how the lane-detection output and the ESP32 unit are integrated (if at all) in the final system.
