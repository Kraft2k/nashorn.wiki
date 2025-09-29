### Быстрая проверка сети 

ip addr show wwan0 | sed -n '1,10p'

ip route | head -n 10

curl -I https://1.1.1.1

curl -I https://example.com