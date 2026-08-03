# ADR-0001: `safe_motion_contract/v1`

- Status: Accepted for Phase 0 in this working candidate
- Upstream status: Pending review and merge
- Scope: Normative design contract; not firmware, runtime, or hardware verification

## 1. Authorized motion modes and critical rosters

`safe_motion_contract/v1` authorizes motion only in these Phase 0-3 modes:

- `manual_drive`
- `recovery_test`
- `manual_mapping`

Nav2, autonomous coverage, and docking remain motion-inhibited until a later contract version defines their complete critical rosters, source topics, clamps, and acceptance evidence.

The task launch or job manager publishes `/oomwoo/health/roster` as reliable, transient-local, depth 1. A roster contains a mode, monotonically increasing generation, and unique entries with `component_id`, `critical|advisory`, and `freshness_class`.

The mandatory base critical roster for every authorized motion mode is:

- `cmd_vel_arbiter`
- `motion_safety_filter`
- `oomwoo_mcu_bridge`
- `recovery_safety`
- `base_motion_controller`

Mode additions are:

| Mode | Additional critical components |
|---|---|
| `manual_drive` | None. Teleop safety is enforced by command expiry, not by treating idle operator input as an unhealthy stack. |
| `recovery_test` | `bumper_left_adapter`, `bumper_right_adapter` |
| `manual_mapping` | `lidar_adapter`, `odometry_adapter`, `robot_state_publisher`, `slam_toolbox` |

A roster is invalid if it is empty, partial, malformed, contains duplicate IDs, names an unauthorized mode, omits any mandatory component, or contains no critical component. Invalid or unknown rosters inhibit motion and withhold the MCU heartbeat. Any change to the critical set or generation while armed immediately inhibits motion and requires a new arming window; shrinking a roster is not exempt.

`rviz`, logging, and `map_saver` are advisory unless a future mode explicitly promotes them.

## 2. Work-path heartbeat and freshness

Freshness is measured from receiver-side arrival in one clock domain. Producer stamps are diagnostic only.

- In simulation with `use_sim_time:=true`, the aggregator records arrival and evaluates thresholds with ROS time from `/clock`. A stalled simulation clock also stalls physics; the evidence run is invalid rather than accepted if its published RTF/frequency profile does not satisfy the contract.
- On hardware, the aggregator uses local monotonic time for both arrival and thresholds.
- The MCU heartbeat timeout always uses the MCU hardware clock.
- Timestamps from different clock domains are never compared.

| Freshness class / components | Minimum completed-work rate | Stale threshold |
|---|---:|---:|
| control: arbiter, motion filter, MCU bridge, recovery, base controller | 20 Hz | 150 ms |
| bumper, odometry, and robot-state adapters | 10 Hz | 300 ms |
| LiDAR adapter | 5 Hz | 600 ms |
| SLAM work path | 1 Hz | 3.0 s |

A component heartbeat is asserted only after useful work completes:

- the arbiter after a source selection/drop cycle;
- the motion filter after a command/safety processing cycle;
- the MCU bridge after serial link/telemetry work, even while the aggregate heartbeat is withheld;
- recovery after its event/deadline state-machine cycle;
- the base controller after consuming a setpoint and producing control/telemetry work;
- sensor adapters in the `/scan`, `/odom`, bumper, or joint-state callback;
- SLAM after scan ingestion and mapping work.

No component or aggregate heartbeat may come from a timer independent of its work path. The bridge component heartbeat must not depend on receiving the aggregate heartbeat; only forwarding motion to the MCU depends on aggregate health.

The health aggregator evaluates at 50 Hz. It emits `/oomwoo/health/mcu_heartbeat` at 50 Hz only from the evaluation cycle that just validated the complete roster. Each frame uses a strictly increasing frame `sequence` and increasing `cpu_time_ms`. Duplicate, regressing, or non-advancing values are treated by the MCU as a missing heartbeat.

Arming and rearming require the complete roster to remain fresh and healthy for 1.0 continuous second. A fault withholds the aggregate heartbeat on the next evaluation cycle. Recovery never replays a command received before the fault; a new post-arm command is required.

