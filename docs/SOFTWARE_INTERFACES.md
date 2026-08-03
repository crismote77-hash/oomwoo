# OOMWOO ROS2 Software Interfaces

> Status: DRAFT. This is the shared, simulation-first interface contract. It
> records the names and types already present in the parent documentation and
> linked `oomwoo-gazebo` source; it does not turn an implementation or a topic
> publisher into proof of runtime behavior.

## Purpose and evidence vocabulary

Modules are swappable: consumers depend on public ROS 2 interfaces, not on
another module's private implementation. The contract is intentionally split
into three questions:

1. **Interface existence** — is the name, type, direction, and semantic owner
   specified by a source document or configuration?
2. **Publisher/implementation** — is there a bridge, plugin, launch path, or
   node that implements or advertises the interface?
3. **Behavior verification** — is there a tracked, version-bound runtime or
   test artifact for the behavior? A publisher existing is not evidence that a
   sensor produced a received sample or the intended physical event.

The phase scope and evidence ledger live in
[`SIMULATION_EVIDENCE_MATRIX.md`](SIMULATION_EVIDENCE_MATRIX.md).

## Naming and frame rules

- Public names are shown as root names, for example `/scan`. Relative names in
  launch files are acceptable only when they resolve to the same default root
  name.
- Use standard ROS 2 and Nav2 types before introducing an OOMWOO-specific type.
- Use SI units and REP-103 conventions. The architecture still leaves the
  `base_link` origin, reference plane, diameter, and height envelope open.
- Simulation-only Gazebo entity and collision names stay behind a simulation
  adapter; they are not hardware contracts.
- A new interface must document its producer, consumer, type, QoS expectation,
  and failure behavior in its contribution RFC and here.

## Frames

| Frame | Owner | Contract meaning | Evidence boundary |
|---|---|---|---|
| `map` | SLAM/localization | Global frame for SLAM, AMCL, Nav2, and saved maps. | The map publisher and localization behavior are not Phase 0 verified. |
| `odom` | Base odometry | Locally continuous odometry frame. | The simulator odometry configuration names `odom` to `base_footprint`; no tracked runtime result is claimed here. |
| `base_footprint` | Robot description / odometry | Planar navigation base frame. | Named by the simulator odometry plugin. |
| `base_link` | Robot description | Main robot body frame. | Geometry and origin remain open in `ARCHITECTURE.md`. |
| `base_scan` | Robot description | 2D LiDAR frame. | The simulator URDF `gpu_lidar` names this frame. |

## Baseline topic contracts

The implementation evidence below traces the linked simulator's
`config/gz_bridge.yaml`, `urdf/plugins.xacro`, launch files, and recovery node.
The behavior column deliberately does not fill gaps with assumptions.

