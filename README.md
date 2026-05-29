# View Planning Workspace Meta Package

This repository is the handoff entry point for the UAV view-planning workspace.
It contains the ROS metapackage, workspace setup notes, reproducible `.repos`
manifests, and the small root-level assets that were not part of any source
package repository.

Clone this repository first, then import the rest of the workspace from one of
the manifests in `repos/`.

```bash
mkdir -p View_planning_ws/src
cd View_planning_ws/src
git clone -b handoff/view-planning-workspace https://github.com/emmanouil-lab/view_planning_meta.git
vcs import . < view_planning_meta/repos/view_planning_workspace_https.repos
```

The detailed setup flow is in [SETUP.md](SETUP.md). Runtime commands are in
[RUNBOOK.md](RUNBOOK.md), package ownership is summarized in
[PACKAGE_MAP.md](PACKAGE_MAP.md), and vendored assets are listed in
[ARTIFACTS.md](ARTIFACTS.md).
