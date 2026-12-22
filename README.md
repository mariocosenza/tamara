## Tamara Robot Description (ROS 2 Kilted Kaiju)

Build this package from the workspace root:

```bash
source /opt/ros/kilted/setup.bash
colcon build --packages-select tamara_description --symlink-install
source install/setup.bash
```

Display the robot in RViz2:

```bash
ros2 launch tamara_description display.launch.py
```

Run `ros2_control` with mock hardware (`joint_state_broadcaster`, `arm_controller`, `gripper_controller`):

```bash
ros2 launch tamara_description controller.launch.py
```

Spawn the robot in Modern Gazebo (`ros_gz_sim`):

```bash
ros2 launch tamara_description gazebo.launch.py
```
