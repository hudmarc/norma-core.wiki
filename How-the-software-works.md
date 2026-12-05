<!-- obsidian --><p>Here's the picture of the robot-pick work on this branch, followed by every capability and how to use it.</p>
<h2 data-heading="Architecture">Architecture</h2>
<pre><code> you / a script / Claude
        │
        ├─ robot-pick &#x3C;command>        CLI (app/cli.py, app/scene.py)
        ├─ robot-pick serve            HTTP API, 127.0.0.1:8030 (app/api.py)
        └─ robot-pick agent "..."      Claude tool-use loop (agent/agent.py)
                 │
        RobotTools (agent/tools.py): describe_scene · find_objects · refresh_view
                 │                   plan_grasp · execute · put_down
                 │
   ┌─────────────┼───────────────────────────┬──────────────────────────────┐
 Perception                            Object memory                 Planning + motion
 perception/                           memory/db.py                  planning/grasp.py
  camera.py      stereo pair            SQLite data/objects.db        jaw turn, opening,
  stereo_calib   rectify (calib/)       present / remembered / gone   grasp height, holding check
  stereo_depth   CREStereo depth                                      arm/safety.py  SafeArm
  hand_eye       camera on the wrist                                  arm/driver.py  RealArm | SimArm
  detect/        DINO | YOLO-World | colour                                │
  objects.py     box + depth → 3D object                     HTTP :8020 elrobot-ik (IK, moves)
                                                                           │
                                                             WebSocket :8889 station → servos
</code></pre>
<p><strong>How one observation works:</strong></p>
<ol>
<li>Grab a frame from both cameras and straighten (rectify) the two images using the stereo calibration.</li>
<li>Compute depth with CREStereo.</li>
<li>Run the detector on the left and the right image.</li>
<li>Turn each detection box into a 3D object in the arm's base frame. That uses the depth, the arm's current pose, and the hand-eye calibration (where the camera sits on the wrist). The gripper's own jaws are masked out, and the table height is measured locally around each object.</li>
<li>Merge what the two cameras saw, so each physical thing becomes one object.</li>
<li>Record the objects in the object memory, and save a labelled frame.</li>
</ol>
<p><strong>How a pick works:</strong></p>
<ol>
<li>Observe and choose the object.</li>
<li>Move above it and look again from close up.</li>
<li>Plan the grasp: jaws turned to close across the object's narrow side, opened to its width + 1.5 cm.</li>
<li>Open, go down, close, lift.</li>
<li>Check how far apart the jaws stopped: closed fully means nothing was caught.</li>
</ol>
<p><strong>Safety:</strong> every move goes through <code>SafeArm</code>, which checks joint limits, the table plane and the workspace before anything runs. Motion is simulated in a digital twin unless you pass <code>--real</code>, and every real move also asks you to type <code>go</code>.</p>
<p><strong>Changes to the shared <code>elrobot-ik</code> service:</strong> a starting guess for the IK solver (<code>seed_rad</code>, plus "nearest" solutions) and a <code>hold</code> route used as the emergency stop.</p>
<h2 data-heading="What Rerun does">What Rerun does</h2>
<p>Rerun is a 3D viewer for debugging; the robot runs fine without it. It shows, in the arm's base frame:</p>
<ul>
<li>the arm's digital twin (its 3D model, posed from the real joint readings)</li>
<li>stereo point clouds</li>
<li>detected objects with their 3D boxes</li>
<li>the table grid and the reach arcs</li>
</ul>
<p>It opens with <code>viz-hello</code>, <code>depth-live</code>, <code>arm-twin</code>, and with <code>--rerun</code> on <code>observe</code>, <code>touch-test</code> and <code>pick</code>. It is the quickest way to tell whether a problem is calibration, depth or detection.</p>
<h2 data-heading="Why there is an SQLite database">Why there is an SQLite database</h2>
<p>The object memory has to outlive a single command:</p>
<ul>
<li><strong>It's shared:</strong> <code>observe</code> and <code>pick</code> run as separate processes, and the API and agent read the same memory.</li>
<li><strong>It tracks time:</strong> an object is "present" when seen in the latest look, "remembered" when it wasn't seen but was out of view or hidden, and "gone" when the camera looked where it was and it wasn't there. The agent needs this to say "it's gone" or "let me look again".</li>
<li><strong>It keeps a debugging trail:</strong> every observation is logged with the camera pose it was taken from.</li>
</ul>
<p>SQLite is built into Python, so this is a single file (<code>data/objects.db</code>) with no server to run. <code>objects --clear</code> resets it.</p>
<h2 data-heading="Capabilities and how to use them">Capabilities and how to use them</h2>
<p>Run every command from the robot-pick folder. In each command:</p>
<ul>
<li><code>--real</code> moves the physical arm; without it, motion happens only in the twin.</li>
<li><code>--backend yolo_world|grounding_dino|colour</code> picks the detector for that run (the default is in <code>config.yaml</code>).</li>
</ul>
<p><strong>Setup and diagnostics</strong></p>

