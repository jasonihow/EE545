# EE545 MuSHR | E2 field notes

**Start here.** On the previous attempt, the model, planner and car service became reachable. One run passed the start-pose check, then failed on the first camera read. The last topic check returned no `image_raw` topics. Verify the camera stream and the pose at A before driving.

Use the **east** half for E2. The previous car IP was **10.18.4.90** and the course laptop IP was **10.18.4.70**. Update both if they change.

## 1. Car | two terminals in the same Docker container

**Car terminal 1 — hardware**

```bash
source /root/catkin_ws/devel/setup.bash
roslaunch mushr_base teleop.launch
```

**Car terminal 2 — camera check, then agent service**

```bash
source /root/catkin_ws/devel/setup.bash
rostopic list | grep image_raw
timeout 5s rostopic echo -n 1 --noarr /car/car/camera/color/image_raw | grep -E 'width|height'
```

Expect width **1280** and height **720**. If you see a different color topic, use its full name in the second command. If there is no topic or no frame, check the RealSense messages in car terminal 1. The camera is started by teleop. If the camera launch settings change, restart teleop and check the stream again.

```bash
roslaunch agent car.launch half:=east controller:=pp
```

If the camera topic differs from the expected path, compare it with `rosparam get /car/agent_service/camera_topic`. Update the `camera_topic` entry in `car.launch` and restart that launch if the paths differ.

## 2. Course laptop | three terminals

Run these lines in **each** laptop terminal before starting its node or script.

```bash
source /opt/ros/noetic/setup.bash
source ~/dependencies_ws/devel/setup.bash
source ~/mushr_ws/devel/setup.bash
export ROS_MASTER_URI=http://10.18.4.90:11311
export ROS_IP=10.18.4.70
```

| Terminal | Command | What to check |
|---|---|---|
| T1 | `roslaunch agent plan_server.launch half:=east` | Wait for `plan_server ready: east half`. |
| T2 | `roslaunch agent viz.launch half:=east` | The east map, station markers and car pose are visible. |
| T3 | `rosrun agent mission_setup.py E2` | This prints the card layout. Place cards A=3, B=11, C=21, D=28, E=30. Turn the other cards face down. |

Keep both car launches and T1–T2 running. If a laptop node was launched with `localhost:11311`, restart it after setting the car's ROS master address.

## 3. Verify startup and run E2

In **T3**, load the model credentials and check the ROS service:

```bash
source /etc/profile.d/ee545-model.sh
rosparam get /car/agent_service/remote_planner
rosservice list | grep -Fx /car/plan_server/plan
```

Both ROS checks should show `/car/plan_server/plan`. If there is a model authentication or connection error, test the laptop's model endpoint:

```bash
curl -sS --max-time 10 -H "Authorization: Bearer $AGENT_API_KEY" http://127.0.0.1:8000/v1/models
```

Expect JSON containing `Qwen/Qwen3.5-9B`.

Put the car at **east A**, facing the blue arrow. With R1 released, use **2D Pose Estimate** in RViz if needed. Drag from A's blue dot along the arrow and check that the car pose settles near A and the LiDAR scan aligns with the map. East A is at **(50.30, 11.90)**. If the estimate keeps drifting away, check `rosrun tf tf_echo map car/base_footprint`.

Have someone watch the car with the controller. Start the mission in **T3**:

```bash
rosrun agent run_mission.py --start A --mission E2
```

The first `look` should read `SOUTH PASSAGE CLOSED`. Hold **R1** to let the car drive once the route is ready. Release it to pause.

## 4. Save the run

Replace `RUN_ID` with the ID printed by the mission script. Run these on the **laptop**:

```bash
scp mushr@10.18.4.90:catkin_ws/agent_logs/RUN_ID.jsonl "$(rospack find agent)/runs/"
rosrun agent check_run.py RUN_ID --details
rosrun agent check_run.py RUN_ID --table --copy "$(rospack find agent)/writeup/runs"
```

For the Planning section, record the planning time from each `planned from ...` line in the car log and compare it with an E2 simulation run. Keep the laptop's run JSON and the car's JSONL together.
