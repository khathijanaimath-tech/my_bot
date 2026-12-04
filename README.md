cat > README.md <<'EOF'
# Differential Drive Robot Simulation, Mapping and Navigation

## Project Overview
This project focuses on developing a differential-drive mobile robot using ROS 2 Humble.

The project includes robot description, sensor configuration, Gazebo simulation environments, SLAM mapping and Nav2 navigation configurations.

## Technologies
- ROS 2 Humble
- Ubuntu 22.04
- URDF / Xacro
- Gazebo
- SLAM Toolbox
- Navigation2 (Nav2)
- RPLIDAR

## Package Structure

- `description/` - Robot URDF and Xacro files.
- `launch/` - Simulation, robot, LiDAR, mapping and navigation launch files.
- `config/` - Robot controllers, SLAM and Nav2 configuration files.
- `worlds/` - Gazebo simulation environments.

## Implemented Work
- Robot model configuration.
- Robot dimensions and wheel parameter modifications.
- LiDAR sensor configuration.
- RPLIDAR launch configuration.
- Gazebo world files.
- SLAM and Nav2 configuration files.

## Pending Verification
- Successful workspace build.
- Gazebo simulation testing.
- SLAM mapping and map saving.
- Robot localization using the saved map.
- Autonomous point-to-point navigation.

## Note
Simulation, mapping and navigation results will be documented after successful testing.
EOF

## Dependencies

This project uses the following ROS 2 packages:

- [serial](https://github.com/joshnewans/serial)
- [diffdrive_arduino](https://github.com/joshnewans/diffdrive_arduino)

Clone these repositories into the `src` directory of your ROS 2 workspace.
