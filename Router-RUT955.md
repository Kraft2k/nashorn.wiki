# FW version: RUT9XX_R_00.06.08.6 



### Быстрая проверка сети 

ip addr show wwan0 | sed -n '1,10p'

ip route | head -n 10

curl -I https://1.1.1.1

curl -I https://example.com

### Input/Output

https://wiki.teltonika-networks.com/view/RUT955_Input/Output

#!/bin/sh

# Встроенное реле RUT955: sysfs GPIO 32

SYSFS_N=32

P="/sys/class/gpio/gpio$SYSFS_N"

log(){ logger -t relay.sh "$*"; }

# Экспорт при необходимости (аккуратно, с проверкой)

if [ ! -d "$P" ]; then

  echo "$SYSFS_N" > /sys/class/gpio/export 2>/dev/null || true

fi

case "$1" in

  on)

    echo 1 > "$P/value"

    log "relay ON"

    ;;

  off)

    echo 0 > "$P/value"

    log "relay OFF"

    ;;

  toggle)

    CUR=$(cat "$P/value" 2>/dev/null || echo 0)

    if [ "$CUR" = "1" ]; then

      echo 0 > "$P/value"

      log "relay TOGGLE -> OFF"

    else

      echo 1 > "$P/value"

      log "relay TOGGLE -> ON"

    fi

    ;;

  status)

    CUR=$(cat "$P/value" 2>/dev/null || echo 0)

    [ "$CUR" = "1" ] && echo ON || echo OFF

    ;;

  *)

    echo "Usage: $0 {on|off|toggle|status}"

    exit 1

    ;;

esac

