# RTCM3 only for one client on tcp

### on server:

str2str   -in  serial://ttyACM1:115200#rtcm3   -out tcpsvr://:2101

### on client:

str2str -in tcpcli://10.0.0.3:2101

# NTRIP caster

### Remove 

docker rm -f ntripcaster 2>/dev/null

### Run

docker run -d --name ntripcaster --restart unless-stopped \
  --network host \
  -v ~/ntripcaster/ntripcaster/conf:/usr/local/ntripcaster/conf:ro \
  -v ~/ntripcaster/ntripcaster/logs:/usr/local/ntripcaster/logs \
  ntripcaster

### watch logs

docker logs -f ntripcaster


docker logs -f --since 2h ntripcaster


docker logs --since '2025-09-28T00:00:00+02:00' \
            --until '2025-09-29T00:00:00+02:00' ntripcaster

---------------------------------------------

### cat ntripcaster.conf

rp_email kraft2k@yandex.ru

server_name localhost

port 2101

encoder_password p

/BASE:rover:123

### edit clients

cat > /home/base/ntripcaster/ntripcaster/conf/ntripcaster.conf << 'EOF'
rp_email kraft2k@yandex.ru
server_name localhost
port 2101

encoder_password p
/BASE:test:123
EOF

________________________________________________________


### cat sourcetable.dat

CAS;10.0.0.4;2101;NtripCaster;Private;0;RUS;56.26770;38.13050;http://10.0.0.4:2101/
STR;BASE;Neftyanik_SP;RTCM 3.2;;2;GPS+GLO+GAL+BDS;NET;RUS;56.26770;38.13050;0;0;NTRIP;none;B;N;0;;


-----------------------------------------------------------------

### Translate RTCM3 from ublox to NTRIP CASTER

sudo /usr/local/bin/ntrip_push_watch.py

