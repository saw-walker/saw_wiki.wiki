# Activating the New Walker Speaker

Initially, make sure the speaker USB is connected to the Raspberry Pi. (All codes are launched in Raspberry Pi Terminal)

# Steps
1. **Test Mic:** Launch the following code in the Raspberry Pi terminal:

   ```bash
   test-mic
   ```
Then, Navigate to 'System Options', select 'S2 Audio', and select 'USB Audio'.

2. **Run Speaker**: 
 
   ```bash
   rosrun saw_sw_base speaker_node.py
   ```

3. **Run Speaker**: 
 
   ```bash
   rosrun saw_sw_base speaker_node2.py
   ```

4. **Activate Chat GPT**:
   ```bash
   python3 catkin_ws/src/saw_sw/saw_sw_base/scripts/gpt_node.py
   ```

5. **Activate Mic**:

   ```bash
   cd catkin_ws/src/saw_sw/saw_sw_base/scripts
   ```
Then, launch the following code at address of `catkin_ws/saw_sw/saw_sw_base/scripts`  
   
   ```bash
   python3 mic3.py
   ```
