## Without caster

### on server:

str2str   -in  serial://ttyACM1:115200#rtcm3   -out tcpsvr://:2101

### on client:

str2str -in tcpcli://10.0.0.3:2101

### NTRIP caster

docker rm -f ntripcaster 2>/dev/null

docker run -d --name ntripcaster --restart unless-stopped \
  --network host \
  -v ~/ntripcaster/ntripcaster/conf:/usr/local/ntripcaster/conf:ro \
  -v ~/ntripcaster/ntripcaster/logs:/usr/local/ntripcaster/logs \
  ntripcaster

cat cat ntripcaster.conf

rp_email kraft2k@yandex.ru

server_url http://10.0.0.4:2101

server_name localhost

port 2101

encoder_password SuperEnc123

/BASE:rover:Secret123


