<br><br>
:warning: **This page is obsolete**.  The latest version can be found on [Read the Docs](https://crtk-robotics.readthedocs.io/) :warning:
<br><br><br>

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Use Cases](#use-cases)
- [Robot API](#robot-api-specification)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This page documents the Robot API. It is not necessary for robots to support all of these commands, but if a command is implemented, it should adhere to this convention for the command name and payload. The API does not require use of the Robot Operating System (ROS), but the equivalent ROS service/topic name and message type are included.

## Use Cases
The initial use cases were motivated by the Raven II and da Vinci Research Kit (dVRK), which are telerobotic systems primarily used for research in medical applications. However, it also encompasses teleoperation or cooperative (hands-on) control of other robot systems, including typical industrial robots. It is not intended for mobile robots. Typical use cases include:
* Teleoperation with or without force feedback, using any input device (leader) to teleoperate any follower robot
  * Teleoperation over high-speed links, for example when leader and follower are controlled from same computer or from computers with high-speed local connection
  * Teleoperation with lower-quality channels, such as over the Internet. These may have lower bandwidth and/or significant latency.
* Autonomous (CNC-style) motion on the follower robot
* Virtual fixtures on the leader robot

## Robot API Specification

* General:
  * All payloads will have a standard header that includes at least a timestamp. The timestamp is an absolute time, following the Unix convention of time since January 1, 1970.
 
* [Robot Motion](/collaborative-robotics/documentation/wiki/Robot-API-motion)
  * Query the measured or desired robot position, velocity, or effort
  * Move the robot based on a desired position, velocity, or effort

* [Robot Operating State](/collaborative-robotics/documentation/wiki/Robot-API-status)
  * Query the current state (e.g., is power on, is tool attached)
  * Initiate a state transition (e.g., enable power, disable power, specify tool)

* Status, warning, error messages