## 3. MCU watchdog without reboot loops

The MCU applies soft-stop after 100 ms without a valid aggregate heartbeat and keeps motor inhibit asserted while the heartbeat is absent.

CPU reset is a separate bounded escalation:

- only after 10.0 continuous seconds without a valid aggregate heartbeat;
- only after traction and all auxiliary actuators are already inhibited and stopped;
- never while cliff, wheel-drop, pickup, physical e-stop, or overcurrent is active;
- after a reset, motor inhibit remains asserted and the reset timer is disabled for a 120 s boot-grace window;
- at most two consecutive resets are allowed without an intervening period of at least 60 s of healthy heartbeat;
- a third reset request enters terminal latched safe state and requires manual intervention or a power cycle.

CPU reset never substitutes for soft-stop. The MCU records reset reason and counters in diagnostics.

## 4. `/cmd_vel` arbitration and stale-command behavior

High-level producers publish only to dedicated arbiter inputs:

- recovery: `/cmd_vel/recovery`
- teleop: `/cmd_vel/teleop`
- docking: `/cmd_vel/dock`
- Nav2: `/cmd_vel/nav`

The only final path is:

`authorized source -> cmd_vel_arbiter -> optional velocity_smoother -> motion_safety_filter -> /cmd_vel -> MCU bridge/base`

Any enabled optional smoother is critical, uses the control freshness class, and is added to the roster. No producer may bypass the arbiter or motion filter.

Priority from highest to lowest is:

1. MCU hard reflex and motor inhibit, outside ROS;
2. software e-stop or health inhibit, which is a zero-output gate rather than a motion source;
3. recovery;
4. explicit teleop;
5. docking final approach, disabled in v1;
6. Nav2, disabled in v1;
7. no valid source: zero.

Rules:

- e-stop or health inhibit preempts on the next arbiter cycle;
- switching between motion sources emits at least one zero cycle (20 ms) before accepting the new source;
- every source command expires 150 ms after receiver-side arrival;
- the arbiter immediately discards a source marked stale or unhealthy by the health aggregator;
- a preempted source cannot resume from a cached command;
- arbiter and final output run at 50 Hz;
- `DRIVE_SETPOINT` duration is 100 ms by default and never exceeds the existing 250 ms protocol maximum;
- `motion_safety_filter` source timeout is at most 150 ms, stop publication timeout at most 200 ms, and transform tolerance at most 200 ms.

Current direct simulator publishers and the current Nav2 collision-monitor values are non-conforming implementation evidence. Until migrated and verified, that path is restricted to headless simulation and must not command motorized hardware.

## 5. Stop budgets

Normative worst-case targets are:

- from the instant a health fault becomes true (last accepted heartbeat plus its stale threshold, or receipt of `unhealthy`) to motor inhibit: <=170 ms;
- health-path decomposition: <=40 ms for evaluation and heartbeat suppression (two 50 Hz cycles, allowing one missed cycle), <=100 ms MCU timeout, <=30 ms MCU motor inhibit;
- composite silent failure of a control-class component to motor inhibit: <=320 ms (150 ms stale threshold + 170 ms path), equivalent to <=0.16 m at the 0.5 m/s MCU clamp before mechanical braking distance;
- from source-command expiry to zero arbiter output: <=40 ms;
- from an MCU hard-safety input to motor inhibit: <=50 ms;
- an unrefreshed serial setpoint expires after 100 ms by default and no later than 250 ms.

Mechanical braking distance and the MCU's 30 ms allocation remain unverified hardware fields and must be measured and added to the distance budget. A measurement over a limit is FAIL, not an automatic contract relaxation.

## 6. Bounded recovery and anti-thrash

Recovery limits are:

