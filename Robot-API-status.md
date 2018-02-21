This API is for commanding or querying the robot state; for example to enable power or to query whether the robot is powered on, is in motion, etc.

Each state can be encoded as a byte with 3 defined values: '0' (false, off), '1' (true, on), or '?' (unknown, unsupported)
