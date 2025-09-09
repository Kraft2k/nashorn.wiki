### on server:

str2str   -in  serial://ttyACM1:115200#rtcm3   -out tcpsvr://:2101

### on client:

str2str -in tcpcli://10.0.0.3:2101