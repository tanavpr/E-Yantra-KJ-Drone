# eYRC 2026–27: Khoj-o-Drone (Swift Pico) — Team `KD_5142`

Complete **ROS 2 Humble + MuJoCo** autonomy stack for the **Khoj-o-Drone** theme (`eYRC#5142` / `KD_5142`) at the e-Yantra Robotics Competition 2026–27. Covers overhead arena perception, PID flight control, shortest-path grid planning, and autonomous waypoint navigation on the Swift Pico quadcopter.

## System Architecture

```mermaid
flowchart LR
    SIM[MuJoCo Simulation & Swift Interface] --> WC[WhyCode Localization]
    CAM[Overhead Arena Image] --> T1A[task1a.py: ArUco + OpenCV]
    WC --> PS[pico_server.py: Action Server + PID]
    T1A --> WS[waypoint_service.py: Dijkstra Planner]
    GRID[grid_whycode_coordinates.json] --> WS
    PC[pico_client.py: Mission State Machine] -->|Service Request| WS
    WS -->|Planned Waypoints| PC
    PC -->|Action Goals| PS
    PS -->|Flight Commands| SIM
```

## Task Breakdown

| Stage / Task | Key Files | Implementation Summary |
| :--- | :--- | :--- |
| **Task 1A** | `swift_pico/scripts/task1a.py` | ArUco-based perspective rectification and OpenCV red-target detection for arena mapping. |
| **Tasks 1B–1C** | `swift_pico/`, `swift_pico_description/` | `pico_ws` ROS 2 Humble + MuJoCo setup, WhyCode coordinate mapping, initial flight bringup. |
| **Task 2A** | `swift_pico/src/pico_controller_PID.py` | Custom ROS 2 Python PID controller with anti-windup logic for takeoff stabilization and position hold. |
| **Task 2B** | `waypoint_service.py`, `pico_client.py`, `pico_server.py` | Dijkstra path planning service over `grid_whycode_coordinates.json`, mission commander client, and flight controller action server. |
| **Task 2C** | `pico_client.py`, `pico_server.py` | Non-blocking mission state machine for multi-waypoint transit, braking, and stabilization. |
| **Task 3A** | `task_3a/` | Stage 2 progression files extracted from `KD_5142_task_3a.zip` (optional bags under `bags/`). |

## Tuned PID Gains

Hardcoded gains configured across `[Roll/X, Pitch/Y, Throttle/Z]`:

| Gain | Roll / X | Pitch / Y | Throttle / Z |
| :--- | :---: | :---: | :---: |
| **$K_p$** | `25.0` | `25.0` | `40.0` |
| **$K_i$** | `0.1` | `0.1` | `1.2` |
| **$K_d$** | `40.0` | `40.0` | `53.0` |

## Prerequisites

* **OS:** Ubuntu 22.04 LTS
* **Middleware:** ROS 2 Humble Hawksbill
* **Simulator:** MuJoCo with the theme's `mujoco_bridge` configuration
* **Dependencies:** `rclpy`, `opencv-python`, `numpy`, and the official theme interface/message packages from [eYRC_26-27_Khojo-Drone](https://github.com/eYantra-Robotics-Competition/eYRC_26-27_Khojo-Drone)

## Setup & Execution

1. Clone this repository into your workspace `src/` folder (or copy `swift_pico` and `swift_pico_description` into `~/pico_ws/src/`):
   ```bash
   cd ~/pico_ws
   colcon build
   source install/setup.bash
   ```
2. Launch the MuJoCo simulation:
   ```bash
   ros2 launch swift_pico swift_pico_simulation.launch.py
   ```
3. In separate sourced terminals, start the planning service, flight action server, and mission commander (use the executable names registered in your `swift_pico` `setup.py` / `CMakeLists.txt`):
   * `waypoint_service.py` — Dijkstra path planning service
   * `pico_server.py` — Action server running the tuned PID controller
   * `pico_client.py` — Mission commander state machine
4. For Task 1A standalone testing:
   ```bash
   python3 swift_pico/scripts/task1a.py
   ```

## Media & Demo Outputs

* `media/task1a_detection.png` — ArUco rectification and red-target detection
* `media/pid_tuning_response.png` — PID hover and step-response curves
* `media/task2c_mission_demo.gif` — Full autonomous waypoint mission in MuJoCo

## Team

* **Team ID:** `KD_5142` (`eYRC#5142`)
* **Maintainer:** Tanav Prasad ([`tanavpr`](https://github.com/tanavpr)) — BITS Pilani, K.K. Birla Goa Campus
* *(Add remaining teammate names and roles here.)*

## Reference

* Upstream theme repository: [eYantra-Robotics-Competition/eYRC_26-27_Khojo-Drone](https://github.com/eYantra-Robotics-Competition/eYRC_26-27_Khojo-Drone)
