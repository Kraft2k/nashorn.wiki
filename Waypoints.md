ros2 launch gnss_waypoints_nav dual_ekf_navsat.launch.py

### Запустить чистое окружение 

env -i bash --noprofile --norc -c 

source /opt/ros/humble/setup.bash

PARAMS=/home/orangepi/ros2_ws/src/gnss_waypoints_nav/config/nav2_params.yaml

ros2 launch nav2_bringup navigation_launch.py params_file:=$PARAMS

