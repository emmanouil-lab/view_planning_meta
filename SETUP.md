# Setup

These instructions assume Ubuntu 20.04 with ROS Noetic. The included
devcontainer is the recommended environment because it installs ROS, Gazebo,
catkin tools, RTAB-Map, Realsense support, MAVROS, and the C++/Python build
dependencies used by this workspace.

All repositories referenced by this handoff are private under `emmanouil-lab`.
Before cloning, make sure the developer has GitHub access to the organization or
to each repository, and authenticate either with `gh auth login` or a configured
SSH key.

## 1. Clone The Meta Repository

```bash
mkdir -p ~/View_planning_ws/src
cd ~/View_planning_ws/src
git clone -b handoff/view-planning-workspace https://github.com/emmanouil-lab/view_planning_meta.git
```

For SSH:

```bash
git clone -b handoff/view-planning-workspace git@github.com:emmanouil-lab/view_planning_meta.git
```

## 2. Import The Workspace

```bash
cd ~/View_planning_ws/src
vcs import . < view_planning_meta/repos/view_planning_workspace_https.repos
```

Use `view_planning_workspace_ssh.repos` instead if the machine has GitHub SSH
access.

## 3. Restore Root-Level Assets

The original workspace had setup files and a YOLO model at the workspace root.
They are vendored in this metapackage so a fresh clone can be reconstructed.

```bash
cd ~/View_planning_ws
cp -r src/view_planning_meta/devcontainer .devcontainer
cp src/view_planning_meta/artifacts/yolo26n.pt yolo26n.pt
cp src/view_planning_meta/docs/WORKSPACE_README.md README.md
```

The catkin profile from the handoff machine is preserved at:

```text
src/view_planning_meta/docs/catkin_profile_default_config.yaml
```

Apply the same settings with `catkin config` after sourcing ROS.

## 4. Build Environment

Inside the devcontainer, or on a ROS Noetic host:

```bash
source /opt/ros/noetic/setup.bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y
catkin init
catkin config --cmake-args -DCMAKE_CXX_STANDARD=14 -DCMAKE_BUILD_TYPE=Release
catkin config --blacklist mrs_uav_gazebo_simulation
```

Build the focused working set:

```bash
catkin build view_planning rtabmap_runner drone_control onboard_detector active_3d_planning_app_reconstruction iglov
source devel/setup.bash
```

Use `setup.zsh` instead of `setup.bash` when running in zsh.

## 5. Expected Branches

Every repository in the manifests is pinned to:

```text
handoff/view-planning-workspace
```

If a package is missing, verify that the clone URL points at the
`emmanouil-lab` fork or newly created repository.
