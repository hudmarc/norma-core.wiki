## Where it's stored

| What | Where | Made by |
|---|---|---|
| Motors (each joint's travel range) | `software/station/bin/station/station_data/` | The Station's bus calibration page |
| Camera lenses and the two cameras' relative position | `robot-pick/calib/stereo.npz` (source photos in `calib/pairs/`) | `calib-capture` + `calib-solve` |
| Camera position on the gripper | `robot-pick/calib/hand_eye.npz` (source photos in `calib/hand_eye_samples/`) | `hand-eye-capture` + `hand-eye-solve` |
| Pixels where the cameras see the gripper's own jaws | `robot-pick/calib/self_mask.npz` | `self-mask` |

`robot-pick/` here means `software/station/examples/robot-pick/`.

- **Motors:** each motor's range is saved inside the Station's data folder, so **always start the Station from `software/station/bin/station`**. Started anywhere else, it makes a fresh data folder and the arm shows as uncalibrated. Auto Calibrate also writes some settings into the servos themselves.
- **Depth:** the depth model is pretrained and has no calibration of its own. Its accuracy depends entirely on `stereo.npz`.

## Step by step

The order matters: each step uses the ones before it.

**0. Start the Station and the arm API, then check everything is reachable.**

1. Run the auto calibration for the robot from the web api
2. Calibrate the cameras with the checkerboard:

```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick calib-capture --fresh
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick calib-solve
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick depth-check
```

Then you are ready