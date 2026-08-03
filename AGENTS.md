# AGENTS.md — oomwoo

## Project orientation

OOMWOO is an open-source robot vacuum project. This repository is the source of truth for hardware/software architecture, interfaces, ADRs, RFCs, build guidance, and evidence requirements. The executable ROS 2 simulation lives in the separate `oomwoo-gazebo` repository.

## Canonical documentation

- Keep architecture claims aligned with `docs/ARCHITECTURE.md`.
- Keep ROS 2 and CPU/MCU interface claims aligned with `docs/SOFTWARE_INTERFACES.md`.
- Treat `docs/adr/0001-safe-motion-contract-v1.md` as the canonical Phase 0 safe-motion contract.
- Track design, implementation, verification, and blocked evidence separately in `docs/SIMULATION_EVIDENCE_MATRIX.md`.
- Write all public project documentation in English.
- Do not use `AGENTS.md`, local notes, prompts, or untracked logs as public evidence.

## Simulation source of truth

Use a separate checkout and set it explicitly:

```bash
export OOMWOO_GAZEBO_DIR="${OOMWOO_GAZEBO_DIR:-$HOME/projects/oomwoo-gazebo}"
```

Follow that checkout's `AGENTS.md` for simulator-specific work. The supported baseline is:

- Docker image: `makerspet/oomwoo:jazzy-dev`
- ROS 2 Jazzy
- Gazebo Harmonic / gz-sim8
- Gazebo `gz-sim-sensors-system` with URDF `gpu_lidar`
- Mesa software rendering for headless runs

The binary Jazzy image does not provide `gz-sim-cpu-lidar-system`; do not claim that `CpuLidar` works in the default image.

## Evidence rules

- Record the exact parent and simulator revisions, Docker image and digest, world, commands, timeout, and observed ROS topics for every accepted run.
- Distinguish publisher existence from a received topic sample and from an induced physical behavior.
- In particular, bumper publisher existence is not evidence that wall contact produced a valid bumper event.
- A configured topic, launch file, unit test, or local observation is not a versioned runtime result.
- Never promote design or implementation to `verified` without a tracked or externally attached reproducible artifact.
- Keep hardware/firmware timing unverified until measured on the target MCU and physical robot.

## Safe-motion rules

- Do not bypass the arbiter/filter ownership model defined in ADR-0001.
- Do not replay commands received before a fault, preemption, or rearming.
- Keep Nav2 and docking motion-inhibited until a later contract version defines their complete rosters and numeric limits.
- Hard safety, all-actuator inhibit, watchdog behavior, and terminal latching remain MCU responsibilities even when simulated on the CPU side.
- Existing direct `/cmd_vel` publishers are non-conforming and simulation-only until migrated and verified.

## Safe verification

Prefer Docker-based, headless, reproducible checks. Do not install ROS or Gazebo natively unless explicitly required. Do not enable `set -u` before sourcing ROS or colcon setup scripts. Do not commit generated workspaces, containers, logs, maps, host-specific display settings, `.hermes/`, or Python `__pycache__/` directories.

## Git and handoff

- Use a fork branch and pull request for upstream changes.
- Keep the existing LiDAR compatibility PR focused; do not append Phase 1 regression work to that branch.
- Start a separate branch for Phase 1 and use a stacked PR only while the LiDAR PR remains unmerged.
- Follow `docs/DEVELOPMENT_HANDOFF.md` when moving work to another machine.
