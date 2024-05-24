# Activating the Walker Camera

Initially, make sure the camera USB is connected to the Raspberry Pi.


# Steps
1. **Launch ROS Master:** Before converting data, make sure the ROS Master is running. If not, start it using the following command at the Raspberry Pi terminal:

   ```bash
   roscore
   ```

2. **Camera Launch**: This will activate camera. This can be done by running the following command at the Raspberry Pi terminal:
   ```bash
   ros-cam
   ```


3. **Display Landmarks**: Launch the following command at the Rasberry Pi terminal:
   ```bash
   rostopic echo /user_landmarks
   ```

4. **Record Landmark Data**: Launch the following command at the Rasberry Pi terminal, writing your filename instead of "TestFile": 

   ```bash
   record_nocam -o TestFile.bag
   ```

5. **Convert the bag file to CSV file**: Launch the following command at your **PC terminal (Not Rasberry Pi terminal)**: 

   ```bash
   rosrun rosbag_to_csv rosbag_to_csv.py
   ```
  Then, open the file and find the converted file in your PC home file.
