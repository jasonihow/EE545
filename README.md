# EE545 MuSHR Workspace

This repository is a ROS 1 catkin workspace for the EE545 MuSHR coursework. It
contains shared support code, assignment packages, and a final autonomous
driving project.

## Packages

| Package | Contents |
|---|---|
| [`ee545`](ee545/README.md) | Shared ROS utilities, maps, simulator launch files, and shell helpers |
| `introduction` | Introductory ROS/MuSHR exercises, launch files, and tests |
| `localization` | Assignment 2: localization |
| `control` | Assignment 3: control |
| `planning` | Assignment 4: planning |
| [`agent`](agent/README.md) | Final project: a mission-running agent that plans routes and controls the car |

The assignment repositories `agent`, `control`, `localization`, and `planning`
are Git submodules. They are private repositories, so your GitHub account must
have access to clone them.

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
and launch arguments. The [agent README](agent/README.md) describes the final
project's mission tools and workflows.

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

