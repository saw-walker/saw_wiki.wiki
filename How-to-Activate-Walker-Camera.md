# Activating the Walker Camera

Initially, make sure the camera USB is connected to the Raspberry Pi.


# Steps
1. **Launch ROS Master:** Before converting data, make sure the ROS Master is running. If not, start it using the following command at the Raspberry Pi terminal:

   ```bash
   roscore
   ```

1. **Camera Launch**: Activate the camera by running the following command on the Raspberry Pi terminal:
   ```bash
   ros-cam
   ```
   or, 

   ```bash
   ros-full-cam
   ```

   This second command will activate all the sensors and the camera, including the posture-tracking modules.



3. **Display Landmarks**: Launch the following command on the Raspberry Pi terminal to display landmarks:
   ```bash
   rostopic echo /user_landmarks
   ```

4. **Record Landmark Data**: Record the landmark data by running the following command on the Raspberry Pi terminal, replacing "TestFile" with your desired filename:

   ```bash
   record_nocam -o TestFile.bag
   ```

5. **Convert the bag file to CSV file**: Launch the following command at your **PC terminal (Not Rasberry Pi terminal)**: 

   ```bash
   rosrun rosbag_to_csv rosbag_to_csv.py
   ```
  Then, open the file to find the converted CSV file in your PC home directory.


6.  **Display the Camera in Rviz**: To display the Camera and Landmarks in Rviz, open your PC terminal and run the following command:

   ```bash
   rviz
   ```

Then, navigate to **Add** and add **Image** with the type set to **Compressed** and press **OK**. Repeat this process for **Image**, but set the type to **annotated_image** to display the camera in both compressed and landmark modes.

7. **Stop using Rviz**: Since Rviz activates the camera and uses most of the bandwidth, and we only need the landmarks, it is recommended to stop using Rviz and only use it for testing purposes.


