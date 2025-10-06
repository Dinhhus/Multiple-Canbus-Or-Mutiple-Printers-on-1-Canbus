# Multiple-Canbus-Or-Mutiple-Printers-on-1-Canbus

Multiple Printers instance on 1 canbus is impossible

It’s not currently possible to run multiple separate printers that use the same canbus. Doing so would require code changes, and for what it is worth, implementing that seems like it adds long-term maintenance costs for too small a niche use case. (If you’re interested in playing with the code, you’ll need to look at how Klipper assigns a unique canbus_nodeid to each node ( CANBUS protocol - Klipper documentation ) ).

In contrast, it should be possible to bring up multiple canbus interfaces - one per printer. One needs to make sure the Linux can interface names are stable and supply those interface names in each printer.cfg file (as it seems you have figured out).

Cheers,
-Kevin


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
