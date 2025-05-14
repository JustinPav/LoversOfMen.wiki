# Perception & Sensing
The purpose of Perception and sensing is to provide the system with information about the working environment around it detecting desired objects and identifying potential obstacles which may cause collisions. This is so that the UR3e robot may be able to determine which trajectories to follow in order to complete the pickup and place task. It uses the Intel-Realsense wrapper which allows the integration of a Realsense camera into ROS-2. 
| Element | Description |
|--------|-------------|
| `/camera/camera/infra1/image_rect_raw` *(topic)* | Subscribes to Intel-Realsense image stream. |
| `/camera/depth/image_rect_raw` *(topic)* | Subscribes to depth data information. |
| `detection/depth` *(topic)* | Publishes the depth data information centered on the face of the detected object. |
| `refdet.cpp` | Main node source file that detects the desired object for pickup and place task. |
| `rs_launch.py` | Launch file which integrates the data from the Realsense camera into ROS2 as a subscribe-able topics. |

---

# Trajectory Planning & Motion Control 
## Purpose
The purpose of this subsystem is to plan and execute collision-free motion trajectories for the UR3e robot during the pick-and-place task. It leverages the MoveIt Task Constructor (MTC) framework to construct a multi-stage manipulation plan that includes approaching, grasping, lifting, transporting, and placing blocks. The subsystem is responsible for integrating perception-derived poses, generating appropriate robot motions, and safely executing them on the physical robot.

## Key Topics, Services, and Files

| Element | Description |
|--------|-------------|
| `/initial_block_poses` *(topic)* | Subscribes to initial block poses published as `geometry_msgs::msg::PoseArray`. |
| `/goal_block_poses` *(topic)* | Subscribes to goal block poses published as `geometry_msgs::msg::PoseArray`. |
| `mtc_task_node.cpp` | Main node source file that sets up the MTC task, subscribes to input poses, and triggers task execution. |
| `mtc_task.hpp` | Header file for the `MTCTaskNode` class, encapsulating the task setup, configuration, and execution logic. |
| `ur3e_moveit_config/` | MoveIt configuration package including planner settings, joint limits, and robot semantics (SRDF). |
| `launch/mtc_task.launch.py` | Launch file (if used) that starts the MTC node and supporting components such as MoveIt and RViz. |

---

# Grasping & Manipulation 
This subsystem focuses on the integration and control of the RG2 gripper attached to the UR3e robotic arm. To enable grasping functionality, the RG2 gripper’s URDF model was merged with the UR3e’s robot description, ensuring a complete kinematic chain from the robot base to the gripper fingers. The MoveIt! configuration package was then updated to include the gripper in the planning group by defining joint limits and adding the `finger_width_joint` to the Semantic Robot Description Format (SRDF). This allowed MoveIt! to plan and execute grasping motions such as opening and closing the gripper by targeting specific joint positions within the motion planning pipeline. These configurations enabled seamless integration of the gripper into the overall pick-and-place task. 

---

# System Integration & User Interface 
The purpose of this system is to connect the perception subsystem to the UR3 subsystem. By subscribing to the coordinates and letters of each block detected by the perception node the letter sort can take a random and unordered set of letters and unscramble them to spell the longest word possible. The integration node will then organise the characters into an array each with its own position which is the goal pose. This array will then be published to for the UR3 nodes to subscribe to.

Additionally, there is the GUI. This GUI removes much of the automation and allows instead for direct user input to run each step one-by-one. The GUI also features its own E-Stop which ends the operation of the UR3 if it is already in motion.


| Element | Description |
|--------|-------------|
| `PoseSubsriber.cpp` | Node to subscribe to initial block poses |
| `PosePublisher.cpp` | Node to publish goal block poses |
| `LetterSort.cpp` | Letter sorting program that subscribes to perception node, sorts given letters into longest word possible and publishes to UR3 node |
| `python3 src/main.py` | Launch file which runs the system-wide GUI |


---