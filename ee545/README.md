# ee545

`ee545` is the shared ROS 1 support package in this MuSHR course workspace. It
provides reusable Python utilities, map assets, simulator launch configuration,
and shell helpers. The assignment algorithms and the final driving agent live
in the other packages; see the [workspace README](../README.md) for the
repository-wide test instructions.

## Workspace packages

| Package | Role |
|---|---|
| `ee545` | Shared ROS utilities, maps, and simulator support |
| `introduction` | Introductory ROS/MuSHR exercises, launch files, and tests |
| `localization` | Assignment 2 localization starter |
| `control` | Assignment 3 control starter |
| `planning` | Assignment 4 planning starter |
| `agent` | Final project: a mission-running agent that plans routes and controls the car |

The four assignment repositories are Git submodules. The `agent` package
documents its mission tools and workflows in its [README](../agent/README.md).

## Package contents

- `src/ee545/utils.py`: ROS geometry conversions; angle, pose, and particle
  helpers; map retrieval and world/map coordinate conversion; estimation
  errors; and a priority queue.
- `src/ee545/collector.py`: collectors for one ROS topic or approximately
  synchronized messages from several topics.
- `src/ee545/frechet.py`: discrete Fréchet distance for comparing curves.
- `maps/`: occupancy-grid image and YAML pairs for use with ROS `map_server`.
- `launch/teleop.launch`: starts the MuSHR simulator and map server using
  `mushr_sim`. The map is selected from the `map` argument, then the `MAP`
  environment variable, then the simulator sandbox map.
- `config/`, `env-hooks/`, and `scripts/`: the default RViz configuration and
  workspace shell helpers.

Import the shared Python helpers after sourcing the workspace:

```python
from ee545.collector import MessageCollector
from ee545.frechet import frdist
from ee545.utils import map_to_world, world_to_map
```

## Build and run

This repository is intended to be placed in a catkin workspace's `src`
directory and built alongside an existing workspace containing the MuSHR
dependencies. The lab setup uses ROS Noetic. The four submodules are private,
so the GitHub account cloning the repository must have access to them.

```bash
source /opt/ros/noetic/setup.bash
cd ~/mushr_ws/src
git clone --recurse-submodules https://github.com/jasonihow/EE545.git
cd ~/mushr_ws
# Source the workspace that provides your MuSHR dependencies, if needed.
catkin build
source devel/setup.bash
```

Start the default simulator and map with:

```bash
roslaunch ee545 teleop.launch
```

To select one of this package's maps:

```bash
roslaunch ee545 teleop.launch map:=$(rospack find ee545)/maps/small_basement.yaml
```

The launch file also accepts `car_name`, `fake_localization`, `initial_x`,
`initial_y`, `initial_theta`, and `teleop` arguments. Run the package tests
from the catkin workspace with:

```bash
catkin test
```
