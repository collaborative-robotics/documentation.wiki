# General concepts

## Types of motion

We identified 3 basic types of motions for collaborative robotics:
 1. Direct access to the low level controller, i.e. `servo`.   These commands can be either position, velocity or effort based.   Positions can be provided as increments from the latest commanded position.  The low level controller doesn't perform any specific interpolation nor trajectory generation to make sure the motion is feasible.
 1. Basic interpolation for positions, incremental or absolute.  The low level controller will perform a basic interpolation between the commanded positions to make sure the motion is feasible.
 1.  Move with trajectory generation, the goal position can be incremental or absolute.  The low level controller will compute a proper trajectory to reach the user provided goal.

## Naming convention



### Query commands
 * 
### Motion commands
 * Motion space:  'j' (joint), 'c' (Cartesian)
 * Motion type: 'p' (position, pose), 'v' (velocity, twist), 'i' (incremental position), 'f' (force, wrench, effort)
 * Control level: "servo" (low level), "interp" (basic interpolation), "move" (full trajectory planning)





# Detailled API

## Query commands

### `servoed_jp`