| Topic | Interface existence | Publisher / implementation | Behavior verification |
|---|---|---|---|
| `/cmd_vel` | **implemented** — `geometry_msgs/msg/Twist`, ROS 2 command into the base. Teleop, Nav2, and recovery are named producers in this contract. | **implemented, non-conforming path** — `config/gz_bridge.yaml` maps ROS to Gazebo `cmd_vel`; the URDF diff-drive plugin consumes it. The current simulator recovery node publishes directly to `/cmd_vel`. | **design accepted; runtime blocked** — priority, freshness, preemption, and stop budgets are fixed by [ADR-0001](adr/0001-safe-motion-contract-v1.md). The current direct-publisher path remains headless-simulation-only until the arbiter/filter path has tracked runtime evidence. |
| `/scan` | **implemented** — `sensor_msgs/msg/LaserScan`, sensor stream from the 2D LiDAR in frame `base_scan`. | **implemented** — URDF `type="gpu_lidar"` publishes `scan`; the world uses `gz-sim-sensors-system`; the bridge maps Gazebo `scan` to ROS `/scan`. | **blocked** — no tracked, version-bound run artifact captures a received `/scan` sample. The source/configuration supports the publisher path only; complete mapping and obstacle-avoidance behavior are separate claims. |
| `/odom` | **implemented** — `nav_msgs/msg/Odometry`, base state in the `odom` frame. | **implemented** — Gazebo odometry publisher uses `odom_frame=odom`, `robot_base_frame=base_footprint`, and publishes `/odom`; the bridge maps `gz.msgs.Odometry`. | **blocked** — no tracked, version-bound run artifact captures a received `/odom` sample. Navigation-quality accuracy is not thereby accepted. |
| `/tf` | **implemented** — `tf2_msgs/msg/TFMessage`, pose transforms consumed by pose-aware modules. | **implemented** — the bridge maps Gazebo `tf`; the odometry plugin publishes `/tf`; `robot_state_publisher` receives the xacro-generated `robot_description`. | **blocked** — no tracked, version-bound run artifact captures `/tf` containing `odom` to `base_footprint`. Full `map` localization and every expected transform are separate claims. |
| `/joint_states` | **implemented** — `sensor_msgs/msg/JointState`, wheel joint state for the robot description and diagnostics. | **implemented** — the Gazebo joint-state publisher names `wheel_left_joint` and `wheel_right_joint`; the bridge maps `gz.msgs.Model` to ROS `/joint_states`. | **blocked** — the source set gives the publisher path but no captured sample or acceptance result for this topic. |
| `/map` | **implemented** — `nav_msgs/msg/OccupancyGrid`, global map for Nav2, cleaning, zones, and visualization. | **implemented** — the simulator includes `slam_toolbox` mapping configuration and Nav2 map/static-layer configuration; `map.yaml` is a map input/metadata file, not proof that a live `/map` publisher ran. | **blocked** — no source-documented `/map` sample, map-completeness result, or map-save/resume result is available in this lane. |
| `/bumper_left` | **implemented** — `ros_gz_interfaces/msg/Contacts` in the simulator; raw Gazebo contacts are behind a simulation adapter. | **implemented** — the URDF contact sensor and bridge map the left bumper topic; the recovery node subscribes to `Contacts`. | **implemented** for **publisher existence only** — source/configuration identifies a `Contacts` publisher. **blocked** for a received sample or physical contact event: no tracked run evidence proves that a collision produced a received, correctly filtered event. |
| `/bumper_right` | **implemented** — `ros_gz_interfaces/msg/Contacts` in the simulator; raw Gazebo contacts are behind a simulation adapter. | **implemented** — the URDF contact sensor and bridge map the right bumper topic; the recovery node subscribes to `Contacts`. | **implemented** for **publisher existence only** — source/configuration identifies a `Contacts` publisher. **blocked** for a received sample or physical contact event: no tracked run evidence proves that a collision produced a received, correctly filtered event. |

### `/cmd_vel` arbitration and failure behavior

`/cmd_vel` is the command surface, not an ownership claim for any one node.
The current sources name teleop, Nav2 velocity smoothing/collision monitoring,
and recovery as possible producers. The Nav2 configuration routes
`cmd_vel_smoothed` to `cmd_vel`; the simulator recovery node also publishes
directly to `cmd_vel`.

[ADR-0001](adr/0001-safe-motion-contract-v1.md) is the canonical
`safe_motion_contract/v1`. It permits only `manual_drive`, `recovery_test`, and
`manual_mapping`; Nav2 and docking remain motion-inhibited. Dedicated recovery,
teleop, docking, and Nav2 inputs feed one arbiter. MCU inhibit and software
health/e-stop gates outrank recovery, which outranks teleop; docking and Nav2
remain disabled in this version. Source commands expire after 150 ms, source
switches include a zero cycle, and cached commands cannot resume after
preemption or rearming. The accepted health-fault-to-inhibit budget is 170 ms
after the fault condition becomes true; implementation and timing evidence are
still blocked.

### `/scan` contract details

The simulator source fixes the implementation-facing details: `gpu_lidar`,
topic `scan`, frame `base_scan`, and the `gz-sim-sensors-system` world plugin.
The parent architecture describes LiDAR as a CPU-attached sensor. Sensor QoS
should use sensor-data QoS where configurable; no additional rate or QoS
requirement is promoted here beyond values present in simulator configuration.

### `/odom` and `/tf` contract details

The simulator odometry plugin is planar (`dimensions=2`) and names
`odom` → `base_footprint`; its configured publish frequency is an implementation
detail, not a project-wide acceptance target. `/tf` must be available to the
navigation graph, but the configuration is not a runtime result. A tracked
run artifact must record the `odom` → `base_footprint` transform before that
observation can be promoted to `verified`; `map` transforms require SLAM or
localization evidence.

