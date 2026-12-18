# EE545 MuSHR Workspace

This repository is a ROS 1 catkin workspace for the EE545 MuSHR coursework. It
contains shared support code, assignment packages, and a final autonomous
driving project.

## Packages

| Package | Contents |
|---|---|
| [`ee545`](ee545/README.md) | Shared ROS utilities, maps, simulator launch files, and shell helpers |
| `introduction` | Introductory ROS/MuSHR exercises, launch files, and tests |
| `localization` | Assignment 2: estimate the car's pose from motion and LiDAR |
| `control` | Assignment 3: follow a supplied path with steering and speed commands |
| `planning` | Assignment 4: find collision-free routes for the car |
| `agent` | Final project: interpret a mission and coordinate perception, planning, and driving |

The assignment repositories `agent`, `control`, `localization`, and `planning`
are Git submodules. They are private repositories, so your GitHub account must
have access to clone them.

## What the robotics packages do

### Localization

The car needs an estimate of its position and heading on the map. The
`localization` package implements a particle filter: it propagates many
candidate poses using the car's speed and steering measurements, scores those
poses against LiDAR scans and the occupancy map, then resamples the particles
to concentrate on likely locations. An initial pose can be supplied through
RViz. The node publishes the inferred pose, particles for visualization, and
the map-to-odometry transform used by other ROS nodes.

### Control

The `control` package turns a path (a sequence of car poses) into steering and
speed commands. Its ROS node accepts paths through the `FollowPath` service,
uses the current car pose to track the path, and publishes Ackermann drive
commands to the vehicle command multiplexer. Available path trackers include
pure pursuit, a PD-style controller, and model predictive control (MPC). MPC
simulates candidate steering choices with the car's motion model and favors
rollouts that stay clear of obstacles while approaching the reference path.
Control follows a path; it does not decide which route to take.

### Planning

The `planning` package answers the route question: how can the car get from its
current pose to a requested goal without crossing occupied map cells? The ROS
planner represents a state as position plus heading (SE(2)), samples
collision-free states to build a probabilistic roadmap, and connects them with
curvature-constrained Dubins paths. A* searches the roadmap, checking edges for
collisions as needed; an optional shortcutting pass removes unnecessary
detours. The resulting path is sent to the control package's `FollowPath`
service. This separates route selection from low-level path tracking.

### Agent

The `agent` package is the mission-level application. A language model receives
the mission, available stations and zones, and the result of its previous
action, then chooses one tool at a time:

- `go_to` requests travel to a station, using the planner and controller.
- `look` captures the camera view so the model can read a mission sign.
- `avoid` and `reopen` update which named zones the planner must keep out of.
- `report` ends the mission with a result.

The car-side `agent_service` connects these tools to ROS: it tracks mission
legs, obtains the car pose, plans around active zone closures, calls the path
controller, captures camera images, and records run logs. It also monitors
operator dead-man input and the laptop connection so it can pause or stop
driving safely. A planner service can run on a laptop to speed up route
searches; the car can plan locally when that service is unavailable.

### How the pieces fit together

For autonomous travel, localization supplies the current map pose, planning
finds a feasible route to the goal, and control follows that route. The agent
sits above these components: it decides which station or observation is needed
next, and can change the routes by marking zones as avoided. In short:
**localization estimates where the car is; planning chooses where it should
go; control drives it there; the agent decides what to do next.**

## Clone and build

Place the repository in a catkin workspace's `src` directory and fetch its
submodules:

```bash
mkdir -p ~/mushr_ws/src
cd ~/mushr_ws/src
git clone --recurse-submodules https://github.com/jasonihow/EE545.git
```

The workspace depends on MuSHR packages supplied by a separate dependency
workspace. Source that workspace along with ROS before building. The lab setup
uses ROS Noetic:

```bash
source /opt/ros/noetic/setup.bash
# Source your existing MuSHR dependency workspace here.
cd ~/mushr_ws
catkin build
source devel/setup.bash
```

For example, to start the default simulator and map after building:

```bash
roslaunch ee545 teleop.launch
```

See the [`ee545` README](ee545/README.md) for shared utilities, map selection,
and launch arguments. The descriptions above are intended to explain the
private assignment submodules even when their individual repositories are not
accessible.

## Running tests

Coursework packages with tests provide ROS unit or integration tests. Run all
configured tests from the catkin workspace:

```bash
catkin test
```

To test one package, specify its name:

```bash
catkin test introduction
```

<details>
<summary>Advanced Test Usage</summary>

`catkin test` provides a summary of all test results. For detailed output from
one package, run:

```bash
roscd introduction
catkin run_tests --no-deps --this
```

For ROS-based tests that start nodes, use `rostest` with the test launch file:

```bash
rostest introduction pose_listener.test --text
```

For a plain Python unit test, run the file directly:

```bash
python3 $(rospack find introduction)/test/norms.py
```

</details>

