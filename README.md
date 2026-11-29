# Active Vision for Real-Time Drone Tracking

**A camera on a motorised head that finds a flying drone and keeps it centred in the image, in real time, on an embedded computer.**

Master's thesis in Artificial Intelligence & Cybersecurity (double degree, University of Udine and University of Klagenfurt).

<!-- Hero media: a short GIF or video of the head following a drone.
     Video: drag an .mp4 into the README editor on GitHub and paste the generated link here. -->
<p align="center">
  <img src="media/tracking_demo.gif" alt="The head following a drone in flight" width="720">
</p>

📄 **[Read the full thesis (PDF)](thesis/Mattarelli_MSc_Thesis.pdf)**

---

## What it does

A small drone in the sky is hard to follow: it is only a few pixels wide, it moves fast, and the detector sometimes misses it. This project builds a complete closed-loop tracker that:

- **detects** the drone in the video with a neural network (YOLO26n),
- **predicts** where it will be with a Kalman filter, also when the detector misses it,
- **turns the camera** to keep it centred, by commanding a pan–tilt head over Bluetooth,
- **zooms digitally** on the drone so that it can still be tracked at long range.

It is built entirely from off-the-shelf parts. The filmmaking head has no public interface, so its Bluetooth protocol was **reverse-engineered** to control it from code.

<!-- Photo of the whole setup on the tripod -->
<p align="center">
  <img src="media/setup.jpg" alt="The tracking station: camera on the Edelkrone head, Jetson and capture device" width="600">
</p>

## Hardware

| Part | Role |
|---|---|
| GoPro HERO7 Black | Camera (1920×1080, 50 fps) |
| Elgato Cam Link 4K | Brings the camera's HDMI video into the computer over USB |
| NVIDIA Jetson Orin Nano | Runs the whole loop: detection, filtering, control |
| Edelkrone HeadPLUS PRO v3 | Motorised pan–tilt head, commanded over Bluetooth Low Energy |

## How it works

```
camera ──► Jetson: detect ─► predict ─► control ──► head turns the camera
   ▲                                                        │
   └────────────────────────────────────────────────────────┘
```

1. **Detection.** YOLO26n, accelerated with TensorRT, looks for the drone in each frame.
2. **Digital zoom.** The detector only looks at a crop around the drone, so a distant drone appears large enough to be detected, at the cost of a single inference per frame.
3. **Prediction.** A Kalman filter estimates where the drone is and how fast it moves. During short detection gaps it keeps the track alive by predicting the drone's position.
4. **Control.** A controller turns the head at a speed proportional to the drone's distance from the image centre, about 20 times per second.

The key idea of the thesis is that **every parameter is derived or measured instead of tuned by trial and error**: the filter's noise model comes from the drone's physical limits and from a calibration of the detector, and the controller's gain from the measured delay of the loop. This makes the tracker's behaviour predictable, and its errors explainable.

## Results

The system was tested in **14 outdoor flights** with two DJI drones of different size (Mini 4K and Matrice 4T), at 5 to 20 m, in seven manoeuvres from slow circles to fast, evasive flights.

- **Fast:** the loop reacts about 60 ms after a frame arrives (about 100 ms including Bluetooth) and runs at 20 Hz on the Jetson.
- **Long range:** with the digital zoom, a 29 cm drone stays tracked at about 20 m.
- **Robust:** at least 91% of the detection gaps were bridged by the filter's prediction.
- **Predictable:** the pointing error (2–19°) follows a simple model of the controller, confirmed in flight.

<!-- Gallery: frames from the flights (e.g. close vs far drone, zoom crop, missed detection) -->
| | |
|:---:|:---:|
| ![Tracking at 5 m](media/tracking_5m.jpg) | ![Tracking at 20 m with the digital zoom](media/tracking_20m.jpg) |
| Close range | Long range, with the digital zoom |

## Reverse-engineered head API

The Edelkrone head can normally be driven only from its smartphone app. By analysing the app and the Bluetooth messages it sends, the command that sets the pan and tilt speeds was decoded and re-implemented in a small **Python API**: find the head, connect, and send speeds from any computer.

<!-- Optional: short video of the head driven from a Python script -->

## More

- 📄 [Full thesis](thesis/Mattarelli_MSc_Thesis.pdf): methodology, experiments and results in detail
- 📝 [Two-page summary: the tracking loop](reports/report_tracking_loop.pdf)
- 📝 [Two-page summary: reverse engineering the head](reports/report_reverse_engineering.pdf)

## Author

**Denis Mattarelli**
Supervisors: Prof. Gian Luca Foresti (University of Udine), Prof. Stephan Michael Weiss (University of Klagenfurt) · Co-supervisor: Prof. Ivan Scagnetto

<!-- Contact: LinkedIn / email / website -->
