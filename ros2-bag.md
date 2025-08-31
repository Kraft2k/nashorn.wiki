
### Install 

sudo apt install python3-rosbag

### Record in file my_data.bag only topic /system_health/temperature/celsius

ros2 bag record -o my_data.bag /system_health/temperature/celsius

### Play 

ros2 bag play my_data.bag