### `/joint_states` contract details

The simulator source configures publication of the two wheel joints named by its URDF plugin.
Hardware is expected to map encoder-derived wheel state to this standard topic,
but the hardware bridge draft remains optional for `/odom` and does not define a
final encoder payload or rate.

### `/map` contract details

SLAM or a map server owns `/map`. Consumers may require late-joiner delivery;
the existing draft recommends transient-local durability where the producer
supports it. A placeholder map file or a Nav2 static-layer configuration is not
evidence of a live map publisher, complete mapping, or map-resume behavior.

### Bumper message and event adapter

The simulator bridge uses `ros_gz_interfaces/msg/Contacts`, whose contact list
is `contacts`; the current source uses per-contact `collision1`, `collision2`,
`positions`, `normals`, `depths`, and `wrenches`. A consumer treats a non-empty
contact list as an event only after filtering ground-plane contacts. The
simulator recovery implementation performs that filter by checking collision
names for `ground_plane`.

This is a simulation contract only. The hardware bridge draft names
`/oomwoo/io/bumper` as a future MCU-side bitfield or OOMWOO message, but the
final hardware message is an open decision. Do not silently substitute it for
`/bumper_left` or `/bumper_right`.

## Nav2 foundational interfaces (post-MVP)

These interfaces are reserved for the post-MVP foundational navigation scope;
they are not Phase 0-3 acceptance claims.

