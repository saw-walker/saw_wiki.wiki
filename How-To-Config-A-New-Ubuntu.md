# Config A New Ubuntu

Initially, install the Ubuntu according to the instructions. Then follow the following steps.

# Steps

1. **ssh pi:** Launch the following command in your personal laptop terminal:

   ```bash
   sudo nano .ssh/config
   ```
Then, type the following code in the opened window:
   ```bash
Host pi
   Hostname 192.168.4.2
   Port 22
   User pi

Host github.com
  Hostname ssh.github.com
  Port 443
  User git
   ```

2. **Run Speaker (Node 1):**

   ```bash
   rosrun saw_sw_base speaker_node.py
   ```
