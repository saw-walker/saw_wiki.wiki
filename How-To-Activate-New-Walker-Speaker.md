# Activating the New Walker Speaker

Initially, make sure the speaker USB is connected to the Raspberry Pi.

# Steps
1. **Modify the Raspberry Pi Configuration:** Check that the 'USB Audio' is the main Raspberry PI Speaker Output, launching the following code in the Raspberry Pi terminal:

   ```bash
   sudo raspi-config
   ```
Then, Navigate to 'System Options', select 'S2 Audio', and select 'USB Audio'.


2. **Test Speaker**: Initially launch the `roscore` in Raspberry Pi Terminal:
  
   ```bash
   roscore
   ```

 Then activate the speaker node by launching the following node at the Raspberry Pi terminal:

   ```bash
   rosrun saw_sw_base speaker_node.py
   ```

Then, play a sound by launching the following code in the Raspberry PI Terminal:
   ```bash
   rostopic pub /say std_msgs/String "data: 'This is a Speaker Test'"
   ```

# Tips and Tricks

1. **Activate Speaker**: Activate the speaker, launching the following command at Rasberry PI terminal:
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
