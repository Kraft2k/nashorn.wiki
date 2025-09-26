### on noshorn 

ros2 launch rplidar_ros rplidar_s2_launch.py

ros2 run mobile_base_unit mobile_base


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

### Watch logs of gnss_stack.service

journalctl -u gnss_stack.service -f

### Watching FPV image

rtsp://192.168.144.25:8554/main.264