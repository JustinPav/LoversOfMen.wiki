# Launch Commands
1. Start the robot simulation:
   ```bash
   ros2 launch ur3e_rg2_control start_robot.launch.py ur_type:=ur3e onrobot_type:=rg2 robot_ip:=<robot_ip_here>
   ```
2. Launch the MoveIt configuration:
   ```bash
   ros2 launch ur3e_rg2_moveit_config ur_onrobot_moveit.launch.py ur_type:=ur3e onrobot_type:=rg2
   ```
3. Launch the MTC task:
   ```bash
   ros2 launch mtc mtc.launch.py ur_type:=ur3e onrobot_type:=rg2
   ```
4. Launch the Perception wrapper:
    ```bash
   ros2 launch realsense2_camera rs_launch.py enable_color:=false enable_infra1:=true enable_infra1:=false enable_depth:=true
   ```
5. Launch the Perception nodes:
    ```bash
   ros2 run tf2_ros static_transform_publisher \ 0 0 0 0 0 0 camera_infra1_frame world

   ros2 run perception refdet   --ros-args -p ref_image_paths:=" 
   ['/home/alexander/LoversOfMen/images/F.png','/home/alexander/LoversOfMen/images/A.png','/home/alexander/LoversOfMen/images/I.png']"   -p 
   world_frame:="map" 
   ```
6. Launch the GUI:
    ```bash
   python3 src/main.py
   ```
7. Launch the integration nodes
    ```bash
    ross2 launch integration coordinates_publisher coordinate_subscriber letter_sort

# Expected Outcome
- The perception node will detect block locations and send them to the word sorting node.
- The word sorting node will unscramble them and then publish inital and goal positions for the blocks.
- The robot will pick up blocks from their initial positions and place them at the goal positions.
![Monitoring the Pick and Place Task](https://github.com/JustinPav/LoversOfMen/blob/main/images/Trajectory_in_motion.png)
- The robot will display that the task has been executed.

---