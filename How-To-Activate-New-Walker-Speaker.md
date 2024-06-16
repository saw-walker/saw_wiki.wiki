# Activating the New Walker Speaker

Initially, make sure the speaker USB is connected to the Raspberry Pi.

# Steps
1. **Modify the Raspberry Pi Configuration:** Check that the 'USB Audio' is the main Raspberry PI Speaker Output, launching the following code in the Raspberry Pi terminal:

   ```bash
   sudo raspi-config
   ```
Then, Navigate to 'System Options', select 'S2 Audio', and select 'USB Audio'.


2. **Full Launch**: This will launch all the sensors and actuators of the smart walker, except for the camera. This can be done by running the following command at the Raspberry Pi terminal:
   ```bash
   ros-full
   ```


3. **Activate Speaker**: Activate the speaker, launching the following command at Rasberry PI terminal:
   ```bash
   rosrun saw_sw_base speaker_node2.py
   ```

4. **Activate Chat GPT**: Navigate to the specified directory at the Raspberry Pi terminal:
   ```bash
   ~catkin_ws/src/saw_sw/saw_sw_base/scripts
   ```
   Then run the following command to activate Chat GPT:
   ```bash
   python3 gpt_node.py
   ```

5. **Activate Microphone**: Navigate to the specified directory at the Raspberry Pi terminal:
   ```bash
   ~catkin_ws/src/speaker_test/scripts
   ```
   Then run the following command to activate Chat GPT:
   ```bash
   python3 mic3.py
   ```
