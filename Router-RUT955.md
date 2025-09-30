# FW version: RUT9XX_R_00.06.08.6 



### Быстрая проверка сети 

ip addr show wwan0 | sed -n '1,10p'

ip route | head -n 10

curl -I https://1.1.1.1

curl -I https://example.com

### Input/Output

https://wiki.teltonika-networks.com/view/RUT955_Input/Output