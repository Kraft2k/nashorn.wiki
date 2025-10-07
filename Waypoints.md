ros2 launch gnss_waypoints_nav dual_ekf_navsat.launch.py

### Запустить чистое окружение 

env -i bash --noprofile --norc 

source /opt/ros/humble/setup.bash

PARAMS=/home/orangepi/ros2_ws/src/gnss_waypoints_nav/config/nav2_params.yaml

ros2 launch nav2_bringup navigation_launch.py params_file:=$PARAMS


---------------------------------------------------------------------------


### Start full stack

ros2 launch gnss_waypoints_nav full_stack.launch.py \
  nav2_params:=$(ros2 pkg prefix gnss_waypoints_nav)/share/gnss_waypoints_nav/config/nav2_params.yaml \
  use_sim_time:=false

### Быстрая проверка

ros2 topic echo --once /ublox_gps_node/fix

ros2 topic echo --once /imu/data

ros2 topic echo --once /odometry/gps_fixed | grep child_frame_id   # → base_link

ros2 topic echo --once /odometry/global

ros2 lifecycle get /bt_navigator

ros2 lifecycle get /controller_server

ros2 lifecycle get /planner_server

### Run on waypoints

ros2 run nav2_gps_waypoint_follower_demo logged_waypoint_follower ~/waypoints.yaml