command | use
-- | --
doctor | read-only check that the station, arm API, cameras and torch are working
viz-hello | opens Rerun with the base frame, table and reach arcs


<p>The full tool reference is in <a href="docs/TOOLS.md" data-href="docs/TOOLS.md" class="internal-link">docs/TOOLS.md</a>.</p>
<p><strong>A typical session:</strong></p>
<pre><code>cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick arm-goto ready view --real
</code></pre>
<pre><code>cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick observe --backend yolo_world --prompt "red ball"
</code></pre>
<pre><code>cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick pick "red ball" --backend yolo_world --real
</code></pre>
<p><strong>Not done or not verified yet:</strong></p>
<ul>
<li>the full 5-trial touch test</li>
<li>a real pick success rate (P5); until it passes there is no <code>--auto</code>, so every move needs <code>go</code></li>
<li>a test of the emergency stop on the real arm</li>
<li>the agent against the real Claude API</li>
<li>obstacle-aware planning (RRT); cut per the plan, so the arm uses lift-over moves instead</li>
</ul>
<p>If you want this as a page to share with the team, I can publish it.</p>Here's the picture of the robot-pick work on this branch, followed by every capability and how to use it.

## Architecture

```
 you / a script / Claude
        │
        ├─ robot-pick <command>        CLI (app/cli.py, app/scene.py)
        ├─ robot-pick serve            HTTP API, 127.0.0.1:8030 (app/api.py)
        └─ robot-pick agent "..."      Claude tool-use loop (agent/agent.py)
                 │
        RobotTools (agent/tools.py): describe_scene · find_objects · refresh_view
                 │                   plan_grasp · execute · put_down
                 │
   ┌─────────────┼───────────────────────────┬──────────────────────────────┐
 Perception                            Object memory                 Planning + motion
 perception/                           memory/db.py                  planning/grasp.py
  camera.py      stereo pair            SQLite data/objects.db        jaw turn, opening,
  stereo_calib   rectify (calib/)       present / remembered / gone   grasp height, holding check
  stereo_depth   CREStereo depth                                      arm/safety.py  SafeArm
  hand_eye       camera on the wrist                                  arm/driver.py  RealArm | SimArm
  detect/        DINO | YOLO-World | colour                                │
  objects.py     box + depth → 3D object                     HTTP :8020 elrobot-ik (IK, moves)
                                                                           │
                                                             WebSocket :8889 station → servos
```

**How one observation works:**
1. Grab a frame from both cameras and straighten (rectify) the two images using the stereo calibration.
2. Compute depth with CREStereo.
3. Run the detector on the left and the right image.
4. Turn each detection box into a 3D object in the arm's base frame. That uses the depth, the arm's current pose, and the hand-eye calibration (where the camera sits on the wrist). The gripper's own jaws are masked out, and the table height is measured locally around each object.
5. Merge what the two cameras saw, so each physical thing becomes one object.
6. Record the objects in the object memory, and save a labelled frame.

**How a pick works:**
1. Observe and choose the object.
2. Move above it and look again from close up.
3. Plan the grasp: jaws turned to close across the object's narrow side, opened to its width + 1.5 cm.
4. Open, go down, close, lift.
5. Check how far apart the jaws stopped: closed fully means nothing was caught.

**Safety:** every move goes through `SafeArm`, which checks joint limits, the table plane and the workspace before anything runs. Motion is simulated in a digital twin unless you pass `--real`, and every real move also asks you to type `go`.

**Changes to the shared `elrobot-ik` service:** a starting guess for the IK solver (`seed_rad`, plus "nearest" solutions) and a `hold` route used as the emergency stop.

