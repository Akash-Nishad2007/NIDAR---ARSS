# NIDAR---ARSS
This repo is for NIDAR 2027 by ANIMA

# NIDAR AirMouse: Autonomous Indoor Search and Mapping Drone

**Team ANIMA, The Aero Club of NIT Agartala**
Track 1: Drone Innovation. Autonomous GPS-denied indoor search, mapping and survivor localisation.

This README is the single starting point for every team member. Read it fully before touching any code. If something here is wrong or missing, open an issue or a pull request to fix it.

---

## Table of contents

1. [What this project is](#1-what-this-project-is)
2. [Competition rules that drive our design](#2-competition-rules-that-drive-our-design)
3. [System overview](#3-system-overview)
4. [Team and ownership](#4-team-and-ownership)
5. [Repository structure](#5-repository-structure)
6. [Technology stack](#6-technology-stack)
7. [Environment setup](#7-environment-setup)
8. [Running the simulation](#8-running-the-simulation)
9. [Working with Git (team workflow)](#9-working-with-git-team-workflow)
10. [Interface contract (draft)](#10-interface-contract-draft)
11. [Naming and coding standards](#11-naming-and-coding-standards)
12. [Hardware plan](#12-hardware-plan)
13. [Timeline and milestones](#13-timeline-and-milestones)
14. [Troubleshooting](#14-troubleshooting)
15. [Learning resources](#15-learning-resources)
16. [Glossary](#16-glossary)

---

## 1. What this project is

A building has partially collapsed after an earthquake. Rescue teams cannot enter safely, GPS does not work indoors, and nobody knows where the survivors are.

We are building an **autonomous drone** that:

1. enters a maze-like arena from a single entry point,
2. flies through corridors, junctions and rooms **without GPS and without a human pilot**,
3. builds a **live 2D map** while it flies,
4. finds up to **6 survivors** (real people or dummies),
5. **tags each survivor's grid box** on the map,
6. streams the map, live video and mission status to a ground station, and
7. exits through the same gate, all in the **shortest possible time**.

We develop everything in simulation first (Gazebo and ArduPilot SITL), test pieces on a ground robot with a LiDAR, and then move the same software onto the real drone.

---

## 2. Competition rules that drive our design

These come from the official mission brief. Every design decision must respect them.

| Area | Rule |
|---|---|
| Airframe | Custom-built only. Ready-to-fly airframes are not allowed. |
| Weight | Total all-up weight, including battery and sensors, must be 10 kg or less. |
| Safety | Propeller guards must fully protect the propeller area. |
| Arena size | At most 15 m x 15 m, covered with a net on top. |
| Corridors | At least 1 m wide, at least 8 ft (about 2.4 m) high. |
| Rooms | Standard room is 2 m x 2 m. |
| Layout | Modular grid. The exact layout is **not disclosed** before the mission. |
| Survivors | Up to 6, placed in different rooms or sections. |
| Navigation | **No GPS or GNSS.** Fully autonomous. |
| Flight time | Maximum 30 minutes from take-off to exit. |
| Setup time | 5 minutes, with at most 2 team members. |
| Operator | One operator, at the Ground Control Station only. No FPV goggles or other viewing devices. |
| Manual input | Any manual control, waypoint, path correction or survivor tagging counts as intervention. The operator may only **start** the mission and trigger the **abort**. |
| Launch area | Fixed 2 ft x 2 ft area. No part of the drone may be outside it before the start. |
| Network | **No external network.** No GSM, LTE, 5G, public Wi-Fi, internet or cloud. Only our own local link. |
| Data timing | Mapping, localisation and data transfer must all happen **during flight**. No post-flight processing time. |
| Ground station | Must show live status, live camera feed, a continuously updated 2D map, drone position, survivor grid boxes and survivor markers, and mission progress. |
| Failsafes | Required for low battery, loss of command link, geofence breach, mission abort and emergency recall. |

**Rule of thumb for everyone:** if a feature needs the internet, a cloud service, GPS or a human decision during flight, it cannot be used.

---

## 3. System overview

### Data flow

```mermaid
flowchart LR
    L[2D LiDAR] --> M[nidar_mapping<br/>SLAM and map]
    M --> E[nidar_exploration<br/>frontiers and path planning]
    E --> F[nidar_flight_bridge<br/>velocity commands to MAVLink]
    F --> A[ArduPilot flight controller]
    A --> D[Drone]
    C[RGB and thermal camera] --> T[nidar_tagging<br/>survivor detection and grid tagging]
    M --> T
    M --> G[nidar_gcs<br/>ground station dashboard]
    T --> G
    C --> G
```

### How it works, step by step

1. **Sense:** the LiDAR scans the surroundings. The camera looks down.
2. **Map and localise:** SLAM turns LiDAR scans into a 2D occupancy map and estimates where the drone is on it.
3. **Explore:** the exploration node finds the boundary between known and unknown space (a "frontier") and picks where to go next. The planner computes a safe path.
4. **Fly:** the flight bridge converts the planner's velocity commands into MAVLink messages for ArduPilot, which controls the motors.
5. **Find survivors:** at nodes, junctions and rooms the drone checks for non-wall objects. If it finds one, it takes a photo and a thermal image and records the grid location.
6. **Report:** the ground station shows the live map, video, status and survivor markers. Survivor classification (survivor versus obstacle) happens on the ground station side.
7. **Exit:** when the maze is explored or time is running out, the drone navigates to the exit and lands.

### Key design decisions (current plan)

- The drone flies at a **fixed altitude** and is treated as a **2D robot** for mapping and planning. This lets us reuse ground-robot software.
- The onboard computer runs **only** SLAM, planning and autonomy. **No machine learning runs onboard.**
- A 2D LiDAR mounted on a **servo** can tilt to do short **3D scans** at nodes, junctions and rooms. During normal navigation the servo is off and the LiDAR gives a flat 2D scan.
- Only **one RGB camera** is allowed (used for both live video and stills), plus one thermal camera.
- Video goes to the ground station over a **VTX and VRX** link. Other data uses a **non-Wi-Fi radio** link.
- The drone flies **without a compass** indoors.

These are plans, not final. If you want to change one, open an issue first.

---

## 4. Team and ownership

Every package has **one owner**. Other people change a package only through a pull request that the owner reviews.

| Area | Package or task | Owner |
|---|---|---|
| Maze world in Gazebo (parametric layouts) | `nidar_maze_worlds` | @username |
| SLAM and mapping, LiDAR processing | `nidar_mapping` | @username, @username |
| Exploration and path planning | `nidar_exploration` | @username |
| Custom drone model in Gazebo | `nidar_drone_description` | @username |
| Flight bridge (commands to ArduPilot), Jetson setup, integration | `nidar_flight_bridge` | @username |
| Survivor detection and grid tagging | `nidar_tagging` | @username |
| Ground station dashboard | `nidar_gcs` | @username |
| Hardware, wiring, power, flight tests | not a package | @username |

Fill in the GitHub usernames above. If a name is missing, that task has no owner yet. Tell the team lead.

---

## 5. Repository structure

```
NIDAR-AirMouse/
├── README.md                    this file
├── nidar.repos                  external repositories we depend on (pinned versions)
├── .gitignore
├── docs/                        design notes, interface contract, meeting notes
├── scripts/                     standalone scripts (for example takeoff_land.py)
├── nidar_drone_description/     custom drone model, meshes, launch file
├── nidar_maze_worlds/           Gazebo maze worlds and the layout generator
├── nidar_mapping/               SLAM configuration and LiDAR processing
├── nidar_exploration/           frontier exploration and path planning
├── nidar_flight_bridge/         velocity commands to MAVLink, mission state machine
├── nidar_tagging/               survivor detection, grid tagging
└── nidar_gcs/                   ground station dashboard
```

### What each folder is for

| Folder | Purpose | Takes in | Puts out |
|---|---|---|---|
| `docs/` | Documentation. `interfaces.md` is the contract between packages. | none | none |
| `scripts/` | Small standalone tools, not ROS packages. | MAVLink | MAVLink |
| `nidar_drone_description` | The drone's 3D model, mass, motors, sensor positions and launch file. | none | Spawns the drone in Gazebo |
| `nidar_maze_worlds` | Maze world files with 1 m corridors and 2 x 2 m rooms. A generator script creates random layouts. | none | World files |
| `nidar_mapping` | Runs SLAM on LiDAR scans and builds the occupancy map. | `/scan`, odometry | `/map`, map to odom transform |
| `nidar_exploration` | Finds frontiers, picks goals, plans paths. | `/map`, `/odom` | `/cmd_vel`, `/plan` |
| `nidar_flight_bridge` | Sends velocity, takeoff, land and failsafe commands to ArduPilot. | `/cmd_vel` | MAVLink |
| `nidar_tagging` | Finds survivors in camera data and converts positions to grid boxes. | `/camera/image`, `/map` | Survivor list |
| `nidar_gcs` | Dashboard showing map, video, status and survivor markers. | Everything above | Operator display |

A `nidar_*` folder becomes a **ROS 2 package** once it contains a `package.xml`. Until then it only holds a `.gitkeep` file (this keeps the empty folder in Git). Delete `.gitkeep` when you add real files.

### Every package must have its own README

Each package README contains:
1. What the package does
2. Who owns it
3. Topics it **subscribes to** and **publishes**
4. How to run it
5. Known issues

---

## 6. Technology stack

| Layer | Tool | Notes |
|---|---|---|
| Operating system | Ubuntu 22.04 LTS | On a VM or a real install |
| Robot middleware | ROS 2 Humble | Standard for the whole team and the Jetson |
| Simulator | Gazebo Harmonic (gz-sim 8) | Humble defaults to Fortress, so Harmonic must be installed separately |
| Flight software | ArduPilot (ArduCopter) with SITL | Same firmware in simulation and on the drone |
| Sim bridge | `ardupilot_gz`, `ros_gz` | Built from source with `GZ_VERSION=harmonic` |
| Ground link tools | MAVProxy, pymavlink | Manual flight and scripted flight |
| SLAM | `slam_toolbox` (or Cartographer) | Fed by 2D LiDAR |
| Navigation reference | Nav2 | Used as a reference and for components, not as the flight controller |
| Vision | OpenCV, optionally YOLO | Runs on the ground station side |
| Onboard computer | Jetson Orin Nano | Runs only autonomy |
| Version control | Git and GitHub | All code goes through pull requests |

---

## 7. Environment setup

Everyone uses the **same environment** so we can compare errors directly.

### 7.1 Virtual machine requirements

- VM name: `nidar-humble`
- Ubuntu username: `drone`
- Ubuntu **22.04 LTS**
- At least **4 CPU cores**, **8 GB RAM** (16 GB is better), **60 GB disk**
- **3D acceleration turned on** and video memory set to the maximum. Without it, the Gazebo window crashes or crawls.

### 7.2 Install steps

Run these in order. If a command fails, do not skip it. Paste the error in a GitHub issue.

**1. Update and install basic tools**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget python3-pip build-essential openjdk-17-jdk
```

**2. Install ROS 2 Humble**

Follow the official page: <https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html>

Install `ros-humble-desktop` and `ros-dev-tools`. The second package brings `colcon`, `vcstool` and `rosdep`.

**3. Install Gazebo Harmonic**

```bash
sudo apt-get install -y curl lsb-release gnupg
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt-get update
sudo apt-get install -y gz-harmonic
```

Check it worked:

```bash
gz sim --version
```

The output must say version **8.x**. If it says 6.x you have Fortress. Redo this step.

**4. Install the Python tools**

```bash
pip3 install --user MAVProxy pexpect future
echo 'export PATH=$PATH:$HOME/.local/bin' >> ~/.bashrc
source ~/.bashrc
```

**5. Build the Micro-XRCE-DDS-Gen tool (needed by the ArduPilot build)**

```bash
cd ~
git clone --recurse-submodules https://github.com/ardupilot/Micro-XRCE-DDS-Gen.git
cd Micro-XRCE-DDS-Gen
./gradlew assemble
echo 'export PATH=$PATH:$HOME/Micro-XRCE-DDS-Gen/scripts' >> ~/.bashrc
source ~/.bashrc
microxrceddsgen -help
```

The last command must print usage text. If it says it cannot access a jar file, the build failed. Java 21 does not work with this tool's Gradle. Use Java 17.

**6. Create the workspace and download dependencies**

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
vcs import --input https://raw.githubusercontent.com/ArduPilot/ardupilot_gz/main/ros2_gz.repos --recursive src
```

This downloads ArduPilot, `ardupilot_gazebo`, `ros_gz` and other packages. It can take 10 to 20 minutes. If a download stalls, stop it, delete the broken folder from `src/`, and clone that repository again with `git clone --depth 1`.

**7. Clone our team repository into the workspace**

```bash
cd ~/ros2_ws/src
git clone <https://github.com/Manmryt/NIDAR---ARSS>
```



**8. Install dependencies and build**

```bash
cd ~/ros2_ws
export GZ_VERSION=harmonic
source /opt/ros/humble/setup.bash
sudo rosdep init   # only the first time on this machine
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-up-to ardupilot_gz_bringup
```

The first build takes 15 to 30 minutes, mostly on `ardupilot_sitl`. If `apt` shows 404 errors during `rosdep install`, run `sudo apt update` and try again. If the SITL build complains about missing tools, run `Tools/environment_install/install-prereqs-ubuntu.sh -y` from inside `src/ardupilot` and rebuild.

**9. Make the environment permanent**

Add these lines to the **end** of `~/.bashrc`, below the lines that already exist:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
export GZ_VERSION=harmonic
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$HOME/ros2_ws/install/ardupilot_gazebo/share
export SDF_PATH=$GZ_SIM_RESOURCE_PATH
```

The last two lines fix the "drone does not appear in Gazebo" problem (see [Troubleshooting](#14-troubleshooting)).

Open a new terminal, then check:

```bash
printenv ROS_DISTRO      # must print: humble
gz sim --version         # must print: 8.x
echo $SDF_PATH           # must include .../install/ardupilot_gazebo/share
```

### 7.3 Git setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Authenticate to GitHub with an SSH key or a personal access token.

---

## 8. Running the simulation

Use **separate terminals**. Never type commands into the terminal that is running the launch file.

**Terminal 1: launch the simulation**

```bash
cd ~/ros2_ws
ros2 launch ardupilot_gz_bringup iris_runway.launch.py
```

Wait 15 to 30 seconds. Gazebo and RViz open, and the quadcopter sits on the runway. Leave this terminal alone. If the world looks frozen, click the play button at the bottom left of the Gazebo window.

**Terminal 2: fly manually with MAVProxy**

```bash
mavproxy.py --master udp:127.0.0.1:14551
```

Wait for `Detected vehicle`, then type these one at a time:

```
mode guided
arm throttle
takeoff 5
```

Use **port 14551**, not 14550. Port 14550 has a conflict with the launch file's own relay.

**Terminal 2 (alternative): scripted flight**

Close MAVProxy first (type `exit`). Then:

```bash
python3 ~/ros2_ws/src/<REPO_NAME>/scripts/takeoff_land.py
```

The drone arms, takes off to 5 m, holds for 10 seconds and lands.

**Terminal 3: inspect ROS 2**

```bash
ros2 topic list
ros2 topic echo /odometry --once
```

**Shut down:** press `Ctrl+C` in Terminal 1. The "process has died" lines that follow are normal.

---

## 9. Working with Git (team workflow)

### Rules

1. **Nobody pushes directly to `main`.** Work happens on branches and merges through pull requests.
2. **One branch per task**, named `firstname/short-task-name`, for example `anita/maze-generator`.
3. **Small, frequent pull requests.** Merge every day or two. Long-lived branches cause painful conflicts.
4. **Work only inside your own package folder.** If you need a change somewhere else, open an issue or ask the owner.
5. **Protected files:** `README.md`, `docs/interfaces.md` and `nidar.repos` are changed only by the team lead, or through a pull request the team lead approves.
6. **Never commit** `build/`, `install/`, `log/`, rosbags, tlogs or other large files. The `.gitignore` covers most of them.
7. **Large meshes** (more than a few MB) go through Git LFS.

### Daily routine

1. Get the latest code: switch to `main` and pull.
2. Create your branch for the task.
3. Work, then commit small changes with clear messages (for example `add frontier clustering`, not `update`).
4. Push your branch.
5. Open a pull request on GitHub, describe what changed and how you tested it, and request review.
6. After it is merged, delete the branch and start a new one for the next task.

### Commit message tips

- Start with a verb: add, fix, remove, update.
- Describe what changed, not how long it took.
- One logical change per commit.

### Issues and milestones

- Every task is a **GitHub Issue** with one assignee.
- Two milestones: **Demo** and **Final (Dec 31, 2026)**.
- When you start a task, comment on it. When you are blocked, say so in the issue.

---

## 10. Interface contract (draft)

All packages talk through standard ROS 2 topics. This is the first draft. The final version lives in `docs/interfaces.md`, and changes require a pull request.

### Coordinate frames

| Frame | Meaning |
|---|---|
| `map` | Fixed world frame produced by SLAM |
| `odom` | Smooth local frame from odometry |
| `base_link` | Centre of the drone body |
| `laser` | The LiDAR |

Conventions: **metres, seconds, radians.** X forward, Y left, Z up (ROS REP 103).

### Topics

| Topic | Message type | From | To |
|---|---|---|---|
| `/scan` | `sensor_msgs/LaserScan` | LiDAR (simulated or real) | `nidar_mapping` |
| `/map` | `nav_msgs/OccupancyGrid` | `nidar_mapping` | exploration, tagging, GCS |
| `/odom` | `nav_msgs/Odometry` | flight stack or mapping | exploration |
| `/tf`, `/tf_static` | `tf2_msgs/TFMessage` | mapping, flight stack | everyone |
| `/plan` | `nav_msgs/Path` | `nidar_exploration` | GCS |
| `/cmd_vel` | `geometry_msgs/Twist` | `nidar_exploration` | `nidar_flight_bridge` |
| `/camera/image` | `sensor_msgs/Image` | camera | tagging, GCS |
| `/survivors` | custom (to be defined) | `nidar_tagging` | GCS |
| `/mission_status` | to be defined | all | GCS |

The current simulation already publishes `/odometry`, `/imu`, `/camera/image`, `/camera/camera_info` and `/tf`. We will decide whether to rename `/odometry` to `/odom` when we integrate.

### Grid

Rooms are 2 m x 2 m and corridors are 1 m wide. The grid cell size for survivor tagging will be decided with the maze builder and recorded in `docs/interfaces.md`.

---

## 11. Naming and coding standards

- **Package and folder names:** lowercase with underscores, starting with `nidar_`. No spaces or capital letters.
- **Python:** follow PEP 8. Use clear names. Add a short docstring to every function.
- **C++:** follow ROS 2 conventions.
- **Topics and parameters:** lowercase with underscores.
- **No hard-coded paths** like `/home/anita/...`. Use ROS 2 package paths or parameters.
- **No hard-coded constants** scattered through the code. Put tuning values (speeds, distances, thresholds) in a config file.
- **Logs:** use ROS 2 logging, not `print`, inside nodes.
- **Test before you push:** the package builds, and your node runs in the simulator.

---

## 12. Hardware plan

This is the current plan. It can change. Check issues for the latest.

| Part | Current choice | Notes |
|---|---|---|
| Airframe | Custom, about 3 kg | Under the 10 kg limit |
| Motors and props | DYS 2807 1300KV with 7-inch propellers | Prop guards required |
| Flight controller | H7-based AIO board (candidates: MicoAir743 AIO, Kakute H7 with Tekko32) | Running ArduPilot |
| Onboard computer | Jetson Orin Nano | Powered separately from the motors |
| LiDAR | 2D LiDAR (YDLIDAR G2), servo-mounted | Under the drone |
| Cameras | One RGB camera and one thermal camera, facing down | Only one RGB camera is allowed |
| Video link | VTX and VRX with a camera, bought from Indian vendors | To display on a laptop or monitor |
| Data link | Non-Wi-Fi radio | The mission rules restrict external networks |
| Indoor positioning | Optical flow and downward rangefinder, plus SLAM pose | No GPS and no compass |
| Safety | Emergency stop and abort, plus the required failsafes | See section 2 |

---

## 13. Timeline and milestones

| Period | Goal |
|---|---|
| Demo week (Dec 7 to 11, 2026) | Show: drone flying in simulation, the ground bot mapping the maze, the planner on a saved map. No promise of full integration. |
| Dec 11 to 18 | Maze world in Gazebo, simulated LiDAR on the drone, SLAM running in simulation. |
| Dec 18 to 25 | Exploration and planner driving the simulated drone. Jetson running the stack against the simulator. |
| Dec 25 to 31 | Full simulated mission runs, timing against the 30-minute limit, failsafes, final cleanup. |

A fully autonomous real flight by Dec 31 depends on the hardware being ready. The simulation mission and the ground-bot demo are the safe targets.

---

## 14. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Drone does not appear in Gazebo. Terminal shows `Unable to find uri[package://ardupilot_gazebo/...]`. `robot_state_publisher` dies. | `ardupilot_gazebo` does not add its share folder to the resource path. | Add `.../install/ardupilot_gazebo/share` to `GZ_SIM_RESOURCE_PATH` and set `SDF_PATH` equal to it. Open a new terminal and launch again. |
| MAVProxy connects but there is no telemetry or takeoff does nothing. | Port 14550 has a conflict. | Use `udp:127.0.0.1:14551`. |
| Gazebo window crashes or is blank in the VM. | No 3D acceleration. | Turn on 3D acceleration in VM settings. As a last resort, run `export LIBGL_ALWAYS_SOFTWARE=1` before launching (slow). |
| `apt` shows 404 errors. | Stale package list. | `sudo apt update`, then retry. |
| `mavproxy.py: command not found`. | `~/.local/bin` is not on `PATH`. | Add it to `PATH` in `~/.bashrc`. |
| `microxrceddsgen` cannot access a jar file. | The Gradle build failed, often because of Java 21. | Use Java 17 (`JAVA_HOME` set to it) and run `./gradlew assemble` again. |
| `colcon build` fails in `ardupilot_sitl` with a missing Python module. | Missing Python package. | `pip3 install --user <module>` and rebuild. |
| `vcs import` stalls on `ardupilot`. | Slow or interrupted connection. | Stop it, delete the half-downloaded folder, and run `git clone --depth 1 --recursive` for that repository. |
| `gz sim --version` shows 6.x. | Fortress is installed instead of Harmonic. | Redo step 3 of the install. |
| Simulation looks frozen. | Gazebo is paused. | Click play at the bottom left of Gazebo. |
| `Unable to arm` messages in MAVProxy. | Pre-arm checks not finished. | Wait 30 seconds after launch and try again. |
| Script waits forever on "Waiting for heartbeat". | MAVProxy still holds the port. | Type `exit` in MAVProxy before running the script. |
| `colcon` says a package was overridden from the underlay. | Same package exists in the system install. | Usually harmless. If it causes build errors, remove the system version (for example the apt `ros-humble-ros-gz*` packages). |

If your problem is not here, open a GitHub issue with: what you ran, the full error text, and your `ROS_DISTRO` and `gz sim --version` output.

---

## 15. Learning resources

Learn in this order.

1. **Linux terminal and Git basics.** Practice clone, branch, commit, push, pull request.
2. **ROS 2 fundamentals.** The official ROS 2 Humble tutorials: Beginner CLI tools, Beginner client libraries, and tf2.
3. **Coordinate frames.** Read ROS REP 103 and REP 105. Most integration bugs are frame mistakes.
4. **Gazebo.** The tutorials on gazebosim.org: building a robot, worlds in SDF, sensors.
5. **ArduPilot with ROS 2 and Gazebo.** The ArduPilot developer documentation pages on ROS 2 and on non-GPS navigation.
6. **MAVLink and pymavlink.** The mavlink.io guide and pymavlink examples.
7. **SLAM.** The `slam_toolbox` README, plus Cyrill Stachniss's SLAM lectures on YouTube.
8. **Frontier exploration and planning.** Papers and repositories on frontier-based exploration, plus the Nav2 documentation.
9. **Computer vision.** OpenCV tutorials, and the Ultralytics YOLO documentation.
10. **Theory.** *Probabilistic Robotics* by Thrun, Burgard and Fox, when you want the math.

---

## 16. Glossary

| Term | Meaning |
|---|---|
| **ROS 2** | Robot Operating System 2. Software framework where programs ("nodes") communicate through "topics". |
| **Node** | One running ROS 2 program. |
| **Topic** | A named channel that nodes publish or subscribe to. |
| **colcon** | The tool that builds ROS 2 workspaces. |
| **Gazebo** | The 3D physics simulator. |
| **SDF** | Simulation Description Format. The file format for Gazebo models and worlds. |
| **ArduPilot** | Open-source flight controller software. |
| **SITL** | Software In The Loop. Runs ArduPilot on a computer instead of a flight controller. |
| **MAVLink** | The messaging protocol between flight controller and ground station. |
| **MAVProxy** | A command-line ground station for MAVLink. |
| **GCS** | Ground Control Station. The laptop that shows the map, video and status. |
| **GUIDED mode** | ArduPilot mode where the drone follows commands from a computer. |
| **SLAM** | Simultaneous Localisation and Mapping. Building a map while working out your position on it. |
| **Occupancy grid** | A map made of cells, each marked free, occupied or unknown. |
| **Frontier** | The boundary between explored free space and unknown space. |
| **TF / tf2** | The ROS system that tracks coordinate frames and the transforms between them. |
| **EKF** | Extended Kalman Filter. ArduPilot's position and attitude estimator. |
| **LiDAR** | A sensor that measures distances with a laser. |
| **VTX / VRX** | Video transmitter and receiver. |
| **Jetson Orin Nano** | The small onboard computer that runs our autonomy software. |

---

## Questions or problems?

1. Check [Troubleshooting](#14-troubleshooting).
2. Search the existing GitHub issues.
3. Open a new issue with the full error text.
4. For anything urgent, message the team lead.
