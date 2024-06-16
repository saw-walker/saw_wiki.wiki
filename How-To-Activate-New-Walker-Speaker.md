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

1. **Connected USB to Raspberry PI **: In order to recognize which USBs are connected to Raspberry PI, launch the following command at the Rasberry PI terminal:
   ```bash
   lsusb
   ```
2. **Kernel Messages**: In order to monitor the messages from Linux Kernel and drivers, launch the following command in Raspberry Pi Terminal:
   ```bash
   dmesg
   ``` 
3. **Noise Test**: Navigate to the following address by launching the following code:


   ```bash
   cd catkin_ws/src/saw_sw/saw_sw_base/scripts/utils
   ```  

Then, launch the following code at address of `catkin_ws/src/saw_sw/saw_sw_base/scripts/utils` of Raspberry Pi Terminal:


   ```bash
   aplay notification.mp3
   ``` 

4. **Volume Control**: write the following code in Raspberry Pi Terminal:

   ```bash
   alsamixer
   ``` 

5. **List of Playback Hardware Device**:

  ```bash
  aplay -l
  ``` 


6. **Access to Raspberry Pi Folder**: Open the folders and there is two options:

  ```bash
  sftp://192.168.4.2/
  ``` 
Or
   ```bash
  ssh: //192.168.4.2/
   ``` 
User: `pi` and Pass: `admin`.

5.