## What Rerun does

Rerun is a 3D viewer for debugging; the robot runs fine without it. It shows, in the arm's base frame:
- the arm's digital twin (its 3D model, posed from the real joint readings)
- stereo point clouds
- detected objects with their 3D boxes
- the table grid and the reach arcs

It opens with `viz-hello`, `depth-live`, `arm-twin`, and with `--rerun` on `observe`, `touch-test` and `pick`. It is the quickest way to tell whether a problem is calibration, depth or detection.

## Why there is an SQLite database

The object memory has to outlive a single command:
- **It's shared:** `observe` and `pick` run as separate processes, and the API and agent read the same memory.
- **It tracks time:** an object is "present" when seen in the latest look, "remembered" when it wasn't seen but was out of view or hidden, and "gone" when the camera looked where it was and it wasn't there. The agent needs this to say "it's gone" or "let me look again".
- **It keeps a debugging trail:** every observation is logged with the camera pose it was taken from.

SQLite is built into Python, so this is a single file (`data/objects.db`) with no server to run. `objects --clear` resets it.

## Capabilities and how to use them

Run every command from the robot-pick folder. In each command:
- `--real` moves the physical arm; without it, motion happens only in the twin.
- `--backend yolo_world|grounding_dino|colour` picks the detector for that run (the default is in `config.yaml`).

**Setup and diagnostics**

| command | use |
|---|---|
| `doctor` | read-only check that the station, arm API, cameras and torch are working |
| `viz-hello` | opens Rerun with the base frame, table and reach arcs |

**Calibration** (done once, results in `calib/`)

| command | use |
|---|---|
| `calib-board`, `calib-capture`, `calib-solve --square-mm N` | stereo calibration, done (69.7 mm baseline) |
| `depth-live`, `depth-check --square-mm N` | view the depth live / measure its error against the board |
| `hand-eye-view`, `hand-eye-capture --real`, `hand-eye-solve` | where the camera sits on the wrist, done (3.7 mm spread) |
| `self-mask` | mark the pixels the gripper's own jaws cover; run it over a clear table |

**Arm control**

| command | use |
|---|---|
| `arm-status` | joints and tool pose (read-only) |
| `arm-twin` | live twin in Rerun (read-only) |
| `arm-goto ready view --real` | named poses, or `x,y,z[,yaw]` |
| `arm-gripper 1 --real` | open (1) to closed (0) |
| `arm-hold` | emergency stop: every servo holds where it is |

**Perception and memory**

| command | use |
|---|---|
| `observe` | both cameras → objects in memory, opens the labelled frame. `--prompt "red ball"` adds words to look for; `--view --real` first moves to the view pose; `--watch` repeats it with a live page on :8073 |
| `objects ["query"]` | list the memory (`--all` includes gone objects, `--clear` empties it) |

**Actions**

| command | use |
|---|---|
| `touch "red ball" --real` | hover 2 cm above an object (checks localization; never grips) |
| `touch-test --prompt "red ball" --real` | the P3 acceptance test: 5 placements, error estimated automatically |
| `pick "red ball" --real` | find, look again, grasp, lift, check the grip; results go to `data/picks.csv` |

**Interfaces**

| command | use |
|---|---|
| `serve [--real]` | HTTP API: `GET /tools`, `POST /tools/<name>`, `GET /objects`, `GET /frame.jpg` |
| `agent "grab the red ball" [--real] [--chat]` | Claude drives the tools. Needs `ant auth login` or `ANTHROPIC_API_KEY` |

The full tool reference is in [[docs/TOOLS.md](https://github.com/hudmarc/norma-core/wiki/docs/TOOLS.md)](docs/TOOLS.md).

**A typical session:**

```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick arm-goto ready view --real
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick observe --backend yolo_world --prompt "red ball"
```
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick pick "red ball" --backend yolo_world --real
```

**Not done or not verified yet:**
- the full 5-trial touch test
- a real pick success rate (P5); until it passes there is no `--auto`, so every move needs `go`
- a test of the emergency stop on the real arm
- the agent against the real Claude API
- obstacle-aware planning (RRT); cut per the plan, so the arm uses lift-over moves instead

If you want this as a page to share with the team, I can publish it.