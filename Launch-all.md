### on noshorn 

ros2 launch rplidar_ros rplidar_s2_launch.py

### Run ROS2 Node

ros2 run mobile_base_unit mobile_base

### Mobile base service

sudo systemctl start mobile_base.service

### Watch logs

sudo journalctl -u mobile_base.service


### on orange pi

only for test

sudo str2str -t 3 \
  -in  ntrip://rover:123@10.0.0.4:2101/BASE \
  -out serial://ttyACM0:115200:8:n:1



ros2 launch ublox_gps ublox_gps_node-launch.py


### Launch  all GNSS stack (ublox_gps + NTRIP + ESF + F9R state) with launch file

export NTRIP_PASSWORD='......'   
ros2 launch gnss_aggregator f9r_full.launch.py caster:=10.0.0.4 mount:=BASE user:=rover

### Run GNSS stack (ublox_gps + NTRIP + ESF + F9R state) gnss_stack.service (ENABLE)

ublox_gps + NTRIP + ESF + F9R state

### Run f9r_state_stabilizer

ros2 run gnss_aggregator f9r_state_stabilizer --ros-args \
  -p in_topic:=/gps_f9r/state \
  -p out_topic:=/gps_f9r/state_stable \
  -p flag_topic:=/gps_f9r/yaw_is_held \
  -p hold_on_start:=true \
  -p hold_until_first_valid:=true \
  -p hold_timeout_sec:=0.0 \
  -p seed_yaw_deg:=357.8 \
  -p persist_last_good:=true





### Watch logs of gnss_stack.service

journalctl -u gnss_stack.service -f

### Watching FPV image

rtsp://192.168.144.25:8554/main.264