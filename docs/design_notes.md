# PX v4.1 design notes

This file collects the design notes from v4.1 development. They were rewritten from several
working notes kept in [dev-log/](dev-log/README.md).

## 1. System flow

Hardware: USB camera (640×480 in early tests, 1920×1080 later), Arduino UNO, SG5010 servo, Ubuntu PC with ROS 2 Foxy (Docker, Ubuntu 20.04).

1. Start Docker and pass the camera (`/dev/video*`) and Arduino through to the container.
2. Launch px2 (vision) and px3 (hardware). `px3_ready` uses a latched (TRANSIENT_LOCAL) QoS, so px2 waits until the servo is ready.
3. Center the servo at 90°. This defines the origin.
4. Every frame:
   1. px2 captures an image and runs YOLO.
   2. It picks the target bbox, or the SORT prediction if detection failed.
   3. It computes the pixel error: `e = target_x − bbox_center_x`, where `target_x` is W/3, W/2 or 2W/3.
   4. It converts the error into an angle with the FOV and publishes it to px3.
   5. px3 sends the servo command through Telemetrix and returns an ACK.

## 2. Pixel to angle

Horizontal and vertical FOV from the diagonal FOV (aspect ratio `a = W/H`):

```
t = tan(DFOV/2),  HFOV = 2·atan(t·a/√(a²+1)),  VFOV = 2·atan(t/√(a²+1))
```

Angle of a pixel offset from the image center:

```
fx = (W/2) / tan(HFOV/2)     yaw   = atan2(dx, fx)
fy = (H/2) / tan(VFOV/2)     pitch = atan2(dy, fy)
```

v4.1 uses the small-angle form `deg_per_px = HFOV / W`. The values for the test camera are in
[camera_fov.yaml](camera_fov.yaml) (HFOV 53.1°, VFOV 40.7°, DFOV 64.0° at 640×480).

## 3. Rule-of-thirds setpoint

The setpoint can be the left third, the center or the right third of the image (or `auto` = nearest third).

- With the setpoint at the center, the error keeps crossing zero, so the servo dithers. A third gives a stable point and fewer small corrections.
- Holding a walking target on the third ahead of its motion leaves margin in front of it. The target stays away from the frame edge even when the servo lags.
- `auto` jumps to the nearest third instead of re-centering, so moves are shorter.

The thirds setpoint was later removed in v4.3 (Pattern-B) to simplify the controller.

## 4. Techniques

### Used in v4.1

| Area | Technique | Note |
|---|---|---|
| Control | Angle clamp | Keeps commands inside the servo's measured range |
| Geometry | deg/px from FOV | Converts pixel error to angle |
| Geometry | Letterbox correction | Maps padded detection coordinates back to the original image |
| Geometry | Thirds setpoint | See section 3 |
| Vision | Track-by-detection check | While tracking, re-runs detection every N frames and re-anchors on IoU / center distance |
| Vision | Preprocessing (optional) | Gamma, CLAHE on L channel, unsharp mask |
| Vision | Gap filling | One-step linear prediction + causal Gaussian moving average |
| Hardware | Telemetrix | General I/O firmware on the Arduino, `servo_write` from the host |
| Hardware | Backlash / minimum angle | Measured with a GUI tool and used in the settings |
| Hardware | Servo end-point calibration | Pulse width (µs) measured so 0–180° is mapped safely |
| ROS 2 | MultiThreadedExecutor (4 threads) | Callbacks run while waiting, avoiding deadlock |
| ROS 2 | ACK handshake | px2 waits for `/px3_ack` after each command, with a timeout |
| ROS 2 | QoS | `px3_ready` is TRANSIENT_LOCAL; others Reliable, depth 10 |

### Tried but not effective

Slew-rate limit, acceleration limit, bang-bang (three-state) control, nonlinear `tanh` step,
`atan2`-based pixel→angle mapping, intrinsic calibration and FOV re-estimation, incremental control
(`servo += step`), short-term trackers (CSRT / KCF / MOSSE) between detections, explicit state machine
(DETECT → TRACK ↔ CENTERED / LOST → SEEK).

Several of these came back later in a better form: PD control with a step limit, the WATCH / DETECT
state machine and intrinsic camera calibration (all in v4.2).

### Candidates for later

Latency compensation (predict ahead), dead band near the center, background subtraction (MOG2 / KNN),
EMA smoothing of the bbox center, RANSAC / MAP outlier rejection, encoder or IMU feedback,
lens undistortion, coast + sweep search when the target is lost, blur gate (skip updates when the
Laplacian variance is low).

The dead band was added in v4.3. Latency compensation and ID tracking are planned for v4.4.

### Not tried

Hysteresis on the center check, fixed-step switching by error size, step size by bbox area,
full PID, feature-point matching (ORB / AKAZE / SIFT).

## 5. Rule-based vs. numeric control

Two approaches were compared during v4.1:

- **Numeric (continuous).** Pixel error → angle → command. It can reach ±1–2° accuracy, but it is sensitive to detection noise and exposure changes, and the gains are hard to tune.
- **Rule-based (three states + rules).** The error becomes LEFT / CENTER / RIGHT, with hysteresis, majority vote and fixed steps. It is robust to real-world noise and easy to debug, and it handles friction, backlash and saturation well.

Conclusion for PX: first get a controller that never loses the target and never breaks, then refine
only the center region numerically (hybrid). From v4.2 on, PX uses numeric PD control with a dead band.

## 6. How commercial gimbals do it (background)

Consumer tracking gimbals run image-based visual servoing (IBVS) in a fast closed loop. The pixel
error between the subject and the chosen grid point is driven to zero every frame. A detector with
re-identification handles occlusion, and encoders / IMUs give the true gimbal angle. The main lessons
for PX were: calibrate the pixel→angle model, close the loop every frame, and measure the real
actuator angle instead of assuming command = position.
