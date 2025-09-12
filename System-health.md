
### Tepm of cpu raspi

cat /sys/class/thermal/thermal_zone0/temp

### Install 

git clone https://github.com/RobotX-Workshops/ros2-system-health.git

### Build 

colcon build --packages-select system_health

### Run ROS2 package

ros2 run system_health system_monitor_node

### Comments

[WARN] [1756631372.469539265] [system_monitor]: No controller MAC address provided. Battery monitoring will be disabled.
ERROR:root:Failed to get IP address for eth0
[INFO] [1756631372.507577664] [system_monitor]: System Health Monitor started
VCHI initialization failed
WARNING:root:CPU Voltage reading not available
VCHI initialization failed
