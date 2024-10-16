# Access To the Interface in the First Walker

Type the IP Address of `192.168.4.10` in the Browser to go to the Interface page in your machine. 

All commands are executed in the Raspberry Pi Terminal.

# Steps

1. **Activate ROS:** Launch the following command in the Raspberry Pi terminal:

   ```bash
   roscore
   ```

2. **Activate Led Node:** Navigate to the following address: 

   ```bash
   cd catkin_ws
   ```

   Launch the following command in the /catkin_ws:

   ```bash
   rosrun saw_sw_base esp32_cmndr_node.py
   ```

3. **Turn on Leds:** Launch the following command in the Raspberry Pi terminal:

   ```bash
   rostopic pub /lights saw_sw_msgs/Lights "{side: 'left', red: 0, green: 250, blue: 0, brightness: 200}" 
   ```
   or to turn on both leds
   ```bash
   rostopic pub /lights saw_sw_msgs/Lights "{side: 'both', red: 0, green: 250, blue: 0, brightness: 200}" 
   ```