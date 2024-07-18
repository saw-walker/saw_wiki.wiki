Training: #Session_16 

At this interface level, the walker begins to interact with the user, offering feedback on their daily living activities. 

# Start ROS Modules

1. In the first terminal, start `roscore`:

    ```bash
    roscore
    ```

2. Depending on your application, you might want to launch different modules of the smart walker.

    * **Full Launch:** This will launch all the sensors and actuators of the smart walker, except for the camera.

      ```bash
      ros-full
      # or
      roslaunch saw_sw_base full.launch 
      ```

    * **Feedback Launch:** This will launch the main feedback outputs of the smart walker, i.e., lights, haptics, and speaker.

      ```bash
      ros-feedback
      # or
      roslaunch saw_sw_base feedback_outputs.launch 
      ```

    * **Web Application:** This will launch a websocket server and the web application. This involves two parts:

      **First, the websocket server:**

      ```bash
      ros-bridge
      # or
      roslaunch rosbridge_server rosbridge_websocket.launch 
      ```

      **Second, the web app:**

      ```bash
      run-web
      ```

      Alternatively, you can do it by running the following commands:

      ```bash
      cd /home/pi/catkin_ws/src/saw_sw/saw_sw_web/interface
      npm start
      ```       

    * **Single Node:** You can also run single nodes with specific behaviors or programs. For instance, a ROS node that asks for user preferences regarding the feedback channels can be executed as follows:

      ```bash
      rosrun saw_sw_behaviors adl_study.py
      ```

      Then, in another Raspberry Pi terminal, launch:
      
      Either for High Interface: 

      ```bash
      rosservice call /adl_study/set_interaction_mode "data: 'High'"
      ```
     
      Or for Low Interface: 
      
      ```bash
      rosservice call /adl_study/set_interaction_mode "data: 'Low'"
      ```
      
      Then, in the next line of the Raspberry Pi terminal, launch:
      
      ```bash
      rosservice call /adl_study/set_activity_state "data: 'start'"
      ```  

      For `Guidance` mode, use 1 for left, 2 for forward, 3 for right, and 0 for stop.
      
      Once one mode is stopped, launch the following command:
      
      ```bash
      rosservice call /adl_study/set_activity_state "data: 'start'"
      ```  
      
      To start the next mode, e.g., `reminder` mode.
      
      To modify the `Mode`, edit the file named "adl_study.py" to change the lines 31 and 32 associated with:

       ```python
       self.inner_activities = rospy.get_param('inner_activities',['guidance','reminder', 'sit to stand', 'stand to sit', 'walk'])
       ```
        
       Or, change the `False` to `True` in the following:
 
       ```python
       self.randomise_activities = rospy.get_param('randomise_activities', False)
       ```    
       
       Once it pauses between two modes, you can kill and stop it; otherwise, it will freeze. 

       To change the name of the user, modify line 30 and change 'Mohammad' to the name of the user:
    
       ```python
       self.user_name = rospy.get_param('user_name', 'Mohammad')
       ```