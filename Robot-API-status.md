<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Use Cases](#use-cases)
- [Robot Status Queries](#robot-status-queries)
- [Robot Status Commands](#robot-status-commands)
- [Robot Motion Commands](#robot-motion-commands)
- [Events](#events)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This page documents the Robot API. It is not necessary for robots to support all of these commands, but if a command is implemented, it should adhere to this convention for the command name and payload. The API does not require use of the Robot Operating System (ROS), but the equivalent ROS service/topic name and message type are included.

## Use Cases
The initial use cases were motivated by the Raven II and da Vinci Research Kit (dVRK), which are telerobotic systems primarily used for research in medical applications. However, it also encompasses teleoperation or cooperative (hands-on) control of other robot systems, including typical industrial robots. It is not intended for mobile robots. Typical use cases include:
* Teleoperation with or without force feedback, using any master input device to teleoperate any slave robot
  * Teleoperation over high-speed links, for example when master and slave are controlled from same computer or from computers with high-speed local connection
  * Teleoperation with lower-quality channels, such as over the Internet. These may have lower bandwidth and/or significant latency.
* Autonomous (CNC-style) motion on the slave robot
* Virtual fixtures on the master robot

## Robot Status Queries

General concepts:
* Support querying a measured value or a commanded (desired) value, where appropriate
* Each status can be encoded as a byte with 3 defined values: '0' (false, off), '1' (true, on), or '?' (unknown, unsupported)

## Robot Status Commands

General concepts:

## Robot Motion Commands

General concepts:
* Naming convention:
 * Motion space:  'j' (joint), 'c' (Cartesian)
 * Motion type: 'p' (position, pose), 'v' (velocity, twist), 'i' (incremental position), 'f' (force, wrench, effort)
 * Control level: "servo" (low level), "interp" (basic interpolation), "move" (full trajectory planning)

## Events

Status, warning, error messages