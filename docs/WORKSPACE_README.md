# View Planning Workspace

This is the cleaned ROS Noetic workspace for the UAV view-planning project. It combines MRS Gazebo simulation, RTAB-Map mapping, Voxblox ESDF generation, the C++ next-best-view planner, onboard dynamic-object detection, and MRS control helpers.

The workspace has been reduced to the packages needed by the current pipeline plus their build/runtime dependencies. Old debug launch files, unused scripts, stale worlds, extra Gazebo model dumps, old devel spaces, and temporary logs were removed.

## Main Pipeline

The intended simulation stack is:

```text
MRS Gazebo + PX4 SITL
  -> RealSense front RGB-D camera
  -> RTAB-Map odometry/local map
  -> Voxblox ESDF
  -> view_planning_node
  -> /best_view_point
  -> drone_control yaw/motion helpers or active_3d_planning integration
```

The most important output of the view planner is:

```text
/best_view_point
```

## Important Packages

Core project packages:

```text
src/view_path_planner        C++ next-best-view planner package: view_planning
src/rtabmap_runner           RTAB-Map, point cloud, Voxblox ESDF launch setup
src/drone_control            MRS control bridges, loop motion, record/replay helpers
src/mrs_uav_gazebo_simulation MRS Gazebo/PX4 simulation source and tmux sessions
src/onboard_detector         Dynamic object detector and bbox publisher
src/iglov                    Legacy/current IGLov-related planner package kept for compatibility
```

World and simulation assets:

```text
src/mrs_gazebo_common_resources
src/Dataset-of-Gazebo-Worlds-Models-and-Maps
src/hospital_dynamic_benchmark_pkg
src/aws-robomaker-hospital-world
```

Build dependencies kept intentionally:

```text
src/voxblox
src/path_planner
src/mav_comm
src/mav_trajectory_generation
src/minkindr
src/minkindr_ros
src/mrs_msgs
src/catkin_simple
src/eigen_catkin
src/eigen_checks
src/gflags_catkin
src/glog_catkin
src/nlopt
src/protobuf_catkin
src/catkin_grpc
src/yaml_cpp_catkin
```

Do not delete these dependency folders unless you first confirm the focused build still passes.

## Kept Worlds

The workspace was pruned to the worlds used by this project:

```text
src/mrs_gazebo_common_resources/worlds/small_house.world
src/mrs_gazebo_common_resources/worlds/bookstore.world
src/mrs_gazebo_common_resources/worlds/factory.world
src/mrs_gazebo_common_resources/worlds/factory_dynamic_slam_fast.world
src/hospital_dynamic_benchmark_pkg/worlds/hospital_actor_benchmark2.world
```

The `one_drone_realsense` tmux session currently starts `small_house` by default.

### Gazebo Paths For Dataset Worlds

The `small_house` and `factory` worlds use models from
`Dataset-of-Gazebo-Worlds-Models-and-Maps`. If Gazebo cannot spawn one of these
worlds or reports missing `model://...` resources, export the model/resource
paths before launching Gazebo.

From the workspace root:

```bash
WS="$(pwd)"

export GAZEBO_MODEL_PATH="$WS/src/Dataset-of-Gazebo-Worlds-Models-and-Maps/worlds/small_house/models:$WS/src/Dataset-of-Gazebo-Worlds-Models-and-Maps/worlds/factory/models:$GAZEBO_MODEL_PATH"

export GAZEBO_RESOURCE_PATH="$WS/src/Dataset-of-Gazebo-Worlds-Models-and-Maps/worlds/small_house:$WS/src/Dataset-of-Gazebo-Worlds-Models-and-Maps/worlds/factory:$GAZEBO_RESOURCE_PATH"
```

If the workspace is not located at `/workspaces/View_planning_ws`, do not use a
hardcoded path. Set `WS` to the actual workspace root:

```bash
WS="/path/to/View_planning_ws"
```

