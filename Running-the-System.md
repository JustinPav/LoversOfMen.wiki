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
   ros2 launch realsense2_camera rs_launch.py enable_color:=false enable_infra1:=true enable_depth:=true
   ```
5. Hold the camera in a known location and launch the transform publisher:
    ```bash
    ros2 run tf2_ros static_transform_publisher \ 0.22 0 0.30 0 1.52 0 camera_infra1_frame world
    ```
6. Launch the Perception nodes:
    ```bash
    ros2 run perception refdet   --ros-args -p ref_image_paths:="['/path_to_ros2ws/src/LoversOfMen/images/A.png','/path_to_ros2ws/src/LoversOfMen/images/I.png','/path_to_ros2ws/src/LoversOfMen/images/F.png']"
    ```
6. Launch the letter sorter:
   ```bash
   ros2 run integration letter_sort
   ```
7. Once objects are confirmed in Rviz, publish goal poses:
   ```bash
   ros2 topic pub /goal_block_poses geometry_msgs/msg/PoseArray "poses:
   - position: {x: 0.18, y: 0.35, z: 0.038}
     orientation: {w: 1.0}
   - position: {x: 0.12, y: 0.35, z: 0.038}
     orientation: {w: 1.0}
   - position: {x: 0.06, y: 0.35, z: 0.038}
     orientation: {w: 1.0}
   - position: {x: 0.00, y: 0.35, z: 0.038}
     orientation: {w: 1.0}"
   ```

# Expected Outcome
- The perception node will detect block locations and send them to the word sorting node.
- The word sorting node will unscramble them and then publish inital and goal positions for the blocks.
- The robot will pick up blocks from their initial positions and place them at the goal positions.
![Monitoring the Pick and Place Task](https://github.com/JustinPav/LoversOfMen/blob/main/images/Trajectory_in_motion.png)
- The robot will display that the task has been executed.

---