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

### IMU noise model (`imu.urdf.xacro`)

Models an Xsens MTi-630 at 200 Hz. Sources (values checked against both on 2026-12-01):
- [MTi 600-series Datasheet](https://www.xsens.com/hubfs/Downloads/Leaflets/MTi%20600-series%20Datasheet.pdf) (document MT1603P, revision 2020.B, June 2020; gyroscope and accelerometer specification tables)
- [MTi-630 product leaflet](https://www.xsens.com/hubfs/MTi%20product%20leaflet_07022025_MTi-630.pdf)

`imu_noise:=False` turns it off (all values 0, same structure), e.g. for checks that need a noise-free IMU.

| | Gyroscope | Accelerometer |
|---|---|---|
| Datasheet noise density | 0.007 °/s/√Hz | 60 µg/√Hz |
| Per-sample `stddev` = density × √200 | 1.728e-3 rad/s | 8.321e-3 m/s² |
| Datasheet in-run bias stability | 8 °/h | 10 µg (x, y), 15 µg (z) |
| `dynamic_bias_stddev` | 3.879e-5 rad/s | 9.807e-5 (x, y), 1.471e-4 (z) m/s² |

- Gazebo adds the noise per sample, so the per-sample standard deviation is the noise density times √(sample rate).
- The dynamic bias is a first-order Gauss-Markov process with correlation time τ = 1000 s (a modelling choice; the datasheet gives none): random-walk-like over spans much shorter than τ, bounded near ±σ over longer ones. A pure random walk is the limit τ → ∞.
- Setting σ to the in-run bias stability (an Allan-deviation minimum) is an approximation that puts the bias in the right range, not an identification of the real sensor.
- `bias_mean` and `bias_stddev` (a constant bias drawn at start-up) are 0: the datasheet gives no turn-on bias.

## Third-party assets

| Asset | Source | License |
|---|---|---|
| Husky URDF and meshes | [husky/husky](https://github.com/husky/husky/tree/noetic-devel/husky_description), Clearpath Robotics | BSD-3-Clause |
| `worlds/maze.sdf` | [turtlebot4_simulator](https://github.com/turtlebot/turtlebot4_simulator) | Apache-2.0 |
| `urdf/husky/d435.urdf.xacro` | RealSense ROS wrapper, Copyright 2023 RealSense, Inc. | Apache-2.0 |
| `worlds/warehouse.sdf` models | Downloaded at run time from [Gazebo Fuel](https://app.gazebosim.org) (MovAi, OpenRobotics); not redistributed here | Per model on Fuel |
