You will usually want to have a fixed ip if you are doing robotics, so you have a standard ip to connect to. In my case I wanted 192.168.1.7 to do this,

    sudo -s
    connmanctl config wifi_f45eab2f1ee1_6372797774616c_managed_psk --ipv4 manual 192.168.1.7 255.255.255.0 192.168.1.1
    exit
    substitute your own wifi connection of course, and use your own ip as desired. 