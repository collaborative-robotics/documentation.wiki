For medical robots like the Raven or the da Vinci, the last part of the kinematic chain is a removable tool.  Since there are many different types of tools available, robot controllers should be able to load the tool definition at runtime.

## Data

* Tool name or type (model number) [required]
* Tool unique identifier (serial number) [optional]
* Number of actuators required to control the tool (including gripper if any) [required]
* Coupling matrix to convert actuator positions to joint values (including gripper if any).  A single matrix should be sufficient, the transpose can be used to determine effort coupling.  A diagonal matrix can be used for gear ratios. [optional]
* Joint parameters:
  * Names [required]
  * Position limits [required]
  * Velocity limits [optional]
  * Effort limits [optional]
  * PID gains [optional]
* Kinematic information [required], either:
  * Parameters, DH, DH modified, Hayati, ...
  * Service or module that will provide forward and inverse kinematics as well as jacobians
* Type of gripper [required]:
  * None
  * Continous/discrete?
* Cauterization?
  * Mono
  * Bipolar
* Engage parameters?
  * Joint position or effort limits
  * Method to engage?  None, position or effort based?
 
## Format

XML URDF extension, Json, tools to convert and/or check consistency across file formats.
