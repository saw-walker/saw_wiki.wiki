# Activating the New Walker Speaker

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

   Launch the following command in the Raspberry Pi terminal:

   ```bash
   rosrun saw_sw_base esp32_cmndr_node.py
   ```

3. **Turn on Leds:** Launch the following command in the Raspberry Pi terminal:

   ```bash
   cd catkin_ws
   ```