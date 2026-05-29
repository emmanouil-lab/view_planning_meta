# Package Map

## Core Project Packages

| Path | Package | Purpose |
| --- | --- | --- |
| `view_path_planner` | `view_planning` | Main C++ next-best-view planner. |
| `rtabmap_runner` | `rtabmap_runner` | RTAB-Map, point cloud, and Voxblox ESDF launch setup. |
| `drone_control` | `drone_control` | MRS motion bridges, loop motion, yaw mixing, and record/replay helpers. |
| `onboard_detector` | `onboard_detector` | Dynamic object detector and bbox publisher. |
| `iglov` | `iglov` | Legacy/current IGLOV local view planner kept for compatibility. |
| `path_planner/mav_active_3d_planning` | active 3D planning packages | Experimental active 3D planner integration. |

## Simulation And Worlds

| Path | Purpose |
| --- | --- |
| `mrs_uav_gazebo_simulation` | MRS/PX4/Gazebo simulation sessions and UAV model source. |
| `mrs_gazebo_common_resources` | Common Gazebo worlds, models, and plugins. |
| `Dataset-of-Gazebo-Worlds-Models-and-Maps` | Pruned dataset world/model assets used by the project. |
| `hospital_dynamic_benchmark_pkg` | Dynamic actor benchmark layer for hospital-world tests. |
| `aws-robomaker-hospital-world` | AWS RoboMaker hospital world source. |

## Build And Runtime Dependencies

| Path | Purpose |
| --- | --- |
| `voxblox` | Voxblox mapping, messages, ROS interface, and RViz plugin. |
| `mav_comm` | MAV message packages. |
| `mav_trajectory_generation` | Polynomial MAV trajectory tools and visualization. |
| `minkindr`, `minkindr_ros` | Transform/math libraries and ROS conversions. |
| `mrs_msgs` | MRS message definitions. |
| `catkin_simple`, `eigen_catkin`, `eigen_checks`, `gflags_catkin`, `glog_catkin`, `nlopt`, `protobuf_catkin`, `catkin_grpc`, `yaml_cpp_catkin` | Catkinized third-party dependencies. |
