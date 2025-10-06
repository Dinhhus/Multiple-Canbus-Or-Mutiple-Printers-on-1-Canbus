# Multiple-Canbus-Or-Mutiple-Printers-on-1-Canbus

https://klipper.discourse.group/t/multiple-printers-on-a-single-can-bus-a-cautionary-tale/19750/7

    [mcu]
    canbus_uuid: a7ab2988109b #Cu gan vao may
    canbus_interface: can0

In other Printers

    [mcu]
    canbus_uuid: a530b159c082
    canbus_interface: can1
    
Co the dat ten cho canbus

https://klipper.discourse.group/t/setting-up-udev-rules-for-multiple-canbus-interfaces/16211/9

     udevadm info -a -p $(udevadm info -q path -p /sys/class/net/can1)| grep serial| head -n 1
