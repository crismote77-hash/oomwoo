# OOMWOO Phase 0 Simulation Evidence Matrix

> Documentation lane B. This ledger is deliberately evidence-first: a source
> declaration, a configured publisher, a topic publisher, a received sample, a
> physical event, and a completed behavior are different claims.

## Status vocabulary

Every matrix status uses exactly one of these values:

- `design/RFC` — specified or requested, without an implementation claim.
- `implemented` — source/configuration exists, but the required behavior is not
  recorded as verified here.
- `verified` — a tracked, version-bound evidence artifact records the exact
  runtime check and result; source documentation or a procedure is not enough.
- `blocked` — the claim cannot close because a required source value, decision,
  runtime result, or safety boundary is missing.

## Frozen scope

- **MVP-Core Phase 0-3:** freeze the public contracts and evidence model; bring
  up the reproducible Docker/headless simulator; establish the core
  `/cmd_vel`, `/scan`, `/odom`, `/tf`, `/joint_states`, bumper-publisher, and
  manual mapping interfaces; and close the Phase 0-3 evidence gates without
  hiding unresolved safety decisions.
- **Nav2 post-MVP foundational:** retain the existing Nav2 action, costmap,
  behavior-server, localization, and map-saver surfaces as foundational
  contracts, but do not treat a configured Nav2 launch or an action name as a
  Phase 0-3 behavior result.
- **Autonomous coverage P2:** coverage cleaning, exploration, map completeness,
  and coverage completeness remain P2. They are outside MVP-Core Phase 0-3;
  the `clean-and-map` RFC is a design/request source, not evidence that those
  behaviors are implemented or verified.

No current Phase 0 row is supported by a tracked runtime log or evidence
artifact. Phase 1 must capture and track a version-bound artifact containing the
exact simulator commit, image digest, commands, and observed results before any
row is promoted to `verified`. Historical local or untracked observations remain
non-durable context and cannot close a public evidence gate.

## Source-documented simulator baseline

These are the only baseline facts promoted from repository documentation and
linked simulator source/configuration. Build instructions describe a procedure
or expectation; they are not captured runtime output.

