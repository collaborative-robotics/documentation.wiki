<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Querying and Changing the Robot State](#querying-and-changing-the-robot-state)
  - [Overview](#overview)
  - [Robot Meta-States](#robot-meta-states)
    - [DISABLED](#disabled)
    - [ENABLED](#enabled)
    - [PAUSED](#paused)
    - [FAULT](#fault)
  - [State Transitions](#state-transitions)
  - [State Queries](#state-queries)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Querying and Changing the Robot State

## Overview

A robot controller often includes a state machine to manage different phases of robot operation. CRTK does not mandate the use of a state machine, but there are some basic states that apply to most, if not all, robots. We call these *meta-states*. Thus, CRTK defines commands to initiate transitions from one meta-state to another and to query the current meta-state. In addition, we consider common robot *operating modes*, such as homing and moving, though we provide a more generic query called `is_busy` (see below).

## Robot Meta-States

The four robot *meta-states* (hereafter called states) are illustrated in the following notional state machine:

<img src="/collaborative-robotics/documentation/wiki/images/robot-states.png" alt="Notional robot state machine" width="650"/>

For clarity, all state names are UPPER-CASE and commands to transition between states are lower-case. Although not shown in the figure, state queries are also represented in lower-case. In addition, the figure above shows two *operating modes*, HOMING and MOVING, that are contained within the ENABLED state. These can be inferred from the queries `is_homed` and `is_busy`, as described below.

The following subsections describe the states.

### DISABLED

In this state, the drive (motor) power is disabled. This is typically the initial state of the robot.
If, however, there is a fault condition that would prevent the robot from being powered on (via the `enable`
command), the system should transition to the FAULT state.

### ENABLED

In this state, the motor power is enabled and the robot is able to move. We identify at least two operating
modes within this state: HOMING and MOVING. Robots that require homing are initially in the HOMING mode,
where limited motions are available. For example, the robot can perform homing motions, such as moving until
a limit switch is encountered, or it may be able to make relative motions in joint space.
The MOVING mode indicates that a motion command is active.
Note that specific robot implementations may have several states in this category; for example, a separate state for
each motion type.

### PAUSED

In this state, the motor power is enabled, but the robot cannot be moved. The system transitions to this
state in response to a `pause` command or some types of safety violations. Exiting this state requires an
explicit command, such as `resume` to return to the ENABLED state.

Not all robot systems will natively support a PAUSED state, but this can be implemented in the interface
layer by rejecting certain commands (e.g., motion commands) when the system is in this state.

This state could also be used to indicate that the interface no longer has control of the robot; for example,
if pre-empted by another controller, such as a teach pendant.

### FAULT

The robot enters the FAULT state when a fault condition (safety violation) causes the motor power to be disabled.
If the robot system is able to monitor the fault condition, the system will remain in this state until the fault is cleared;
once cleared, the system transitions to the DISABLED state.

If the system cannot monitor the fault condition, there are two implementation choices:
1. The system can transition to the DISABLED state (instead of FAULT), which indicates that motor power is disabled, but there is no known fault condition.
2. The system can remain in the FAULT state until the application software issues a `disable` command, at which time the system can attempt to transition to the DISABLED state.

Note that the FAULT state is internal and there is no API command to cause the system to transition to this state.
If the application software detects a safety violation, it can use the `pause` command to stop motion or the
`disable` command to turn off motor power. The rationale is that the FAULT state is intended to indicate a persisent
fault condition (detected by the system), whereas the system cannot determine whether an application-level
fault is persistent.

## State Transitions

The following table indicates the state transitions corresponding to the commands listed in the top row.

<img src="/collaborative-robotics/documentation/wiki/images/state-transitions.png" alt="State transitions and commands" width="600"/>

In addition to the commands in the above table, there is a `home` command to initiate the homing sequence and an `unhome` command to reset the home flag. Motion commands are documented [here](/collaborative-robotics/documentation/wiki/Robot-API-motion).

## State Queries

Each of the meta-states and operating modes has a corresponding query command if the robot is in that state or mode. The state queries are `is_disabled`, `is_enabled`, `is_paused`, and `is_fault`. They produce the obvious result, which is that they return True if the robot is in that state and false otherwise (note that these states are mutually exclusive, so exactly one will be True at any given time).

The mode queries are `is_homing`[DEPRECATED] and `is_busy`:

* `is_homing` [DEPRECATED]: True if the robot is ENABLED but not yet finished homing. This does not necessarily imply that the robot is currently performing a homing motion. This query is equivalent to `(is_enabled && !is_homed)`.
* `is_busy`: True if the robot is currently executing a command. Note that the robot might not be physically moving; for example, it may have reached its position destination or it may be "moving" at zero velocity. The intent here is to identify cases where the application software may wish to wait before sending the next command.

In addition, there is an `is_homed` query that indicates whether the homing process has been completed (should return True for a robot that does not require homing).

Based on the above, it is possible to define an `is_ready` query that indicates when the robot is ready to accept motion commands. In this case, `is_ready` would be equivalent to `(is_enabled && is_homed)`. To avoid pre-empting an existing motion, one could check `(is_enabled && is_homed && !is_moving)`.
