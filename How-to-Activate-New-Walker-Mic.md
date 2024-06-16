Here's the revised guide with corrections for clarity and consistency:

# Activating the New Walker Speaker

Initially, make sure the speaker USB is connected to the Raspberry Pi. (All commands are executed in the Raspberry Pi Terminal)

# Steps

1. **Test Mic:** Launch the following command in the Raspberry Pi terminal:

   ```bash
   test-mic
   ```

2. **Run Speaker (Node 1):**

   ```bash
   rosrun saw_sw_base speaker_node.py
   ```

3. **Run Speaker (Node 2):**

   ```bash
   rosrun saw_sw_base speaker_node2.py
   ```

4. **Activate Chat GPT:**

   ```bash
   python3 catkin_ws/src/saw_sw/saw_sw_base/scripts/gpt_node.py
   ```

5. **Activate Mic:**

   ```bash
   cd catkin_ws/src/saw_sw/saw_sw_base/scripts
   ```
   Then, launch the following command:

   ```bash
   python3 mic3.py
   ```