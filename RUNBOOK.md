# Runbook

The main simulation pipeline is:

```text
MRS Gazebo + PX4 SITL
  -> RealSense front RGB-D camera
  -> RTAB-Map odometry/local map
  -> Voxblox ESDF
  -> view_planning_node
  -> /best_view_point
  -> drone_control yaw/motion helpers or active_3d_planning integration
```

## Start Simulation

```bash
cd ~/View_planning_ws
source devel/setup.bash
cd src/mrs_uav_gazebo_simulation/ros_packages/mrs_uav_gazebo_simulation/tmux/one_drone_realsense
./start.sh
```

The prepared session starts ROS core, Gazebo, MRS control, and one X500 UAV
with a front RealSense sensor. It also exports the Gazebo model paths needed by
the pruned dataset worlds.

## Start Mapping And ESDF

After camera and odometry topics are alive:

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

## Start View Planner

```bash
roslaunch view_planning view_point_planner.launch
rostopic echo /best_view_point
```

## Fly With Planner Yaw

```bash
roslaunch drone_control mrs_planner_loop.launch
```

Only run one command source for the MRS reference topics at a time.

## Experimental Active 3D Planner

```bash
roslaunch drone_control active_3d_planning_mrs.launch
```

This path is kept for exploratory trajectory tests and is separate from the
main `view_planning_node` next-best-view workflow.
