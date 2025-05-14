## Project Overview
The Pick-and-place project aims to utilise a robot with an end effector manipulator to identify and sort a group of items. Our project specifically identifies the initial poses of a variety of alphabet blocks and then manipulates them in order to spell a word by placing the blocks in order.

This project demonstrates robotic block manipulation using the MoveIt Task Constructor (MTC) framework with a UR3e robot and an RG2 gripper. It combines this framework with a perception node which is utilised to identify the inital locations of the blocks which is then sent to a word solver to produce the longest word with the given letters.
**Key Features:**
- Block manipulation using MoveIt Task Constructor.
- Integration with UR3e robot and RG2 gripper.
- Perception using a Realsense D435.
- Interactive UI to communicate between nodes and inspect the job progress.

**Subsystems:**
- Perception & Sensing
- Trajectory Planning & Motion Control 
- Grasping & Manipulation 
- System Integration & User Interface 