The prepared `one_drone_realsense/env.sh` session file already configures the
Gazebo paths used by that tmux session. The commands above are mainly for manual
Gazebo launches or a new machine setup.

## Environment

This workspace is expected to run in the provided devcontainer or another ROS Noetic environment with MRS/PX4 dependencies installed.

Useful shell setup:

```bash
source /opt/ros/noetic/setup.zsh
source devel/setup.zsh
```

Use `.bash` instead of `.zsh` if your shell is Bash:

```bash
source /opt/ros/noetic/setup.bash
source devel/setup.bash
```

If MAVROS GeographicLib datasets are missing on a new machine, run:

```bash
sudo ./src/install_geographiclib_datasets.sh
```

## Build

The current catkin profile uses:

```text
C++ standard: C++14
Build type:   Release
Devel layout: linked
Skiplisted:   mrs_uav_gazebo_simulation
```

`mrs_uav_gazebo_simulation` is kept as a source/runtime simulation package, but is skiplisted in this workspace profile because the active focused build does not require compiling it.

Build the main working set:

```bash
catkin build view_planning rtabmap_runner drone_control onboard_detector active_3d_planning_app_reconstruction iglov
source devel/setup.zsh
```

The last verified focused build completed with:

```text
All 31 packages succeeded
Warnings: None
Failed: No packages failed
```

## Run: MRS Simulation

Preferred prepared session:

```bash
cd src/mrs_uav_gazebo_simulation/ros_packages/mrs_uav_gazebo_simulation/tmux/one_drone_realsense
./start.sh
```

The `start.sh` script sources the session environment, starts `tmuxinator` with `session.yml`, and attaches to the `simulation` tmux session. This session starts ROS core, Gazebo, MRS control stack, and spawns one X500 UAV with a front RealSense sensor. Some planning panes are intentionally commented in `session.yml`; run the planner stack manually while testing, or uncomment them when the startup timing is stable.

Manual Gazebo launch example:

```bash
roslaunch mrs_uav_gazebo_simulation simulation.launch world_name:=small_house gui:=false
```

Manual spawn example:

```bash
rosservice call /mrs_drone_spawner/spawn \
  "1 --x500 --enable-ground-truth --enable-rangefinder --enable-realsense-front image_width:=640 image_height:=480 --pos 7.5 -3.5 0.2 3.14"
```

## Run: Mapping And ESDF

After the UAV and camera topics are alive:

```bash
roslaunch rtabmap_runner sim_rtabmap_mrs.launch
```

Important outputs:

```text
/rtabmap/odom
/rtabmap/odom_local_map
/points
/esdf_server/esdf_map_out
/tf
/tf_static
```

## Run: View Planner

After RTAB-Map local map and Voxblox ESDF are publishing:

```bash
roslaunch view_planning view_point_planner.launch
```

Check:

```bash
rostopic echo /best_view_point
```

The planner intentionally keeps only a small set of visualization topics. Removed timing/debug logs and extra visualization publishers should not be re-added unless they are needed for a specific debug workflow.

## Drone Flight Modes

The `drone_control` package is the package used to command/fly the UAV from this workspace. There are three practical flight modes:

### 1. Predefined Motion + Planner Yaw

Use this when you want the UAV to fly a predefined loop trajectory while the view planner controls yaw through `/best_view_point`.

```bash
roslaunch drone_control mrs_planner_loop.launch
```

It publishes:

```text
/uav1/control_manager/trajectory_reference
```

Make sure no other node is publishing to the same MRS command topic at the same time.

### 2. Recorded Manual Trajectory Replay

Use this when you want to first fly the UAV manually with joystick/keyboard, record the trajectory, and then replay the same motion later.

Record:

```bash
roslaunch drone_control record_mrs_flight.launch run_name:=manual_01
```

Replay the recorded motion:

```bash
roslaunch drone_control replay_mrs_flight.launch \
  input_file:=/workspaces/View_planning_ws/flight_records/manual_01/tf_pose.csv \
  mode:=reference \
  topic:=/uav1/control_manager/reference \
  frame_id:=uav1/local_origin
```