- `abs(linear_x) <= 0.14 m/s`;
- `abs(angular_z) <= 0.9 rad/s`;
- twist duration <=1.5 s;
- delegated command deadline <=2.0 s;
- maximum 5 steps per incident;
- one ladder traversal per incident, without automatic restart;
- one normative total ladder deadline cap of <=6.0 s, calculated as the sum of executed `deadline_sec` values;
- current ladder maximum is exactly 5.4 s and is implementation evidence, not a second cap;
- reverse distance per step <=0.15 m, enforced independently from velocity and duration caps;
- cliff, wheel-drop, pickup, or e-stop bypasses recovery and enters terminal safe state;
- success ends the ladder; failure/timeout advances one step; exhaustion enters `PAUSED`.

An incident starts when a trigger moves the controller from `IDLE` or `RECOVERED` to `RECOVERING` and ends in `RECOVERED`, `PAUSED`, or explicit reset. More than three incidents in any rolling 120 s window, or a new incident within 2.0 s of the previous incident ending, enters `PAUSED` with `reason_code=RECOVERY_THRASH` instead of starting another ladder.

Changing a ladder must retain all caps or version the contract.

## 7. Terminal safe state and reset authority

`PAUSED` is latched and requires the MCU to:

- inhibit traction;
- force main brush, side brush, fan, and pump outputs to zero;
- reject replay or reactivation of every pre-fault actuator command;
- maintain a persistent fault reason and diagnostic indication.

For recovery exhaustion with a healthy stack, the aggregate heartbeat MUST continue so a recovery outcome does not create a health fault or CPU-reset loop. The bridge sends zero `DRIVE_SETPOINT` and asserts the MCU e-stop/fault latch; the MCU latch, not only the ROS arbiter, maintains safe state.

For a health fault, the aggregate heartbeat remains withheld and the watchdog path applies.

`/oomwoo/recovery/reset` is a reset request only. A safety supervisor may issue `/oomwoo/io/clear_faults` / `CLEAR_LATCHED_FAULT` only after verifying all of these conditions for 1.0 continuous second:

- physical fault cleared;
- physical and software e-stop released;
- robot supported on the floor;
- complete roster fresh and healthy;
- explicit operator/user authorization.

No autonomous node may authorize its own reset. A new command after rearming is mandatory. After three reset attempts for the same `reason_code` in 10 minutes, software clear is disabled and manual physical inspection or power cycle is required.

## 8. MCU authority boundary

The MCU retains absolute authority over hard safety, actuator inhibit, setpoint expiry, watchdog, and terminal latch. Linux/ROS may request movement but cannot bypass inhibit, extend an expired command, clear a fault without the reset preconditions, or preserve auxiliary outputs after a fault.

The custom serial safety path is normative. Educational micro-ROS experiments remain non-safety paths.

## 9. Phase gates and evidence status

This ADR resolves the Phase 0 design decisions. It does not mark implementation, runtime, firmware, or hardware behavior as verified.

Phase 1/2 conformance requires tracked, version-bound evidence for the arbiter/filter path, induced failure stops, timing, recovery caps, reset behavior, and zero false stale trips. Hardware motion remains prohibited until the MCU latch and hard-safety timing are implemented and verified.

Minimum acceptance tests include:

- invalid roster: empty, partial, duplicate, unauthorized mode, and critical-set change;
- freshness boundaries for each class and mixed clock-domain rejection;
- non-advancing heartbeat sequence/time and bridge pre-arm liveness;
- 30 minutes under the published load/RTF profile with zero false stale trips, recording maximum work-path, arrival, and evaluation intervals;
- 99/100 ms MCU soft-stop, 9.999/10.0 s reset escalation, 120 s boot grace, and two/three reset boundary;
- 149/150 ms source expiry, 169/170 ms health-path budget, and 319/320 ms composite control failure;
- zero-cycle source switching, stale-source drop, and no cached-command replay;
- recovery 5/6-step, 5.9/6.0 s cap, exact current 5.4 s sum, independent 0.15 m reverse cap, and three/four incidents per 120 s;
- terminal latch forces every actuator to zero and rejects replay until a valid operator-authorized clear;
- hard-safety input bypasses Linux and recovery.

All public project documentation that cites these decisions must be written in English and reference this ADR as the canonical source.
