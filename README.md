<div align="center">
<img src="images/main.png" alt="main image" width="800">


**Simulation platform of RoboGames University category.**

Custom Drone Simulator with Programmable Controller Scripting

![C11](https://img.shields.io/badge/C-11-A8B9CC?logo=c&logoColor=black)
![Python 3](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![MuJoCo 4.0.1](https://img.shields.io/badge/MuJoCo-4.0.1-4285F4)
![GLFW](https://img.shields.io/badge/GLFW-3-00897B)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?logo=opengl&logoColor=white)
![ArduPilot SITL](https://img.shields.io/badge/ArduPilot-SITL-F5A623)

</div>

## Table of Contents

1. [Installation and Setup](#installation-and-setup)
2. [Simulation Windows and Controls](#simulation-windows-and-controls)
   - [Launcher](#launcher)
3. [What Each Window Does](#what-each-window-does)
   - [Viewer](#1-viewer)
     - [Options Inside Viewer](#options-inside-viewer)
       - [Control Panel](#a-control-panel)
       - [Help Window](#b-help-window)
       - [Stat Bar](#c-stat-bar)
       - [Camera View](#d-camera-view)
   - [MAVProxy GUI](#2-mavproxy-gui)
   - [Browser Console](#3-browser-console-optional)
     - [Options Inside AP Console](#options-inside-ap-console)
4. [Folder Structure](#folder-structure)
5. [How the System Works](#how-the-system-works)
   - [Communication Protocols](#communication-protocols)
6. [How UniSim Relates to a Real Drone](#how-unisim-relates-to-a-real-drone)
   - [Reference Guides](#reference-guides)
7. [Submission](#submission)
8. [Evaluation](#evaluation)
9. [Task](#task)

---

### Download the simulation platform

Go to the [**Releases page**](https://github.com/IESL-RoboGames/RoboGames-2027-Uni-Phase1/releases/latest) and download the archive for your operating system from the latest release of the simulation platform. Extract it before you follow the setup instructions.

## Installation and setup

Follow the installation instructions in the `README.md` inside your download archive. This guide explains how to use UniSim and connect your own Python controller and the task explaination.

## Simulation windows and controls

> make sure you did all the setup steps given in the `README.md` of your archive

### Launcher

![UniSim main menu and Start options shown side by side](images/launcher.png)

- Choose **1 Start** to start the simulation. 
- In the next menu, type a number and press **Enter** to switch a window on or off. 
- Press **Enter** to launch or **0** to go back.

| Start option | What opens |
|---|---|
| Viewer | 3D world and drone camera preview |
| MAVProxy GUI | Flight status and autopilot console |
| Browser Console | AP Console server and a browser tab (similar to MAVProxy GUI) |

On the main menu, 
- **7 Setup** installs packages for MAVProxy (Hope you did this in setting up phase)
- Use **5 Check** to verify the setup
- **4 Status** to see what is running 
- **6 Logs** to get the log of the selected process 
- Choose **2 Stop** when you finish. Closing the launcher leaves the simulation running.

## What each window does

### 1. viewer

This is the main simualation window that shows how your code behaves in the simulated environment by the ardupilot SITL.

<div align="center">
<img src="images/viewer.png" alt="Drone on its starting pad, flight status at the lower left and camera preview at the lower right" width="600">
</div>

--- 

<br>

> If you have a low end PC then you can start the simulation headless, so the graphics won't render but the physics will work the same.\
> To do that start the application with viewer off in the menu or execute `sim.exe`(on windows) or `sim`(on linux without the `--viewer` flag

<br>

<img src="images/viewer-settings.jpeg" alt="Turning off viewer in menu" width="500">

### Options inside viewer

---

<br> 

<div align="center">

<img src="images/help.jpeg" alt="Viewer help overlay listing camera, playback and reset shortcuts" width="800">

</div>

#### a. Control Panel

| Control | Shortcut | Action |
|---|---|---|
| Pause / Play | `Space` | Pauses or resumes the simulation, including ArduPilot. |
| Step | `N` | Advances the simulation by 10 ms while paused. |
| Reset | `R` | Resets the simulation to its initial state and leaves it paused. **ArduPilot must be rebooted after that** |
| Cam: on / off | `C` | Shows or hides the drone's onboard camera view. |
| Follow | `T` | Switches between following the drone and free camera mode. |
| Slower | `,` | Decreases the simulation speed. |
| Faster | `.` | Increases the simulation speed. |

#### b. Help Window

| Control | Action |
|---|---|
| Left mouse drag | Rotates the viewing angle around the scene. |
| Right mouse drag | Moves the view and switches to free camera mode. |
| `Shift` + Right Mouse drag | Restricts camera movement or rotation to the horizontal plane. |
| Mouse wheel | Zooms in or out. |
| `W` / `S` | Moves the camera forward or backward. |
| `A` / `D` | Moves the camera left or right. |
| `E` / `Q` | Moves the camera up or down. |
| Arrow keys | Rotates the view around the scene. |
| `PgUp` / `PgDn` | Zooms in or out. |
| `T` | Toggles between drone-following and free camera modes. |
| `V` | Restores the default viewing position and orientation. |
| `C` | Shows or hides the onboard camera view. |
| `[` / `]` | Decreases or increases the camera view size. |
| `Space` | Pauses or resumes the simulation. |
| `N` | Advances the simulation by 10 ms. |
| `R` | Resets the simulation. |
| `,` / `.` | Decreases or increases the simulation speed. |
| `H` | Shows or hides the help window. |

#### c. Stat Bar

| Parameter | Description |
|---|---|
| Sim time | Displays the elapsed simulation time in seconds. |
| Status | Indicates whether the simulation is running or paused. |
| Real-time factor | Displays the actual simulation speed relative to real time, along with the target speed. |
| ArduPilot link | Displays the connection status between the simulator and ArduPilot SITL. |

#### d .Camera View

| Feature / Control | Description |
|---|---|
| Camera preview | Displays the live image captured by the drone's downward-facing onboard camera. |
| `C` | Shows or hides the camera preview. |
| Left mouse drag | Repositions the camera preview within the viewer. |
| Mouse wheel over preview | Increases or decreases the preview size. |
| `[` / `]` | Decreases or increases the preview size using the keyboard. |

</details>

- If the drone flipped or stuck in a random place, for a fresh run use **3 Restart** in the launcher menu. 
- Camera controls inside the viewer only change the viewing angle, drone should be controlled separately by your script.

### 2. MAVProxy GUI

<br>

<div align="center">

<img src="images/mavproxy.png" alt="MAVProxy console with STABILIZE mode, GPS status, link quality and autopilot messages" width="700">

</div>

---

This gives console log about the link between SITL and the MAVProxy \
You can get a map view and HUD from the following buttons

<div align="center">

<img src="images/map.png" alt="Map viewer" width="700">

</div>

---

The map window and the HUD will look like this

| Map Window | HUD Window |
|---|---|
| <img src="images/map-view.png" alt="Map viewer" width="650"> | <img src="images/hud.png" alt="HUD viewer" width="700"> |

> You can you these to get a idea about the drones location if using gps inside your script

### 3. Browser Console (Optional)

![AP Console with flight data at the top, map area on the left and messages on the right](images/browser.jpeg)

When enabled, [http://127.0.0.1:8080](http://127.0.0.1:8080) shows the flight path and autopilot messages. (Same as the MAVProxy map but unified into one interface). Only the map needs internet access.

#### Options inside AP Console

- **Follow vehicle** keeps the drone centred. Dragging the map turns it off.
- **Clear trail** removes the track from the map.
- **Clear console** clears the messages on screen.

## Folder structure

**Write all your code inside `task/`.** Start your program from `task/main.py`. You can put helper functions in `task/` and import them into `main.py`.

| Location in the extracted folder | Purpose |
|---|---|
| `task/main.py` | Entry point for your solution |
| `task/requirements.txt` | Packages your code needs. Uncomment the ones you use and add any others |
| `task/README.md` | Instructions for setting up your Python environment |
| `UniSim.cmd` or `UniSim.sh` | Launcher based on your operating system |
| `bin/` | Simulator executable and runtime libraries |
| `model/` | Compiled scene (`scene.mjb`) and AprilTag images |
| `third_party/sitl/` | ArduCopter flight software and settings |
| `third_party/mavproxy/` | MAVProxy, AP Console and their Python environment |
| `logs/` | Program logs created when UniSim runs |

You should run your script like this
- run the simulation through `UniSim.cmd` or `UniSim.sh`
- open the `task/` from terminal 
- activate the python venv
- run the sript 
- then your script should be connected to the network ports of the respective input ports and control the drone

## How the system works

MuJoCo simulates the drone and its surroundings. ArduCopter runs the flight controller on your computer using **software-in-the-loop (SITL)**. MAVProxy passes flight data and commands between ArduCopter and your program.

```mermaid
flowchart TD
    sim["MuJoCo simulator and viewer"] -->|"Camera frames · TCP 5600"| task["Your program · task/main.py"]
    task <-->|"MAVLink · UDP 14551"| proxy["MAVProxy and optional GUI"]
    proxy <-->|"MAVLink · TCP 5760"| sitl["ArduCopter SITL"]
    sitl -->|"Motor signals · UDP 9002"| sim
    sim -->|"Sensor readings · JSON reply"| sitl
    proxy -->|"MAVLink · UDP 14552"| ap["AP Console · optional"]
    ap -->|"HTTP · 8080"| tab["Browser tab"]
```

Your controller uses only the two connections below. UniSim manages the other links, including the separate radio control (RC) input on UDP `5501`.

### Communication protocols

| Address on this computer | What your program does | Data |
|---|---|---|
| TCP 127.0.0.1:5600 | Connect to the simulator	| Receive camera frames |
| UDP 127.0.0.1:14551 | Listen and reply through MAVProxy | Read telemetry and send commands |

## How UniSim relates to a real drone

UniSim follows the same control architecture used in an autonomous drone.

| UniSim | Physical equivalent |
|---|---|
| MuJoCo simulator | The physical environment |
| ArduCopter SITL | Flight controller running inside the drone|
| Simulated sensors | GPS, accelerometer and gyroscope |
| Camera stream | Camera in the drone |
| MAVProxy | MAVLink communication route |
| Your Python program | Software running on a companion computer |

In a real drone, the companion computer processes camera images and flight data to make decisions. It sends commands to MAVProxy through MAVLink commands, which manages motor speeds and maintains stability.

UniSim follows the same process, allowing you to develop and test autonomous flight algorithms using the same MAVLink communication protocol used on real drones.

### Reference guides

| Topic | Documentation |
|---|---|
| Receive a complete frame | [Python sockets](https://docs.python.org/3/howto/sockets.html) |
| Decode the header and pixels | [Python struct](https://docs.python.org/3/library/struct.html) · [NumPy frombuffer](https://numpy.org/doc/stable/reference/generated/numpy.frombuffer.html) |
| Connect and read telemetry | [pymavlink](https://mavlink.io/en/mavgen_python/) · [MAVLink message fields](https://mavlink.io/en/messages/common.html) |
| Choose a coordinate frame or command mask | [ArduCopter guided commands](https://ardupilot.org/dev/docs/copter-commands-in-guided-mode.html) |

## Submission

**Deadline: 12 January 2027.**

Submit one file named after your team, `[team_name].zip`:

```text
[team_name].zip
├── task/
│   ├── main.py
│   ├── (your other Python files)
│   └── requirements.txt
└── recording.txt
```

- `recording.txt` contains the link to your screen recording, uploaded to an online drive. Make sure anyone with the link can view it.
- The recording shows one full run, unedited, with the command used to start the script, the simulator view and the console output.
- Do not include the virtual environment.

Create `recording.txt` in the root folder, next to `task/`. Then run one of these **from the root folder**, replacing `team_name`.

## Evaluation

UniSim records time, position (`x`, `y`, `z`) and orientation (`roll`, `pitch`, `yaw`) in `bin/flight_log.csv` for evaluation.

**Your controller must use only camera frames and MAVLink telemetry to make decisions.** Do not use the flight log as input.

### Scoring criteria and run conditions

Your run is checked against the following requirements from the task booklet. Your script will be tested on courses it has never seen.

| Area | Requirement |
|---|---|
| Autonomy | No keyboard, mouse, network or other outside input after the script starts. |
| Takeoff | Start on the starting platform, take off to a height between 1 m and 4 m above it, and stabilise. |
| Height hold | Stay within ±10 cm of your chosen height until the final landing. |
| Coverage | Follow the yellow lines and visit every platform. The starting tag gives the total number of platforms, including the starting one. |
| Console output | Print `PLATFORM <number> TAG <value>` once per platform, in the order first visited, starting from `PLATFORM 1`. |
| Landing | Land on the last platform discovered and end the script. |
| No hard-coding | Do not hard-code the path, platform positions, number of platforms or tag values. |
| No simulator access | Do not read simulator files, world files or `flight_log.csv` while running. |
| Code location | Change only files inside `task/`, with `task/main.py` as the entry point. |

## Task

Your drone must take off, follow the yellow lines, read the AprilTag on every platform and land on the last one it discovers, all without human help. The task booklet describes the course, mission steps, output format, rules and submission requirements. Read it before you start, and follow the latest version.

📄 [**Download Task Booklet**](./RoboGames%202027%20University%20Category%20-%20Phase%201%20Delegate%20Booklet.pdf?raw=true)
