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

4. **Record LAndmark Data**: Launch the following command at the Rasberry Pi terminal, writing your filename instead of "TestFile": 

   ```bash
   record_nocam -o TestFile.bag
   ```

5. **Activate Microphone**: Navigate to the specified directory at the Raspberry Pi terminal:
   ```bash
   ~catkin_ws/src/speaker_test/scripts
   ```
   Then run the following command to activate Chat GPT:
   ```bash
   python3 mic3.py
   ```