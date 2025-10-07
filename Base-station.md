
timeout 20s str2str -in ntrip://rover:123@10.0.0.4:2101/BASE -out file:///tmp/rtcm.bin

python3 rtcm3_check.py /tmp/rtcm.bin --duration 20