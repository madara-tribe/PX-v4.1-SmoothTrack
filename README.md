# PX v4.1 — SmoothTrack

> **Archived.** This is an earlier version of the PX tracking system, kept as a development log.
> The current version is **[PX v4.4 — Jetson Tracker](https://github.com/madara-tribe/PX-v4.4-JetsonTracker)**.

PX v4.1 is a newer version of [v4.0 DeepTrack](https://github.com/madara-tribe/PX-v4.0-DeepTrack).
It drops the depth model. Instead, it turns the pan servo straight from the target's offset in the
image (image-based visual servoing) and fills in missed detections with a tracker,
so the camera follows a person or object more smoothly.

## What improved over v4.0

v4.1 keeps the v4.0 package layout but rebuilds the control path so tracking is smoother.

| | v4.0 DeepTrack | v4.1 SmoothTrack |
|---|---|---|
| Target → angle | YOLO + MiDaS depth, then geometry and a measured lookup table | Pixel error × FOV (`deg/px = HFOV / width`). No depth model |
| Missed detections | Servo stops or jumps | SORT-style tracker (Kalman filter + IoU) predicts the box for up to 5 frames |
| Setpoint | Image center only | Left third / center / right third |
| px2 → px3 link | One-way: angles are sent without feedback | ACK handshake: px2 waits for `/px3_ack` before the next command |
| Servo driver | Hand-written pyserial protocol (9600 baud) | Telemetrix (standard Arduino firmware + Python host library) |
| Tuning | By hand | Measured servo backlash, minimum moving angle and camera blur, then set the parameters |

## What this version achieved

- **Simpler, faster control path.** The pixel error between the bbox center and the setpoint is converted into an angle using the camera FOV (`deg/px = HFOV / width`). MiDaS depth and the hand-made lookup table from v4.0 are no longer needed.
- **Tracking through missed detections.** A lightweight SORT-style tracker (Kalman filter + IoU matching, `px2/include/sort_tracker.h`) predicts the target box when YOLO misses a frame for up to 5 frames (`AGE_GATE`), so the servo does not stop or jump.
- **Rule-of-thirds setpoint.** The target can be held at the left third, center or right third (`thirds_target_`). An off-center setpoint leaves room in the direction of motion and reduces dithering around the center.
- **Safer hardware link.** Servo commands go through Telemetrix (Arduino firmware + Python host library). px2 waits for an ACK from px3 before sending the next command, and angles are clamped to the measured servo range.
- **Measured the hardware.** GUI tools measure servo backlash and the minimum angle that moves the servo, and a camera tool checks FPS, exposure and motion blur. The results set the control parameters.
- **Recorded what worked and what did not.** About 25 control and vision techniques were tried or reviewed. See [docs/design_notes.md](docs/design_notes.md).

## Evaluation

Task: follow a person (or a clock, for desk tests) by rotating the pan servo.
Result video (development log): https://youtube.com/shorts/-i5SWubERlU

| Servo angle per frame | Change in servo angle per frame |
|---|---|
| ![servo angle](docs/images/v41_servo_angle.png) | ![rate of change](docs/images/v41_servo_rate_of_change.png) |

**What was measured.** The commanded servo angle (90° = camera facing straight ahead) for each detection
step in one run (about 165 steps), and its step-to-step change. The servo angle stands for how far the
system had to turn to keep the target at the setpoint.

**How to read it.** The angle moves continuously between about 76° and 105° as the target walks left
and right. Many steps change by
less than ±5°, and the largest steps reach about ±19°. This run was not compared side by side with
v4.0, so the graphs show v4.1's behavior only.

## System

```
camera ──▶ px2 (C++: YOLOv7-tiny + SORT + thirds setpoint) ──AbsResult──▶ hw_px3 (Python: Telemetrix) ──▶ Arduino ──▶ pan servo
                           ◀──────────────── px3_ack ─────────────────
```

| Path | Content |
|---|---|
| `SmoothTrack/px2` | Detection, SORT tracker, pixel→angle conversion, setpoint logic (C++) |
| `SmoothTrack/hw_px3` | Servo node using Telemetrix, plus calibration / backlash GUI tools |
| `SmoothTrack/px3_launch` | Launch file for px2 and px3 |
| `SmoothTrack/custom_msgs` | `AbsResult` message |
| `arduino/` | `sg5010servo.ino` (simple servo sketch). The Arduino runs the Telemetrix4Arduino firmware (see below) |
| `tools/camera_test` | Camera FPS / exposure / blur check and a servo backlash tester ([docs/camera_tools.md](docs/camera_tools.md)) |
| `docs/` | [Design notes](docs/design_notes.md), camera FOV parameters, graphs, [development log](docs/dev-log/README.md) |
| `Docker/`, `bash/` | Build and run scripts |

Hardware: USB camera (Logitech Brio 100), Arduino UNO, SG5010 servo, Ubuntu PC with ROS 2 Foxy (Docker, Ubuntu 20.04).

## Run (for reference)

```bash
cd Docker && make                         # builds the image "test"
PX_WORKSPACE=/path/to/ros2_ws ./run.sh
# inside the container
./bash/run.sh                             # ros2 launch px3_launch px3_system_launch.py ...
```

## Arduino firmware

Flash **Telemetrix4Arduino** to the Arduino UNO. Install it from the Arduino IDE Library Manager,
or get it from upstream: https://github.com/MrYsLab/Telemetrix4Arduino (GNU AGPL v3, by Alan Yorinks).
It is not included in this repository.

## PX evolution

| Version | What changed | Hardware |
|---|---|---|
| v4.0 DeepTrack | First end-to-end pipeline: YOLOv7-tiny + MiDaS depth → 1-axis servo | PC, USB camera, Arduino |
| **v4.1 SmoothTrack (this repo)** | Pixel-to-angle control (no depth model), SORT tracker, ACK handshake | PC, Logitech Brio, Arduino |
| v4.2 SeamlessTrack | 2-axis pan-tilt, servo node rewritten in C++, WATCH ↔ DETECT_TRACK state machine | PC, Logitech Brio, Arduino |
| v4.3 SensorField | PIR wake-up, day/night patterns (A/B/C), CI and simulation tests | PC, Brio or IR camera, Arduino, PIR |
| v4.4 Jetson Tracker | Runs on Jetson Orin Nano, TensorRT FP16 (about 10 ms per frame) | Jetson Orin Nano, IR camera, Arduino, PIR |

## License

MIT. See [LICENSE](LICENSE).
