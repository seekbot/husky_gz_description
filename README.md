# husky_gz_description

Clearpath Husky (A200) description and test worlds for Gazebo Sim. Not tied to any project:
project-specific sensor layouts and launch files live in the packages that use it.

```bash
xacro $(ros2 pkg prefix husky_gz_description)/share/husky_gz_description/urdf/husky/husky.urdf.xacro rgbd_enabled:=False
```

## Third-party assets

| Asset | Source | License |
|---|---|---|
| Husky URDF and meshes | [husky/husky](https://github.com/husky/husky/tree/noetic-devel/husky_description), Clearpath Robotics | BSD-3-Clause |
| `worlds/maze.sdf` | [turtlebot4_simulator](https://github.com/turtlebot/turtlebot4_simulator) | Apache-2.0 |
| `urdf/husky/d435.urdf.xacro` | RealSense ROS wrapper, Copyright 2023 RealSense, Inc. | Apache-2.0 |
| `worlds/warehouse.sdf` models | Downloaded at run time from [Gazebo Fuel](https://app.gazebosim.org) (MovAi, OpenRobotics); not redistributed here | Per model on Fuel |
