# ARGO: Autonomous Reasoning for Guided Observation

**Course:** Advanced Robotics and Autonomous Systems (A.Y. 2026/2027)  
**Instructor:** Prof. Corrado Santoro  
**Students:** Francesco Granata, Daniele Materia  

---

## 1. Overview and Scenario

**ARGO** is a project for the design and implementation of an **autonomous mobile robot** capable of exploring, mapping, and inspecting an unknown indoor environment simulated in **Godot Engine**.

Operating inside a **3D apartment** composed of rooms, corridors, and static obstacles, the robot tackles a *Search & Rescue / Facility Inspection* mission. Alongside autonomous mapping, it detects targets and anomalies (e.g., victims to assist, hazardous zones, charging stations) and makes deliberative decisions via the **PHIDIAS** BDI engine, balancing exploration with safety constraints and battery management.

---

## 2. System Architecture

The system is split into two communicating processes — the **Godot 3D simulator** and the **Python brain** — connected locally via the course **DDS (Data Distribution Service)** from [UniCT-ARSLab/arslabrobotics](https://github.com/UniCT-ARSLab/arslabrobotics).

```text
+----------------------------------+       Course DDS (Pub/Sub)       +----------------------------------+
|       GODOT ENGINE (3D Sim)      |  ----------------------------->  |          PYTHON (Brain)          |
|                                  |     LiDAR, Odometry, Events      |                                  |
|  - 3D Apartment Environment      |                                  |  - State Estimation (Ablation)   |
|  - Differential Drive Robot      |                                  |  - SLAM: ICP + Occupancy Grid    |
|  - Noisy Sensors (LiDAR, Odom)   |                                  |  - Frontier Detection + A*       |
|  - Real-Time Debug HUD           |  <-----------------------------  |  - Motion Control (Ablation)     |
|                                  |    Motion Commands & HUD State   |  - BDI Reasoning (PHIDIAS)       |
+----------------------------------+                                  +----------------------------------+
```

---

## 3. Core Modules and Technical Choices

| Layer | Technologies & Approach | Course Alignment |
| :--- | :--- | :--- |
| **1. Simulation & Comms** | Godot 3D apartment, *differential drive* kinematics, noisy LiDAR & odometry, target sensing, and **`arslabrobotics` DDS** communication. | System modeling, DDS architecture |
| **2. Estimation & Control** | Experimental **ablation studies** comparing course techniques for pose estimation and trajectory tracking. | Digital/Kalman filters, PID/Fuzzy/LQR/MPC |
| **3. SLAM & Planning** | **ICP Scan-Matching**, probabilistic **Occupancy Grid Mapping** (*log-odds*), **Obstacle Inflation**, **Frontier Detection**, and global **A\*** planning. | SLAM, Path Planning |
| **4. BDI Reasoning** | **PHIDIAS** agent managing beliefs, dynamic priorities, safety constraints, and exception recovery. | Prolog & BDI systems, Reasoning |

### Key Design Highlights

* **Course DDS Integration:** All sensor streams, actuation commands, and debug telemetry are exchanged over the `arslabrobotics` publish/subscribe DDS.
* **Ablation Studies (Estimation & Control):** Rather than fixing a single filter or controller upfront, we will benchmark candidate methods against simulator ground truth:
  * *State Estimation:* Digital filters, Linear KF, Extended Kalman Filter (EKF), and Particle Filter (evaluated on pose accuracy and runtime cost).
  * *Motion Control:* PID, Fuzzy Control, LQR, and MPC (evaluated on tracking error, smoothness, obstacle clearance, and battery usage).
* **Metric SLAM & Safe Global Planning:** ICP aligns consecutive LiDAR scans to mitigate odometry drift, feeding a *log-odds* Occupancy Grid. Obstacles are inflated by the robot's safety radius so **A\*** plans collision-free paths toward unexplored frontiers.
* **Deliberative Mission Control (PHIDIAS):** High-level reasoning handles autonomous frontier exploration, dynamic interruption to approach detected victims, exclusion of hazardous zones, battery-aware return to base, and recovery from navigation stalls.

---

## 4. Visualization and Validation

To support debugging and live demonstration, Godot will render a **real-time HUD** displaying:
* Live LiDAR rays and detected obstacles;
* Ground-truth vs. estimated robot pose;
* Planned global **A\*** path and active waypoint;
* **PHIDIAS** internal state (active beliefs, current intention, and battery level).
