# Connect Battery
Using the powerbank connect:

* USBA to OUT3 (middle one), double click the powerbank to turn it off before proceeding
* USBC to OUT1

# Wait for Boot Sound
Once the boot process is complete:

1. The walker will say "My local IP address is 192.168.4.2". Pay close attention to the last number, as it is important to connect to the walker.
2. Check wifi connection in the top right corner of the walker screen.

# Connection from External Computer

Using an external computer with Linux:

1. Connect to the same wifi that the walker is already connected. Normally it is: sw-wifi
2. Open terminator (Ctrl + Alt + T) and setup at least 6 terminals.
3. Broadcast input to all the terminals using Alt + A.
4. Establish SSH connection using: 

    `ssh pi@192.168.4.2   # Note that X is from the local IP address previously obtained `

5. The password is 2023.

# Start ROS modules

1. In the first terminal start roscore:
  
    `roscore`

2. Depending on your application you might want to launch different modules of the smart walker.

    * **Full Launch:** This will launch all the sensors and actuators of the smart walker, except for the camera.

      `ros-full` or 

      `roslaunch saw_sw_base full.launch` 

    * **Feedback Launch:** This will launch the main feedback outputs of the smart walker, i.e., lights, haptics, and speaker.

      `ros-feedback` or 

      `roslaunch saw_sw_base feedback_outputs.launch` 

    * **Web Application:** This will launch a websocket server and the web application. This involves two parts:

      First, the websocket server:

      `ros-bridge` or 

      `roslaunch rosbridge_server rosbridge_websocket.launch` 

      Second, the web app:

      ```bash
      run-web
      ```

      Alternatively, you can do it by running the following commands:

      ```bash
      cd /home/pi/catkin_ws/src/saw_sw/saw_sw_web/interface
      npm start
      ```       

    * **Single Node:** You can also run single nodes with specific behaviors or programs. For instance, a ros node that asks for user preferences regarding the feedback channels can be executed as follows:

      `rosrun saw_sw_behaviors sofia_preferences_setup.py`



