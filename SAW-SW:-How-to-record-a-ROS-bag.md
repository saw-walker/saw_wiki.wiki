# Recording a ROS Bag

## Introduction

ROS (Robot Operating System) bags are a convenient way to record and playback ROS topic data. This guide will walk you through the process of recording data into a ROS bag file.

## Prerequisites

- ROS installed on your system or the SW raspberrypi
- A ROS workspace set up
- An active ssh terminal in the SW raspberrypi (`ssh@192.168.4.2`)

## Steps

1. **Launch ROS Master**: Before recording data, make sure ROS Master is running. If not, start it using the following command:
   ```bash
   roscore
   ```

2. **Launch Nodes**: Launch the nodes whose data you want to record. This could be your robot hardware interface, simulation environment, or any other ROS node.
   ```bash
   roslaunch my_package my_launch_file.launch
   ```

3. **Record Bag**: Open a new terminal window and use the `rosbag` command-line tool to record data.
   ```bash
   rosbag record -a -O your_bag_file.bag
   ```
   This command records all active ROS topics. You can specify specific topics if needed by replacing `-a` with the topic names separated by spaces. Make sure to replace the `name_for_file` for your desired file name.

4. **Stop Recording**: When you've recorded enough data, stop the recording process by pressing `Ctrl + C` in the terminal where `rosbag record` is running.

5. **Verify Bag**: Optionally, you can verify the recorded bag file using the `rosbag info` command.
   ```bash
   rosbag info <your_bag_file.bag>
   ```

## Tips

- **Specify Topics**: Instead of recording all topics, specify only the topics you need. This reduces the file size and makes it easier to manage.
- **Check Disk Space**: Make sure you have enough disk space available, as ROS bags can grow in size quickly, especially for long recordings.
- **Image topics:** Recording image topics can take a lot of disk space, make sure to only record these when needed. If that's the case, use the compressed image.

