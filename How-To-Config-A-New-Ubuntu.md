# Configure A New Ubuntu

First, install Ubuntu according to the official instructions. Then, follow the steps below.

# Steps

1. **SSH Configuration:**
   Launch the following command in your personal laptop terminal to edit the SSH config file:

   ```bash
   sudo nano ~/.ssh/config
   ```

   Then, add the following code in the opened file:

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

   Save and close the file. Then, source the bash configuration by running:

   ```bash
   source ~/.bashrc
   ```

2. **GitHub SSH Key Setup:**
   - Go to GitHub.
   - Log in and navigate to **Settings** > **SSH and GPG keys** > **New SSH Key**.
   - Use the following details:
     - Title: SSH Key Personal Laptop
     - Key: (This will be generated in the next step)

3. **Generate SSH Key:**
   Search online for "Generating a new SSH Key and adding it to the ssh-agent". Follow the instructions, and use the following command to generate a new SSH key:

   ```bash
   ssh-keygen -t ed25519 -C "sarajchi@gmail.com"
   ```

   When prompted, enter the following file path:

   ```bash
   /home/Mohammad/.ssh/id_personal
   ```

   Then, display the generated key with:

   ```bash
   cat ~/.ssh/id_personal
   ```

   Next, display the public key with:

   ```bash
   cat ~/.ssh/id_personal.pub
   ```

   Copy the output of the public key and paste it into the **Key** section on GitHub. Add the SSH Key.

4. **ROS Installation:**
   Install the full version of ROS Noetic by following the instructions on the ROS Wiki page or by running the following commands:

   ```bash
   sudo apt install ros-noetic-desktop-full
   sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
   sudo apt install python3-rosdep
   rosdep update
   ```

5. **Clone Repository:** 
   Create a workspace directory: `[Session_13]`

   ```bash
   mkdir -p ~/catkin_ws/src
   ```

   Navigate to the workspace:

   ```bash
   cd ~/catkin_ws
   ```

   Build the workspace:

   ```bash
   catkin_make
   ```

   Return to the home directory:

   ```bash
   cd
   ```

   Open and edit the bashrc file:

   ```bash
   nano ~/.bashrc
   ```

   Add the following line at the end of the file:

   ```bash
   source /home/Mohammad/catkin_ws/devel/setup.bash
   ```

   Save and close the file, then source the bash configuration:

   ```bash
   source ~/.bashrc
   ```

   Navigate to the source directory of the workspace:

   ```bash
   cd ~/catkin_ws/src/
   ```

   Clone the repository:

   ```bash
   git clone git@github.com:saw-walker/saw_sw.git
   ```


6. **Add Host to Laptop ROS and Raspberry Pi:** `[Session_14]`

To add the Raspberry Pi host to ROS on your laptop, follow these steps:

1. Open the hosts file on your laptop by running the following command in the terminal:

    ```bash
    sudo nano /etc/hosts
    ```

2. Add the following lines to the file to define the IP addresses and hostnames:

    ```bash
    192.168.4.2   raspberrypi
    192.168.4.3   Mohammad
    ```

3. Save and close the file (press `Ctrl+O`, then `Enter`, and `Ctrl+X`).

Next, repeat the process on the Raspberry Pi to add the laptop host to ROS:

1. Open the hosts file on your Raspberry Pi by running the following command in the terminal:

    ```bash
    sudo nano /etc/hosts
    ```

2. Add the same IP addresses and hostnames to the file:

    ```bash
    192.168.4.2   raspberrypi
    192.168.4.3   Mohammad
    ```

3. Save and close the file (press `Ctrl+O`, then `Enter`, and `Ctrl+X`).


    **7. Enable Communicate with ROS_Master**: To enable your laptop ROS to communicate with Raspberry PI as ROS Master in 
    your Laptop Terminal, modify bashrc as:`[Session_14]`

    ```bash
    nano .bashrc  
    ```

    and add the following to the end of my bashrc:

    ```bash
     export ROS_Master_URI=http://raspberrypi:11311/
    ```
    
    then, source bashrc:
 
    ```bash
    source .bashrc 
    ```
     


