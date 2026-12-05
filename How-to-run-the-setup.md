
You need 3 terminals:

1. To set up, first build the protobuf from the cmake (instructions go here)
2. build the frontend first (for some reason the backend depends on it??)
3. build the rust backend

### Terminal 1 (station-viewer)

Working Directory: `norma-core/software/station/clients/station-viewer`

1. Run `npm run build` to generate types (REQUIRED for the backend)
2. Run `npm run dev` to build the frontend

### Terminal 2 (station)

Working Directory: `norma-core/software/station/bin/station`

1. Run `cargo build --release` to build the backend
2. Run `cargo run --release -- --web` to run the backend

### Terminal 3 (robot-pick)

Picker backend

Working Directory: cd "norma-core/software/station/examples/robot-pick`

SIM ONLY 
```sh
uv run robot-pick serve --backend yolo_world
```
REAL 
```sh
uv run robot-pick serve --backend yolo_world --real
```

### Terminal 4

Run any unit tests here.

How to call tools:

**Three ways in:**

- **Python:** `RobotTools(cfg).call("find_objects", {"query": "red ball"})`
- **HTTP API:** `uv run robot-pick serve`, then `POST /tools/<name>` with a JSON body. `GET /tools` lists them, `GET /frame.jpg` returns the last labelled frame. It only accepts connections from this Mac and runs one call at a time.
- **Claude agent:** `uv run robot-pick agent "..."`. It follows the plan's rules: look up memory first, look again if an object is old, ask if two objects match, refuse to move for a gone object, and say why a grasp is impossible.

i.e. picking the ball: 
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick pick "red ball" --backend yolo_world --real
```

agentic:
```
cd "/Users/marc/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" && uv run robot-pick agent "grab the red ball" --backend yolo_world --real
```

tools:
```
software/station/examples/robot-pick/docs/TOOLS.md
```


A typical session:

