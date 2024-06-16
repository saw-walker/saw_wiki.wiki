# Activating the New Walker Speaker

First, ensure the speaker USB is connected to the Raspberry Pi.

# Steps
1. **Modify the Raspberry Pi Configuration:** Verify that 'USB Audio' is the main Raspberry Pi speaker output by launching the following command in the Raspberry Pi terminal:

   ```bash
   sudo raspi-config
   ```
   Then navigate to 'System Options', select 'S2 Audio', and choose 'USB Audio'.

2. **Test the Speaker:**
   - Start by launching `roscore` in the Raspberry Pi terminal:

     ```bash
     roscore
     ```

   - Next, activate the speaker node by launching the following node in the Raspberry Pi terminal:

     ```bash
     rosrun saw_sw_base speaker_node.py
     ```

   - Finally, play a sound by executing the following command in the Raspberry Pi terminal:

     ```bash
     rostopic pub /say std_msgs/String "data: 'This is a Speaker Test'"
     ```

# Tips and Tricks

1. **Connected USB Devices:** To identify which USB devices are connected to the Raspberry Pi, use the following command in the Raspberry Pi terminal:

   ```bash
   lsusb
   ```

2. **Kernel Messages:** To monitor messages from the Linux kernel and drivers, run the following command in the Raspberry Pi terminal:

   ```bash
   dmesg
   ```

3. **Noise Test:** Navigate to the desired directory and play a sound:

   ```bash
   cd catkin_ws/src/saw_sw/saw_sw_base/scripts/utils
   aplay notification.mp3
   ```

4. **Volume Control:** Adjust the volume using the following command in the Raspberry Pi terminal:

   ```bash
   alsamixer
   ```

5. **List of Playback Hardware Devices:**

   ```bash
   aplay -l
   ```

6. **Access to Raspberry Pi Folder:** Open the folders using one of the following options:

   ```bash
   sftp://192.168.4.2/
   ```
   Or
   ```bash
   ssh://192.168.4.2/
   ```
   User: `pi`  
   Pass: `admin`