| Capability | Normative source | Implementation evidence | Test evidence | Status |
|---|---|---|---|---|
| Docker runtime | [`BUILD_INSTRUCTIONS.md`](BUILD_INSTRUCTIONS.md) | Image `makerspet/oomwoo:jazzy-dev`; ROS 2 Jazzy; Gazebo Harmonic / gz-sim8; Mesa software rendering for headless runs. | Procedure/configuration only; no tracked, version-bound runtime artifact or image digest is captured here. | `implemented` |
| Reproducible build | [`BUILD_INSTRUCTIONS.md`](BUILD_INSTRUCTIONS.md) | Inside the image: `source /opt/ros/jazzy/setup.bash`, `cd /workspace`, `colcon build --symlink-install`, then source `install/setup.bash`. | The documented build procedure is not captured build output. | `implemented` |
| xacro and robot spawn | [`BUILD_INSTRUCTIONS.md`](BUILD_INSTRUCTIONS.md) | `sim.launch.py` runs `robot_state_publisher` with xacro `urdf/robot.urdf.xacro` on `robot_description`, then calls `ros_gz_sim create -name oomwoo -topic robot_description`. | The documented smoke procedure is not a standalone spawn log. | `implemented` |
| Headless world/bridge path | [`BUILD_INSTRUCTIONS.md`](BUILD_INSTRUCTIONS.md) | `living_room.sdf`, `config/gz_bridge.yaml`, `MESA_GL_VERSION_OVERRIDE=3.3`, `LIBGL_ALWAYS_SOFTWARE=1`, and `gz sim -s -r --headless-rendering`. | The source instructions define a procedure and expected no-error result; no captured headless output is present. | `implemented` |
| `/scan` publisher and samples | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | `gpu_lidar` on `base_scan`, topic `scan`, bridged as `sensor_msgs/msg/LaserScan`; the world keeps `gz-sim-sensors-system`. | No tracked, version-bound run artifact captures a received `/scan` sample. | `blocked` |
| `/odom` publisher and samples | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | Gazebo odometry publisher uses `odom` and `base_footprint`, publishes `/odom`, bridged as `nav_msgs/msg/Odometry`. | No tracked, version-bound run artifact captures a received `/odom` sample. | `blocked` |
| `/tf` transform evidence | [`ARCHITECTURE.md`](ARCHITECTURE.md); [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | Odometry plugin publishes `/tf`; `robot_state_publisher` uses the xacro-generated description. | No tracked, version-bound run artifact captures `/tf` containing `odom` to `base_footprint`. | `blocked` |
| Bumper topic publisher existence | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | Left/right Gazebo contact sensors and bridge expose `/bumper_left` and `/bumper_right` as `ros_gz_interfaces/msg/Contacts`. | Source/configuration supports publisher existence only; no tracked run artifact records a received sample or physical contact event. | `implemented` |

The source documentation also states that the default Jazzy image does not
provide `gz-sim-cpu-lidar-system`; this matrix therefore keeps the documented
`gpu_lidar` plus `gz-sim-sensors-system` path and does not promote CpuLidar.

## Capability evidence matrix

| Capability | Normative source | Implementation evidence | Test evidence | Status |
|---|---|---|---|---|
| `/cmd_vel` type and direction | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); linked `config/gz_bridge.yaml` | `geometry_msgs/msg/Twist`, ROS to Gazebo bridge, and Gazebo diff-drive consumer are present. Nav2 collision monitor and simulator recovery also publish into the command path. | No source-documented runtime arbitration, command acceptance, stop result, or latency measurement. | `implemented` |
| `/scan` type/frame | [`ARCHITECTURE.md`](ARCHITECTURE.md); [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | `sensor_msgs/msg/LaserScan`, `base_scan`, `gpu_lidar`, and bridge configuration are present. | No tracked run artifact records a received sample; mapping and obstacle-avoidance behavior are not included. | `implemented` |
| `/odom` type/frame | [`ARCHITECTURE.md`](ARCHITECTURE.md); [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | `nav_msgs/msg/Odometry`; `odom` to `base_footprint` plugin configuration; bridge mapping present. | No tracked run artifact records a received sample or accuracy result. | `implemented` |
| `/tf` transport and required chain | [`ARCHITECTURE.md`](ARCHITECTURE.md); [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | `tf2_msgs/msg/TFMessage`; bridge, odometry plugin, and robot state publisher path exist. | No tracked run artifact records `odom` to `base_footprint`; `map` localization transforms also remain unverified. | `blocked` |
| `/joint_states` type and wheel joints | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); linked `config/gz_bridge.yaml` and `urdf/plugins.xacro` | `sensor_msgs/msg/JointState`; Gazebo joint-state publisher names `wheel_left_joint` and `wheel_right_joint`. | No captured `/joint_states` sample or joint-state acceptance result in the source docs. | `implemented` |
| `/map` interface and map ownership | [`ARCHITECTURE.md`](ARCHITECTURE.md); [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); `clean-and-map` and `nav-localize` RFCs | `nav_msgs/msg/OccupancyGrid` is the contract; linked SLAM/Nav2 configuration references `map`, map frames, and map saver. A placeholder `map.yaml` is not a live publisher. | No source-documented `/map` sample, complete-map result, saved-map artifact, or resume result. | `implemented` |
| `/bumper_left` and `/bumper_right` publisher existence | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); linked bridge/URDF source | `ros_gz_interfaces/msg/Contacts` bridge entries and left/right contact sensors exist. | Source/configuration supports publisher existence only; no tracked run artifact records a received sample or physical collision/contact event. | `implemented` |
| Physical bumper contact event | `recovery-safety` RFC; [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | Simulator recovery node parses `Contacts` and filters ground-plane names before triggering recovery. | Unit/source tests cover controller decisions, but no captured headless run proves collision → received contact → filtered event. | `blocked` |
| Nav2 `/navigate_to_pose` | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); `nav-localize` RFC | `nav2_msgs/action/NavigateToPose` is named; linked `nav2.launch.py` includes `nav2_bringup` and BT/navigation configuration. | No action-server discovery, goal, result, or failure trace is recorded. | `implemented` |
| Nav2 `/navigate_through_poses` | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); `nav-localize` RFC | `nav2_msgs/action/NavigateThroughPoses` is named; standard Nav2 bringup path exists. | No action-server discovery, goal, result, or failure trace is recorded. | `implemented` |
| Nav2 behavior server and costmaps | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); `nav-localize` RFC | Linked navigation config enables `spin`, `backup`, `drive_on_heading`, `wait`, local/global costmaps, and `/scan` observations. | No behavior result, costmap sample, dynamic-obstacle result, or safe `/cmd_vel` arbitration trace. | `implemented` |
| Recovery ladder and terminal pause | `recovery-safety` RFC; [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | Linked recovery package implements escalation, stop publication, structured status, and a `PAUSED` controller state; source tests assert termination and safety decisions. | Test source exists, but this lane has no executed test output or headless induced-stuck evidence. | `implemented` |
| Stack health monitor | `health-monitor` RFC; [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md) | Heartbeat/roster/aggregate names and fail-safe rules are design surfaces only; no aggregator implementation is in the cited parent sources. | No killed/hung/missing-node headless evidence. | `design/RFC` |
| Hard-MCU safety boundary | [`ARCHITECTURE.md`](ARCHITECTURE.md); `io-board-interface` and `mcu-io-firmware` RFCs | Architecture assigns hard safety and motor ownership to the MCU; the firmware RFC states the repo has no code yet. | No MCU/bridge reaction-time or independent safety test evidence. | `design/RFC` |
| `safe_motion_contract/v1` completeness | [`SOFTWARE_INTERFACES.md`](SOFTWARE_INTERFACES.md); `health-monitor`, `recovery-safety`, and `io-board-interface` RFCs | Partial design facts are recorded in the manifest below; missing values remain explicit. | Required Phase 0 decisions and measurements are not all present. | `blocked` |
| Autonomous coverage | `clean-and-map` RFC; [`ARCHITECTURE.md`](ARCHITECTURE.md); [`RFC_BACKLOG.md`](RFC_BACKLOG.md) | RFC describes coverage, exploration, and map-completeness work; no parent implementation is cited. | No coverage-completeness or autonomous-clean evidence. | `design/RFC` |

## Versioned `safe_motion_contract` manifest

This manifest records the accepted Phase 0 design values. The canonical source
is [ADR-0001](adr/0001-safe-motion-contract-v1.md). Accepted design values do
not promote implementation, runtime, firmware, or hardware evidence to
`verified`.

```yaml
safe_motion_contract:
  contract_id: safe_motion_contract
  version: 1
  phase: "MVP-Core Phase 0-3"
  status: "accepted-for-phase-0"
  upstream_status: "pending review and merge"
  canonical_source: "docs/adr/0001-safe-motion-contract-v1.md"
  fields:
    heartbeat_roster:
      topic: "/oomwoo/health/roster"
      authorized_modes: ["manual_drive", "recovery_test", "manual_mapping"]
      base_critical_components: ["cmd_vel_arbiter", "motion_safety_filter", "oomwoo_mcu_bridge", "recovery_safety", "base_motion_controller"]
      recovery_test_additions: ["bumper_left_adapter", "bumper_right_adapter"]
      manual_mapping_additions: ["lidar_adapter", "odometry_adapter", "robot_state_publisher", "slam_toolbox"]
      freshness_ms: {control: 150, bumper_odom_robot_state: 300, lidar: 600, slam: 3000}
      arming_window_ms: 1000
      aggregate_rate_hz: 50
      mcu_soft_stop_timeout_ms: 100
      cpu_reset_after_ms: 10000
      boot_grace_ms: 120000
      status: "design/accepted"

    cmd_vel_priority:
      topic: "/cmd_vel"
      final_path: "authorized source -> cmd_vel_arbiter -> optional velocity_smoother -> motion_safety_filter -> /cmd_vel -> MCU bridge/base"
      priority_order: ["MCU inhibit", "software e-stop/health inhibit", "recovery", "teleop", "docking-disabled-v1", "nav2-disabled-v1", "zero"]
      source_expiry_ms: 150
      source_switch_zero_cycle_ms: 20
      default_setpoint_duration_ms: 100
      maximum_setpoint_duration_ms: 250
      cached_command_replay: "forbidden"
      status: "design/accepted; current simulator path non-conforming"

    stop_condition_max_latency:
      health_fault_to_motor_inhibit_ms: 170
      control_component_silent_failure_to_inhibit_ms: 320
      source_expiry_to_zero_output_ms: 40
      hard_safety_input_to_motor_inhibit_ms: 50
      mechanical_braking_distance: "unverified hardware field"
      status: "design/accepted; runtime and hardware timing blocked"

    recovery_limits_max_attempts:
      maximum_linear_m_s: 0.14
      maximum_angular_rad_s: 0.9
      maximum_twist_duration_s: 1.5
      maximum_delegated_deadline_s: 2.0
      maximum_steps_per_incident: 5
      maximum_ladder_traversals_per_incident: 1
      maximum_ladder_deadline_s: 6.0
      maximum_reverse_distance_per_step_m: 0.15
      anti_thrash: "PAUSED after >3 incidents/120 s or a new incident within 2.0 s"
      status: "design/accepted; behavior evidence blocked"

    terminal_safe_state:
      value: "MCU-latched PAUSED; traction, brushes, fan, and pump forced to zero; no replay; operator-authorized clear only"
      recovery_exhaustion_heartbeat: "must continue while stack is healthy"
      health_fault_heartbeat: "withheld"
      implementation_state: "ROS PAUSED exists; MCU all-actuator latch unverified"
      status: "design/accepted; partially implemented"

    hard_mcu_boundary:
      value: "MCU owns hard safety, all-actuator inhibit, setpoint expiry, watchdog, bounded CPU reset, and terminal latch independently of Linux/ROS 2."
      implementation_note: "No firmware implementation or measured MCU reaction evidence is recorded in the cited sources."
      status: "design/accepted; implementation blocked"
```

All six Phase 0 design fields are resolved. Their implementation and verification
states remain independent: an existing simulator topic or recovery unit test
cannot substitute for the MCU latch, measured timing, or induced-failure evidence.

## Mandatory and P2 metrics

### Mandatory for MVP-Core Phase 0-3

- Runtime identity: Docker image, image digest when available, ROS/Gazebo
  versions, world, source revision, and the exact build/xacro/spawn/launch path.
- Core interface inventory: topic name, ROS type, direction, publisher
  existence, QoS when observed, and a received sample for each required stream
  where the gate calls for a sample.
- Required simulator facts: `/scan` sample, `/odom` sample, `/tf` containing
  `odom` to `base_footprint`, and the `/bumper_left`/`/bumper_right`
  `Contacts` publisher check.
- Bumper separation: publisher existence and physical contact-event evidence
  are separate fields; do not mark the latter from the former.
- Command path: effective `/cmd_vel` publisher/arbitration result, stop
  condition, measured detect-to-stop latency, and the resolved `safe_motion_contract/v1`.
- Build/runtime health: no fatal/plugin-load errors in the recorded headless
  run; do not promote generated workspaces, containers, logs, maps, or host
  display settings into the repository.

### P2 / post-MVP metrics

- Nav2 action discovery and goal/result traces for pose and through-poses,
  costmap publication, dynamic-obstacle response, and localization behavior.
- Autonomous coverage and exploration: reachable-floor coverage, map
  completeness, done condition, and saved-map integrity across start poses.
- Map resume, global relocalization, kidnapped-robot recovery, and their
  regression success rates from the `nav-localize` RFC.
- Recovery success, bounded termination, pause-and-alert reporting, and
  induced stuck/cliff/wheel-drop/pickup/e-stop scenarios.
- Health-monitor arming, missing/stale critical-component detection, no false
  trips under load/clock jitter, and the MCU-facing heartbeat path.
- Hardware validation: independent MCU hard-stop behavior and measured
  worst-case reaction time for each safety cutoff.
- Later dock, near-field obstacle, floor-care, cleaning-job, and Home Assistant
  metrics as their RFCs become active.

## Evidence-manifest template for later Docker/headless runs

Copy this shape into a run record outside the repository or attach it to the
appropriate evidence artifact. Replace angle-bracket placeholders with captured
values; do not fill missing measurements with defaults.

```yaml
evidence_manifest:
  manifest_version: 1
  run_id: "<stable run identifier>"
  recorded_at_utc: "<timestamp>"
  source_revision: "<simulator and parent revision(s)>"
  scope: "<MVP-Core Phase 0-3 | Nav2 post-MVP | P2>"

  runtime:
    image: "makerspet/oomwoo:jazzy-dev"
    image_digest: "<record or leave explicitly unavailable>"
    ros_distribution: "Jazzy"
    gazebo: "Harmonic / gz-sim8"
    world: "<for example, living_room.sdf>"
    headless_environment:
      MESA_GL_VERSION_OVERRIDE: "<record>"
      LIBGL_ALWAYS_SOFTWARE: "<record>"
      command: "<record exact gz sim command>"

  build_and_bringup:
    commands:
      - "<record exact Docker invocation>"
      - "<record exact colcon build command>"
      - "<record exact launch command>"
    xacro_input: "<record robot.urdf.xacro path>"
    robot_description_published: "<record true/false>"
    spawn_command_or_launch_path: "<record exact ros_gz_sim create path/arguments>"
    fatal_or_plugin_errors: "<record none or exact log finding>"

  topics:
    - name: "/cmd_vel"
      type: "geometry_msgs/msg/Twist"
      direction: "<record>"
      publisher_exists: "<record true/false>"
      sample_received: "<record true/false>"
    - name: "/scan"
      type: "sensor_msgs/msg/LaserScan"
      direction: "<record>"
      publisher_exists: "<record true/false>"
      sample_received: "<record true/false>"
      frame_id: "<record>"
    - name: "/odom"
      type: "nav_msgs/msg/Odometry"
      direction: "<record>"
      publisher_exists: "<record true/false>"
      sample_received: "<record true/false>"
    - name: "/tf"
      type: "tf2_msgs/msg/TFMessage"
      publisher_exists: "<record true/false>"
      odom_to_base_footprint: "<record observed/not observed>"
    - name: "/joint_states"
      type: "sensor_msgs/msg/JointState"
      publisher_exists: "<record true/false>"
      sample_received: "<record true/false>"
    - name: "/map"
      type: "nav_msgs/msg/OccupancyGrid"
      publisher_exists: "<record true/false>"
      sample_received: "<record true/false>"
    - name: "/bumper_left"
      type: "ros_gz_interfaces/msg/Contacts"
      publisher_exists: "<record true/false>"
    - name: "/bumper_right"
      type: "ros_gz_interfaces/msg/Contacts"
      publisher_exists: "<record true/false>"

  bumper_event_separation:
    left_physical_contact_event_received: "<record true/false/unknown>"
    right_physical_contact_event_received: "<record true/false/unknown>"
    ground_plane_filter_applied: "<record>"
    evidence_reference: "<record log/test/artifact>"

  nav2:
    navigate_to_pose_server_discovered: "<record true/false>"
    navigate_through_poses_server_discovered: "<record true/false>"
    goal_result_traces: "<record artifact references>"
    cmd_vel_arbitration_result: "<record>"

  safe_motion_contract:
    version: 1
    heartbeat_roster: "<record approved roster or blocked>"
    cmd_vel_priority: "<record approved order or blocked>"
    stop_condition: "<record>"
    max_detect_to_stop_latency: "<record measured value or blocked>"
    recovery_limits: "<record>"
    max_attempts: "<record approved value or blocked>"
    terminal_safe_state: "<record>"
    hard_mcu_boundary: "<record implementation/evidence or blocked>"

  gates:
    diff_check: "<record command and result>"
    topic_and_tf_checks: "<record commands and results>"
    behavior_tests: "<record command, result, and artifact>"
    status: "<design/RFC | implemented | verified | blocked>"
```

## Remaining implementation and evidence gaps

- The accepted roster, arbiter/filter path, watchdog, recovery limits, and
  terminal MCU latch require implementation and tracked runtime evidence.
- The MCU hard-safety boundary has accepted normative support but no cited
  firmware implementation, braking-distance result, or reaction-time evidence.
- `/map` live publication, physical bumper contact events, Nav2 goal behavior,
  and autonomous coverage remain unclosed evidence claims.
- The final hardware bumper message and CPU/MCU serial contract remain open in
  the contribution RFCs.
