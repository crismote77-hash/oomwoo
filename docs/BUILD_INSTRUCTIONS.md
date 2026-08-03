# Build and Simulation Instructions

The repository's executable simulation is maintained in the sibling `oomwoo-gazebo` checkout. The documented development path uses Docker rather than a native ROS installation.

## Documented target environment

- Docker Engine with the `makerspet/oomwoo:jazzy-dev` image
- ROS 2 Jazzy
- Gazebo Harmonic / gz-sim8
- RViz 2, colcon, ros_gz bridge
- Gazebo Sensors `gpu_lidar` with Mesa software rendering for headless execution

## Build the simulator

```bash
export OOMWOO_GAZEBO_DIR="${OOMWOO_GAZEBO_DIR:-$HOME/projects/oomwoo-gazebo}"
docker pull makerspet/oomwoo:jazzy-dev
docker run --rm -it \
  -v "$OOMWOO_GAZEBO_DIR:/workspace/src/oomwoo_gazebo" \
  makerspet/oomwoo:jazzy-dev bash
```

Inside the container:

```bash
source /opt/ros/jazzy/setup.bash
cd /workspace
colcon build --symlink-install
source install/setup.bash
```

The `oomwoo_recovery_safety` package is nested in the simulator repository and can be built from its own source mount if colcon does not discover it from the parent source path.

## Headless smoke test

```bash
export MESA_GL_VERSION_OVERRIDE=3.3
export LIBGL_ALWAYS_SOFTWARE=1
gz sim -s -r --headless-rendering \
  install/oomwoo_gazebo/share/oomwoo_gazebo/worlds/living_room.sdf
```

Run the simulator launch/bridge in the same container and verify `/scan`, `/odom`, `/tf`, `/bumper_left`, and `/bumper_right`. The expected LiDAR frame is `base_scan`; odometry must provide `odom` to `base_footprint`.

These checks are acceptance expectations, not captured results. Phase 1 must record the exact simulator commit, image digest, commands, and observed outputs before marking them verified in `SIMULATION_EVIDENCE_MATRIX.md`.

The default Jazzy image does not include `gz-sim-cpu-lidar-system`. Do not use the old CpuLidar source-build instructions unless building and validating a complete compatible Gazebo overlay.

For a complete cross-machine clone, branch, verification, and Phase 1 continuation
procedure, see [DEVELOPMENT_HANDOFF.md](DEVELOPMENT_HANDOFF.md).
