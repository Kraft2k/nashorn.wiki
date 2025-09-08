Итак, у меня есть электрический трактор (длина 120 см, ширина 70 см, масса около 70 кг)  с дифференциальным приводом на стоит ublox модуль С102-F9R-0-00 c s/n 000000078 с обновленной  версией прошивки  HPS 1.30. Для получения навигационных данных я использую ROS2 пакет   https://github.com/olvdhrm/RTK_GPS_NTRIP/tree/main/ublox_gps , конфигурационный файл сейчас выглядит так 
ublox_gps_node:
  ros__parameters:
    debug: 1                    # Для отладки
    device: /dev/ttyACM0
    frame_id: gps
    rate: 1.0                   # 1 Гц для совместимости
    nav_rate: 1                 # 1 цикл
    dynamic_model: "automotive" # Оставляем
    configure_rate: false        # Отключаем настройку частоты
    configure_nav_settings: false # Отключаем настройку NAV5
    configure_gnss: false       # Отключаем настройку GNSS
    configure_inf: false        # Отключаем настройку сообщений INF
    
    uart1:
      baudrate: 460800          # Оставляем
      configure: false          # Отключаем настройку UART
    
    gnss:
      glonass: true
      beidou: true
      gps: true
      qzss: true
      galileo: true
      imes: false
    
    tmode3: 0                  # Режим ровера
    configure_tmode3: false    # Отключаем настройку TMODE3
    
    inf:
      all: false              # Отключаем информационные сообщения
    
    publish:
      aid:
        all: false
      nav:
        all: false
        att: true             # Ориентация (yaw)
        pvt: true             # Положение
        status: true          # Статус RTK
        relposned: true       # Относительная позиция. Поправки  RTCM  ublox модуль на тракторе получает по UPD с  базовой станции sudo str2str -in tcpcli://192.168.1.88:3000 -out serial://ttyACM0:115200. На базовой станции запущена эта команда sudo str2str -in serial://ttyACM0:115200#ubx -out tcpsvr://:3000 -msg 1005,1077,1087,1097,1127,1230. Модуль ublox я настраиваю с помощью u-center версии 25.03. В этой версии есть разделы Messages View, Configuration View и Generation 9 Configuration View. В итоге я хочу получить точные gps-координатыи стабильный yaw. Когда я запускал на версии прошивки 1.0, то пакет gps_ublox запускался без ошибок, сейчас лог выглядит так: ros2 launch ublox_gps ublox_gps_node-launch.py
[INFO] [launch]: All log files can be found below /home/orangepi/.ros/log/2025-09-08-18-44-29-020934-orangepi5b-3618
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [ublox_gps_node-1]: process started with pid [3619]
[ublox_gps_node-1] [INFO] [1757346269.703739352] [ublox_gps_node]: U-Blox: Opened serial port /dev/ttyACM0
[ublox_gps_node-1] [DEBUG] [1757346270.204416327] [ublox_gps_node]: U-Blox: Set ASIO baudrate to 115200
[ublox_gps_node-1] [DEBUG] [1757346270.705714205] [ublox_gps_node]: U-Blox: Set ASIO baudrate to 230400
[ublox_gps_node-1] [DEBUG] [1757346271.206660073] [ublox_gps_node]: U-Blox: Set ASIO baudrate to 460800
[ublox_gps_node-1] [DEBUG] [1757346271.206714318] [ublox_gps_node]: Configuring UART1 baud rate: 460800, In/Out Protocol: 35 / 1
[ublox_gps_node-1] [INFO] [1757346271.227967617] [ublox_gps_node]: EXT CORE 1.00 (a59682), HW VER: 00190000
[ublox_gps_node-1] [DEBUG] [1757346271.228027112] [ublox_gps_node]: ROM BASE 0x118B2060
[ublox_gps_node-1] [DEBUG] [1757346271.228053359] [ublox_gps_node]: FWVER=HPS 1.30
[ublox_gps_node-1] [DEBUG] [1757346271.228066775] [ublox_gps_node]: PROTVER=33.30
[ublox_gps_node-1] [DEBUG] [1757346271.228078149] [ublox_gps_node]: MOD=ZED-F9R
[ublox_gps_node-1] [DEBUG] [1757346271.228089523] [ublox_gps_node]: GPS;GLO;GAL;BDS
[ublox_gps_node-1] [DEBUG] [1757346271.228100605] [ublox_gps_node]: SBAS;QZSS
[ublox_gps_node-1] [INFO] [1757346271.241404951] [ublox_gps_node]: U-Blox Firmware Version: 9
[ublox_gps_node-1] [WARN] [1757346271.247682221] [ublox_gps_node]: Nav Rate recommended to be 1 Hz
[ublox_gps_node-1] [DEBUG] [1757346271.248392949] [ublox_gps_node]: Configuring measurement rate to 250 ms and nav rate to 1 cycles
[ublox_gps_node-1] [ERROR] [1757346271.249636504] [ublox_gps_node]: U-blox: received NACK: 0x06 / 0x08
[ublox_gps_node-1] [FATAL] [1757346271.259201727] [ublox_gps_node]: Error configuring u-blox: Failed to set measurement rate to 250ms and navigation rate to 1