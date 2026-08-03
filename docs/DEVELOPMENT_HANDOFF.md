# Development Handoff

This guide moves the Phase 0 documentation checkpoint and the linked simulator to another machine without relying on host-specific paths or private agent state.

## Published repositories and branches

Parent documentation repository:

- Fork: <https://github.com/crismote77-hash/oomwoo>
- Checkpoint branch: `docs/phase0-safe-motion-checkpoint`
- Upstream: <https://github.com/makerspet/oomwoo>

Simulator repository:

- Fork: <https://github.com/crismote77-hash/oomwoo_gazebo>
- LiDAR compatibility branch: `fix/gpu-lidar-harmonic-docker`
- Frozen LiDAR commit: `eac7b2b6ca8d71f5a20a81cbf24a9289a7fa367d`
- Upstream PR: <https://github.com/alvarosamudio/oomwoo_gazebo/pull/1>

The LiDAR PR remains intentionally narrow. Do not add Phase 1 regression commits to it.

## 1. Install the minimum tools

Install Git, Docker Engine, and GitHub CLI. Authenticate only if you need to push:

```bash
gh auth login
gh auth setup-git
```

Both repositories are public, so authentication is not required for cloning.

## 2. Clone the exact work branches

```bash
mkdir -p "$HOME/projects"
cd "$HOME/projects"

git clone \
  --branch docs/phase0-safe-motion-checkpoint \
  --single-branch \
  https://github.com/crismote77-hash/oomwoo.git

git clone \
  --branch fix/gpu-lidar-harmonic-docker \
  --single-branch \
  https://github.com/crismote77-hash/oomwoo_gazebo.git \
  oomwoo-gazebo

export OOMWOO_DIR="$HOME/projects/oomwoo"
export OOMWOO_GAZEBO_DIR="$HOME/projects/oomwoo-gazebo"
```

Verify the simulator bytes:

```bash
cd "$OOMWOO_GAZEBO_DIR"
test "$(git rev-parse HEAD)" = "eac7b2b6ca8d71f5a20a81cbf24a9289a7fa367d"
```

## 3. Verify the Phase 0 documentation checkpoint

```bash
cd "$OOMWOO_DIR"
git status --short --branch
git diff --check HEAD^
git grep -nE \
  'maintainer decision required|not yet resolved values|hold the last setpoint|/oomwoo/dock/final_cmd_vel' \
  -- '*.md' || true
```

Read these files first:

1. `AGENTS.md`
2. `docs/adr/0001-safe-motion-contract-v1.md`
3. `docs/SIMULATION_EVIDENCE_MATRIX.md`
4. `docs/SOFTWARE_INTERFACES.md`
5. `docs/BUILD_INSTRUCTIONS.md`

The checkpoint resolves the Phase 0 design fields. It does **not** claim that the arbiter, health monitor, MCU firmware, terminal latch, stop timing, bumper event, or physical braking behavior has been verified.

## 4. Build in Docker

```bash
docker pull makerspet/oomwoo:jazzy-dev

docker run --rm -it \
  -e MESA_GL_VERSION_OVERRIDE=3.3 \
  -e LIBGL_ALWAYS_SOFTWARE=1 \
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

Do not enable `set -u` before sourcing ROS or colcon setup scripts.

## 5. Continue with Phase 1 without expanding the LiDAR PR

Until the LiDAR PR is merged, create a separate stacked branch from the frozen LiDAR branch:

```bash
cd "$OOMWOO_GAZEBO_DIR"
git switch fix/gpu-lidar-harmonic-docker
git switch -c phase1/headless-regression
```

Phase 1 should add one versioned headless regression entry point that emits an explicit `PASS` or `FAIL` and records:

- simulator and parent commit IDs;
- Docker image and digest;
- ROS 2 and Gazebo versions;
- exact world and commands;
- build, xacro, spawn, and launch results;
- received `/scan` and `/odom` samples;
- `odom` to `base_footprint` TF evidence;
- bumper publisher existence separately from induced contact events;
- fatal/plugin-load errors;
- machine-readable metrics and test output.

Keep generated logs, workspaces, maps, containers, and host display configuration out of Git. Attach run artifacts to the PR or an external evidence store and update `docs/SIMULATION_EVIDENCE_MATRIX.md` only from those artifacts.

## 6. Publish future work

Push parent-document changes to the parent fork and simulator changes to the simulator fork:

```bash
# Parent repository
cd "$OOMWOO_DIR"
git remote add upstream https://github.com/makerspet/oomwoo.git 2>/dev/null || true
git push -u origin HEAD

# Simulator repository
cd "$OOMWOO_GAZEBO_DIR"
git push -u origin phase1/headless-regression
```

Open a separate simulator PR for Phase 1. If PR 1 is still open, state explicitly that the Phase 1 PR is stacked on it; rebase onto upstream `main` after PR 1 merges.