Replay recorded motion while `/best_view_point` controls yaw:

```bash
roslaunch drone_control replay_motion_with_planner_yaw.launch \
  input_file:=/workspaces/View_planning_ws/flight_records/manual_01/tf_pose.csv \
  best_view_topic:=/best_view_point
```

More details are in:

```text
src/drone_control/README_flight_record_replay.md
```

### 3. Active 3D Path Planner

The active 3D planning integration is kept and depends on `src/path_planner`:

```bash
roslaunch drone_control active_3d_planning_mrs.launch
```

This launch starts `active_3d_planning_app_reconstruction/reconstruction_planner_node`, adapts MRS odometry into the planner frame, and converts planner trajectories to MRS references.

This path planner is experimental in this workspace. It has not been tuned enough to be the main reliable flight mode, but it is useful for tests where random/exploratory trajectories are needed. It is separate from the C++ `view_planning_node` next-best-view workflow.

## Onboard Detector

`onboard_detector` contains the dynamic object detector used by the view planner.

The YOLO weight file is kept at the workspace root:

```text
yolo26n.pt
```

Do not delete it unless you also update the detector model path.

## Package Notes

`view_path_planner`
: Main C++ next-best-view planner. See `src/view_path_planner/README.md`.

`rtabmap_runner`
: Kept launch files are `sim_rtabmap_mrs.launch` and `rtabmap_record_d455.launch`. See `src/rtabmap_runner/README.md`.

`drone_control`
: MRS command bridges, loop planner-yaw mixer, record/replay utilities, and active 3D planning integration. See `src/drone_control/README.md`.

`mrs_uav_gazebo_simulation`
: MRS/PX4/Gazebo session and model source. The active tmux session is `one_drone_realsense`.

`path_planner`
: Needed by `drone_control/launch/active_3d_planning_mrs.launch`. Do not remove it if that launch must keep working.

`voxblox`
: Needed by RTAB-Map ESDF and `view_planning`.

## What Was Removed

The cleanup intentionally removed:

```text
unused debug scripts and launch files
old timing/performance instrumentation logs
extra visualization topics not used by the final planner output
stale Gazebo worlds and model dumps
old TurtleBot/Pedsim/CitySim/Realsense demo packages
old devel/build artifacts from previous branches
temporary ROS logs and Graphviz frame dumps
```

The current workspace should be easier to hand off, but it is still a research stack. After changing package dependencies, always run the focused build command above.

## Quick Troubleshooting

No `/best_view_point`:

```text
Check /rtabmap/odom
Check /rtabmap/odom_local_map
Check /esdf_server/esdf_map_out
Check TF between odom and uav1/front_rgbd/aligned_depth_to_color_optical
Check onboard detector bbox topics if dynamic behavior is expected
```

RTAB-Map has no RGB-D data:

```text
Check /uav1/front_rgbd/color/image_raw
Check /uav1/front_rgbd/aligned_depth_to_color/image_raw
Check /uav1/front_rgbd/aligned_depth_to_color/camera_info
Check /uav1/mavros/imu/data
```

UAV does not move:

```text
Check MRS control manager state
Check /uav1/estimation_manager/odom_main
Check the command topic used by the launch
Do not publish multiple command sources to /uav1/control_manager/reference or /uav1/control_manager/trajectory_reference
```

Gazebo model missing:

```text
Check the GAZEBO_MODEL_PATH entries in:
src/mrs_uav_gazebo_simulation/ros_packages/mrs_uav_gazebo_simulation/tmux/one_drone_realsense/env.sh
```

## Handoff Checklist

Before giving this workspace to the next developer:

```text
1. Open the devcontainer or source ROS Noetic.
2. Run the focused catkin build.
3. Start the one_drone_realsense session with ./start.sh.
4. Start RTAB-Map/Voxblox.
5. Start view_planning.
6. Confirm /best_view_point is publishing.
7. Run drone_control motion only after the UAV is ready.
```
