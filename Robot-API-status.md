# Overview

A robot controller often includes a state machine to manage different phases of robot operation. CRTK does not mandate the use of a state machine, but there are some basic states that apply to most, if not all, robots. We call these **meta-states**. Thus, CRTK defines commands to initiate transitions from one meta-state to another and to query the current meta-state.

## Robot Meta-States

The robot meta-states (hereafter called states) are illustrated in the following notional state machine:

<img src="/collaborative-robotics/documentation/wiki/images/robot-states.png" alt="Notional robot state machine" width="650"/>

For clarity, all state names are UPPER-CASE and commands to transition between states are lower-case. Although not shown in the figure, state queries are also represented in lower-case. The following subsections describe the states.

### DISABLED

In this state, the drive (motor) power is disabled. This is typically the initial state of the robot.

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
explicit command, such as `resume` to return to the HOMING or ENABLED state.

### FAULT

The robot enters the FAULT state when a fault condition (safety violation) causes the motor power to be disabled.
If the robot system is able to monitor the fault condition, the system will remain in this state until the fault is cleared;
once cleared, the system transitions to the DISABLED state. If the system cannot monitor the fault condition,
the higher-level software can issue a `disable` command to attempt to transition to the DISABLED state.

## State Transitions

The following table indicates the state transitions corresponding to the commands listed in the top row.

<img src="/collaborative-robotics/documentation/wiki/images/state-transitions.png" alt="State transitions and commands" width="700"/>

In addition to the commands in the above table, there is a `home` command to initiate the homing sequence and an `unhome` command to reset the home flag. Motion commands are documented [here](/collaborative-robotics/documentation/wiki/Robot-API-motion).

## State Queries

Each of the meta-states and operating modes has a corresponding query command if the robot is in that state or mode. These queries include `is_disabled`, `is_enabled`, `is_paused`, `is_fault`, `is_homing`, and `is_moving`.

In addition, there is an `is_homed` query that indicates whether the homing process has been completed (should return True for a robot that does not require homing).


