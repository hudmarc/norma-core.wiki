Everything is already calibrated on this machine: the files below all exist. You only need to redo the steps that match what changed (see "When to redo what" at the end).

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

```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/bin/station" && cargo run --release -- --web
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/elrobot-ik-api" && STATION_URL=ws://localhost:8889/api IK_PORT=8020 uv run elrobot-ik
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick doctor
```

**1. Motors.**
1. Open http://localhost:8889, select the arm's bus and go to the calibration page.
2. If it is already calibrated, press **Reset** first.
3. Press **Auto Calibrate**. The arm sweeps each joint to its limits, so keep it clear of obstacles.
4. Check that the 3D view follows every move and that each motor goes from 0 % to 100 % at its limits.
5. Press **Save**.
6. Restart the arm API, then check that the joint angles and tool position look right:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick arm-status
```

**2. Stereo cameras (also what depth relies on).**
1. Print the checkerboard at 100 %, glue it flat, and measure one square in mm:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick calib-board
```
2. Start the capture. Open http://localhost:8070 and move the board under the gripper cameras until 25 pairs are saved. Vary the distance, tilt and position, and include the 5–30 cm range the arm works at:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick calib-capture --fresh
```
3. Solve, replacing 25 with your measured square size. The solver also detects swapped left/right cameras and fixes them:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick calib-solve --square-mm 25
```
4. Check the depth accuracy while holding the board in view. Last time the 90th-percentile error was about 2.5 mm; it should be well under 15 mm:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick depth-check --square-mm 25
```

**3. Camera position on the gripper.**
This uses the team's ChArUco board: 9×6 squares of 28 mm, as set in `config.yaml` under `hand_eye_board`.
1. Lay the board flat on the table in front of the arm. Use the live view at http://localhost:8072 to place it; nothing moves:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick hand-eye-view
```
2. Capture. **This moves the real arm** through about 12 poses over the board and asks for 'go' before each:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick hand-eye-capture --real --fresh
```
3. Solve. Last time the spread was about 4 mm RMS, and the sideways camera offset was close to half the distance between the two cameras:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick hand-eye-solve --square-mm 28
```

**4. Gripper self-mask.**
Clear the table completely, move the arm to the view pose, then build the mask. The second command is read-only:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick arm-goto view --real
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick self-mask
```

**5. Check the whole chain.**
1. Look once, read-only, and confirm the objects land where they really are:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick observe --rerun
```
2. Run the end-to-end test. The arm should hover within 2 cm of the object each time:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick touch-test --prompt "red strawberry" --real
```

## When to redo what

- **A camera moved or was knocked:** redo steps 2, 3 and 4.
- **Motors recalibrated or a servo replaced:** redo step 1, then 3, because the reported tool position changes, then 4.
- **Only the gripper's opening changed a lot:** redo step 4. `observe` warns when the gripper is far from the opening the mask was made at.
- **Nothing physical changed:** nothing to redo. The files above stay valid.