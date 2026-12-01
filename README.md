# husky_gz_description

Clearpath Husky (A200) description and test worlds for Gazebo Sim. Not tied to any project:
project-specific sensor layouts and launch files live in the packages that use it.

```bash
xacro $(ros2 pkg prefix husky_gz_description)/share/husky_gz_description/urdf/husky/husky.urdf.xacro rgbd_enabled:=False
```

## Notes

### Effective wheel separation (`gz_sim.urdf.xacro`)

DiffDrive uses `wheel_separation_effective = track * 1.207`, not `track` (0.555 m). A four-wheel skid-steer base scrubs its wheels when turning, so its effective kinematic track is wider than the geometric wheel spacing. DiffDrive uses this one value in both directions: commanded yaw rate to wheel speeds, and wheel speeds to reported odometry.

With `track`, the robot under-rotated by about 17 % versus the command, and wheel odometry over-reported yaw by a factor of 1.207 (measured over 5 bags in an earlier project with this model, sd 0.004). After each 180° turn, the wheel-odometry heading was off by 37°.

- Do not use `track` for DiffDrive.
- Do not change `track`: it also positions the wheels.
- A controller that rescales yaw rate must assume this value.


## Third-party assets

| Asset | Source | License |
|---|---|---|
| Husky URDF and meshes | [husky/husky](https://github.com/husky/husky/tree/noetic-devel/husky_description), Clearpath Robotics | BSD-3-Clause |
| `worlds/maze.sdf` | [turtlebot4_simulator](https://github.com/turtlebot/turtlebot4_simulator) | Apache-2.0 |
| `urdf/husky/d435.urdf.xacro` | RealSense ROS wrapper, Copyright 2023 RealSense, Inc. | Apache-2.0 |
| `worlds/warehouse.sdf` models | Downloaded at run time from [Gazebo Fuel](https://app.gazebosim.org) (MovAi, OpenRobotics); not redistributed here | Per model on Fuel |
