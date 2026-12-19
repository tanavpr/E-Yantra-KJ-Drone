# eYRC 2026–27: Khoj-o-Drone (Swift Pico)

ROS 2 Humble + MuJoCo autonomy stack for the **Khoj-o-Drone** theme at the e-Yantra Robotics Competition 2026–27. The project combines overhead arena perception, PID flight control, obstacle-aware shortest-path planning, and dynamic survivor-hover mission execution on the Swift Pico quadcopter.

## System Architecture

```mermaid
flowchart LR
    SIM[MuJoCo Simulation & Swift Interface] --> WC[WhyCode Localization]
    CAM[Overhead Arena Image] --> T1A[task1a.py: ArUco + OpenCV]
    T1A --> OBS[Inflated Obstacle Mask]
    OBS --> WS[waypoint_service.py: Dijkstra + TSP]
    GRID[grid_whycode_coordinates.json] --> WS
    PC[pico_client.py: Mission State Machine] -->|Service Request| WS
    WS -->|Planned Waypoints| PC
    PC -->|Action Goals / Mid-Air Cancel| PS[pico_server.py: Action Server + PID]
    WC --> PS
    PS -->|Flight Commands| SIM
```

## Task Breakdown

| Stage / Task | Key Files | Implementation Summary |
| :--- | :--- | :--- |
| **Task 1A** | `task1a/task1a.py` | ArUco-based perspective rectification and OpenCV red-target detection for arena mapping. |
| **Tasks 1B–1C** | `swift_pico/`, `swift_pico_description/` | `pico_ws` ROS 2 Humble + MuJoCo setup, WhyCode coordinate mapping, and initial controller bringup. |
| **Task 2A** | `swift_pico/src/pico_controller_PID.py` | Custom ROS 2 Python PID controller with anti-windup logic for takeoff stabilization and position hold. |
| **Task 2B** | `waypoint_service.py`, `pico_client.py`, `pico_server.py` | Dijkstra path-planning service over JSON ground-truth coordinates, mission commander client, and flight controller action server. |
| **Task 2C** | `pico_client.py`, `pico_server.py` | Non-blocking mission state machine handling multi-waypoint transit, braking, and stabilization. |
| **Task 3A** | `task_3a/` | Full survivor-hover mission: prioritizes critical survivors under a time cap, transitions mid-air to stable survivors, and enforces altitude-based dynamic stabilization holds. |

## Task 3A: Critical & Stable Survivor Hover Logic

The Task 3A stack extends waypoint navigation into a prioritized rescue-hover mission:

| Survivor Type | Color | Target Altitude | Hover Hold Time | Priority & Logic |
| :--- | :--- | :---: | :---: | :--- |
| **Critical** | Red | `Z = 13.0` | `1.0 s` | Visited first under a `55 s` cap using Dijkstra shortest paths + TSP permutation ordering. |
| **Stable** | Yellow | `Z = 14.0` | `2.0 s` | Triggered after switching phases mid-air via ROS 2 Action Server goal cancellation. |

* **Dynamic Stabilization:** `pico_server.py` reads the target `Z`-coordinate of each goal and adjusts the required hover duration automatically (`1.0 s` for critical, `2.0 s` for stable) while keeping the drone inside the `0.37` tolerance box.
* **Obstacle Avoidance & Wall Clearance:** Obstacle masks are inflated in the vision pipeline and diagonal pathfinding is disabled to prevent clipping. Switching from mathematical grid coordinates to `grid_whycode_coordinates.json` improves positioning accuracy near walls.

## Tuned PID Gains

Configured across `[Roll/X, Pitch/Y, Throttle/Z]`:

| Gain | Roll / X | Pitch / Y | Throttle / Z |
| :--- | :---: | :---: | :---: |
| **$K_p$** | `25.0` | `25.0` | `40.0` |
| **$K_i$** | `0.1` | `0.1` | `1.2` |
| **$K_d$** | `40.0` | `40.0` | `53.0` |

## Repository Layout

```text
eyrc-khoj-o-drone/
├── README.md
├── media/
│   ├── task1a_detection.png
│   ├── pid_tuning_response.png
│   └── task3a_survivor_hover.gif
├── task1a/
│   └── task1a.py
├── swift_pico/
│   ├── package.xml
│   ├── setup.py / CMakeLists.txt
│   ├── config/mujoco_bridge
│   ├── launch/swift_pico_simulation.launch.py
│   └── src/
│       ├── grid_whycode_coordinates.json
│       ├── pico_controller_PID.py
│       ├── waypoint_service.py
│       ├── pico_client.py
│       └── pico_server.py
├── swift_pico_description/
│   └── models/swift_pico/drone.xml
└── task_3a/
    └── (extracted Task 3A scripts & configs)
```

## Prerequisites

* **OS:** Ubuntu 22.04 LTS
* **Middleware:** ROS 2 Humble Hawksbill
* **Simulator:** MuJoCo (with `mujoco_bridge` config)
* **Dependencies:** `rclpy`, `opencv-python`, `numpy`, and the official interface/message packages from [eYRC_26-27_Khojo-Drone](https://github.com/eYantra-Robotics-Competition/eYRC_26-27_Khojo-Drone)

## Setup & Execution

1. Copy `swift_pico` and `swift_pico_description` into your `~/pico_ws/src/` folder alongside the upstream interface packages.
2. Build and source the workspace:
   ```bash
   cd ~/pico_ws
   colcon build
   source install/setup.bash
   ```
3. Launch the MuJoCo simulation:
   ```bash
   ros2 launch swift_pico swift_pico_simulation.launch.py
   ```
4. In separate sourced terminals, start the planning service, flight action server, and mission client (matching the executable names in your `swift_pico` `setup.py` / `CMakeLists.txt`):
   * `waypoint_service.py` — Dijkstra + TSP path planner
   * `pico_server.py` — PID action server with dynamic hover hold
   * `pico_client.py` — Mission state machine & phase switcher
5. For standalone Task 1A testing:
   ```bash
   python3 task1a/task1a.py
   ```

## Media & Demos

* `media/task1a_detection.png` — ArUco rectification and target detection
* `media/pid_tuning_response.png` — PID hover and step-response curves
* `media/task3a_survivor_hover.gif` — Critical-to-stable survivor hover mission demo

## Reference

* Upstream theme repository: [eYantra-Robotics-Competition/eYRC_26-27_Khojo-Drone](https://github.com/eYantra-Robotics-Competition/eYRC_26-27_Khojo-Drone)
