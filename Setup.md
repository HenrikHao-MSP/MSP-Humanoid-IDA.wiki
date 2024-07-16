---

# Platform
**Jetson Xavier and Raspberry Pi**

# Requirements
- **Python**: Version 3.8 or higher
- **ROS Foxy**: For detailed installation instructions, please visit [ROS Foxy Installation Guide](https://docs.ros.org/en/foxy/Installation.html).

## Why Foxy?
Although Ubuntu 22.04 is supported in Jetpack 6, it is not compatible with Jetson Xavier. Therefore, for systems running Ubuntu 20.04, ROS Foxy is the recommended version.

# How to use this repository
0. **Clone it locally**: 
   ```bash
   git clone https://github.com/HenrikHao-MSP/MSP-Humanoid-IDA.git
   ```

1. **Source the ROS Setup Script**: Ensure ROS Foxy is sourced in your terminal session. This can be done using:
   ```bash
   source /opt/ros/foxy/setup.bash
   ```

2. **Navigate to Your Workspace**: Assuming the repository is a ROS package, you should navigate to the root of your workspace where the package is located. If it’s not already set up as a workspace, you might need to create one. For instance:
   ```bash
   mkdir -p ~/ros_workspace/src
   cd ~/ros_workspace/src
   ```

3. **Build the Workspace**: Use `colcon`, the build tool recommended for ROS 2, to compile your package:
   ```bash
   cd ~/ros_workspace
   colcon build
   ```

4. **Source the Local Workspace**: After building, you need to source the local workspace to make ROS aware of the new packages:
   ```bash
   source ~/ros_workspace/install/setup.bash
   ```

5. **Run the ROS Node**: Finally, you can run a node from the ROS package. Assuming the package contains a node called `my_node`, you would start it with:
   ```bash
   ros2 run <package_name> my_node
   ```

Here `<package_name>` is the name of the ROS package you have cloned, and `my_node` is the name of the executable you want to run. You can find the package name and executable names in the `package.xml` and `CMakeLists.txt` files of your ROS package.


---
