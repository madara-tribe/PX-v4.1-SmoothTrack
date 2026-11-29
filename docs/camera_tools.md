# Camera and servo test tools

Tools in `tools/camera_test/`. Run them on the host, outside ROS.

## camera_fps_exposure.py — FPS, exposure and blur

Opens a USB camera at a given resolution and FPS and overlays the measured FPS and two blur
scores (Laplacian variance, Tenengrad). You can switch exposure presets and auto-exposure while it runs.

```bash
python3 camera_fps_exposure.py --dev 2 --w 960 --h 540 --fps 60 --exposures "0.008333,0.004,0.002"
# Space: next exposure preset   1/2/3: jump to a preset   A: auto-exposure on/off   Q: quit
```

How to read the result:

- **FPS.** Aim for 40 fps or more (60 is better). Below 40, latency becomes noticeable.
- **Blur ratio.** The baseline is the median of the top 20% of recent blur scores. A warning appears when the current score falls below 0.3× the baseline. If it drops often while panning, the exposure is too long. Switch to 1/250–1/500 s.
- This tool only reduces camera-side latency (exposure + driver + FPS). Measure end-to-end latency (image → angle → serial) from px2 / px3 timestamps.

## gui_backlash_test.py — servo backlash and minimum step

Sends angle commands to the Arduino (default `/dev/ttyACM0`, 115200 bps) and runs a
center → +step → center → −step cycle. Use it to feel static friction, the internal dead band and backlash.

```bash
python3 gui_backlash_test.py      # edit ARDUINO_PORT / INTEGER_PROTOCOL / INVERT_ANGLE at the top
```

- Try Step = 0.5°, Dwell = 400 ms. If 0.5° does not move the servo but 1.0° does, the minimum step is between the two.
- Overshoot or chatter points to backlash. Use the result to set the dead band and min / max step in px2.

A copy configured for the 360° servo (integer protocol, range 0–360) is in `SmoothTrack/hw_px3/hw_px3/gui_backlash_test.py`.
