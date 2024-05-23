# Activating the Walker Mic

Initially, make sure the USB microphone is connected to the Raspberry Pi.

## Introduction
`rosbag_to_csv` is a GUI tool that allows you to convert topics from one or multiple ROS bag files to CSV format.

## Installation

First, clone and compile the package responsible for converting bags to CSVs. Avoid converting bags inside the SW raspberrypi, please use your Ubuntu machine to do so. Depending on your python version, open a terminal and follow the next steps:

### Python3

```bash
$ cd ~/catkin_ws/src  
$ git clone https://github.com/AtsushiSakai/rosbag_to_csv.git  
$ cd ~/catkin_ws && rosdep install -r --ignore-src --from-paths src
$ catkin_make
```

### Python2

```bash
$ cd ~/catkin_ws/src  
$ git clone -b python2 https://github.com/AtsushiSakai/rosbag_to_csv.git  
$ cd ~/catkin_ws && rosdep install -r --ignore-src --from-paths src
$ catkin_make
```

## Steps
1. **Launch ROS Master:** Before converting data, make sure ROS Master is running. If not, start it using the following command:
   ```bash
   roscore
   ```

2. **Start the Node**: Run the following command to start the conversion node:
   ```bash
   rosrun rosbag_to_csv rosbag_to_csv.py
   ```

3. **Select Bag File(s)**: Use the GUI to select one or multiple bag files you want to convert.
   
   Tip: make sure your bag is in a folder and not your home directory. This will help you keep the output CSVs organised.

4. **Select Topics**: Choose the topics you want to save in CSV files.

5. **Wait for Conversion**: A message "Converting..." will be displayed in the terminal. Wait until the conversion finishes.

6. **Finish Conversion**: When the conversion is complete, you'll see a message indicating it.

7. **Locate CSV Files**: The CSV files are generated successfully in the bag directory. The filename format is `(bag_file_name)_(each_selected_topic_name).csv`.