| Interface | Type / name source | Publisher / implementation | Behavior verification |
|---|---|---|---|
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose`, named by the current interface draft and `nav-localize` RFC. | **implemented** path — linked simulator `nav2.launch.py` includes `nav2_bringup`; its configuration includes the Nav2 BT navigator and navigation stack. | **blocked** — no source-documented goal send/result trace in this lane. |
| `/navigate_through_poses` | `nav2_msgs/action/NavigateThroughPoses`, named by the current interface draft and `nav-localize` RFC. | **implemented** path — provided by the same standard Nav2 bringup path; no OOMWOO-specific wrapper is defined. | **blocked** — no source-documented goal send/result trace in this lane. |
| Nav2 behavior server | Existing behavior names: `spin`, `backup`, `drive_on_heading`, `wait`; do not invent alternate endpoint names. | **implemented** path — linked simulator navigation configuration enables those Nav2 behavior plugins. | **blocked** — no runtime behavior result or safe arbitration evidence is recorded here. |
| Nav2 costmaps | Existing Nav2 local/global costmap surfaces; the configuration consumes `/scan` and uses `odom`/`map` frames. | **implemented** path — linked simulator navigation configuration defines local and global costmap plugins. | **blocked** — no costmap publication, obstacle response, or navigation acceptance result is recorded here. |
| Map saver | Existing Nav2 map-saver service/CLI surface; no OOMWOO-specific service name is added here. | **implemented** path — Nav2 map-saver configuration and SLAM map-saver settings exist in the linked simulator. | **blocked** — no saved-map artifact or resume test is recorded here. |

Actions must use the upstream Nav2 goal, result, and feedback definitions. A
module must record the exact action server discovery, goal, result, and failure
behavior in its evidence manifest; this document does not duplicate upstream
field layouts or invent an OOMWOO action wrapper.

## Recovery and status surfaces

The linked recovery implementation currently uses standard messages and these
source-defined relative names, which resolve to the root topics below:

| Interface | Type | Direction / purpose | Contract status |
|---|---|---|---|
| `/oomwoo/status` | `std_msgs/msg/String` | Recovery node to status consumers; JSON status includes the fields requested by the existing status draft. | **implemented** in the simulator recovery package; the project-wide status API remains open. |
| `/oomwoo/recovery/behavior_result` | `std_msgs/msg/String` | Behavior execution result into recovery; the current node accepts `succeeded` or `failed` forms. | **implemented** in the simulator recovery package; not a frozen project-wide action contract. |
| `/oomwoo/safety/e_stop` | `std_msgs/msg/Bool` | Safety request into the simulator recovery node. | **implemented** in the simulator recovery package; hardware MCU authority remains separate. |
| `/oomwoo/safety/cliff` | `std_msgs/msg/Bool` | Safety signal into the simulator recovery node. | **implemented** in the simulator recovery package; hardware transport is not finalized. |
| `/oomwoo/safety/wheel_drop` | `std_msgs/msg/Bool` | Safety signal into the simulator recovery node. | **implemented** in the simulator recovery package; hardware transport is not finalized. |
| `/oomwoo/safety/pickup` | `std_msgs/msg/Bool` | Pickup signal into the simulator recovery node. | **implemented** in the simulator recovery package; hardware transport is not finalized. |

The recovery RFC requires a bounded ladder and pause-and-alert terminal state.
[ADR-0001](adr/0001-safe-motion-contract-v1.md) fixes the numeric contract:
at most five steps and one ladder traversal per incident, a 6.0 s total deadline,
0.14 m/s linear and 0.9 rad/s angular caps, and anti-thrash pause after more than
three incidents in 120 s or a new incident within 2.0 s. These are accepted
design limits; headless and hardware behavior remain unverified.

## Stack health monitor draft

The health monitor is a design/RFC surface, not a verified implementation. Until
an OOMWOO message package exists, the current draft allows JSON over
`std_msgs/msg/String`:

| Interface | Producer | Consumer | Purpose / QoS contract |
|---|---|---|---|
| `/oomwoo/health/roster` | Task launch / job manager | Health monitor | Expected per-task components, marked critical or advisory; reliable, transient-local, depth 1. |
| `/oomwoo/health/component` | Safety-critical nodes | Health monitor | Work-path heartbeat with component id, health level, stamp, and optional detail; reliable, volatile. |
| `/oomwoo/health/stack` | Health monitor | Diagnostics / app layer | Aggregate state; reliable, transient-local, depth 1. |
| `/oomwoo/health/mcu_heartbeat` | Health monitor / bridge | MCU bridge | Forwarded only while all expected critical components are fresh and healthy; reliable, volatile. |

[ADR-0001](adr/0001-safe-motion-contract-v1.md) fixes the Phase 0 roster,
mode additions, receiver-side clock rules, freshness classes, 1.0 s arming
window, 50 Hz evaluation/output rate, 100 ms MCU soft-stop timeout, and bounded
10.0 s CPU-reset escalation. Empty, partial, duplicate, malformed, or
unauthorized rosters inhibit motion. Component and aggregate heartbeats must
come from completed work paths, not independent timers. These are accepted
design values; the health monitor, MCU response, and false-trip behavior remain
unverified.

## Hardware boundary

The architecture assigns all hard safety to the MCU, independent of Linux and
ROS 2: bumper, cliff, wheel-drop, current-limit, and CPU-watchdog reactions are
MCU responsibilities. The CPU may request motion and report state through the
custom serial bridge, but it never directly owns motors or hard safety. The
`mcu-io-firmware` RFC says the firmware repository has no code yet, so this is a
normative design boundary, not a verified hardware implementation.

## QoS and simulation parameters

- Simulation launch uses `use_sim_time=true` where the launch/configuration
  provides that parameter.
- Sensor streams such as `/scan` should use sensor-data QoS where configurable.
- `/map` and saved-map metadata should be late-joiner friendly where the
  producer supports transient-local durability.
- Command topics use small queues and fail safe; stale commands must not keep
  the robot moving.
- A configured rate or timeout in the linked simulator is implementation
  evidence only. It is not a project-wide safety limit until promoted into the
  versioned safe-motion manifest.

## Validation boundary

The source-documented minimum smoke checks are:

```bash
ros2 topic list
ros2 topic echo /scan --once
ros2 topic echo /odom --once
ros2 topic echo /bumper_left
ros2 topic echo /bumper_right
ros2 run tf2_tools view_frames
```

For Nav2 modules, record action-server discovery, a goal/result trace, and the
`/cmd_vel` arbitration result. Record bumper publisher existence separately from
an induced contact event. The exact Docker/build/xacro/spawn procedure and the
allowed evidence fields are in
[`SIMULATION_EVIDENCE_MATRIX.md`](SIMULATION_EVIDENCE_MATRIX.md).

## Open decisions

- Final hardware bumper/cliff/wheel-drop message shape.
- Robot-wide status/error message type and topic.
- CPU/MCU serial frame schema and hardware bridge completion.
- Localization-confidence interface for relocalization and kidnap detection.
- Job action/service API for start, pause, resume, cancel, and status.
