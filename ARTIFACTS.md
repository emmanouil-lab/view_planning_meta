# Artifacts

The original workspace contained important files outside `src/`. They are
vendored here so another developer can reconstruct the same workspace shape.

| Vendored path | Restore location | Notes |
| --- | --- | --- |
| `docs/WORKSPACE_README.md` | `README.md` at workspace root | Full project runbook from the handoff machine. |
| `docs/catkin_profile_default_config.yaml` | Reference only | Captures C++14, Release, linked devel, and the `mrs_uav_gazebo_simulation` blacklist. |
| `devcontainer/` | `.devcontainer/` at workspace root | Recommended ROS Noetic development container. |
| `artifacts/yolo26n.pt` | `yolo26n.pt` at workspace root | YOLO model used by detector scripts that default to this path. |

Large build outputs, logs, devel spaces, and runtime flight records are not
vendored. Rebuild them locally.
