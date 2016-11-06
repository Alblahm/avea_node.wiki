The instructions to create this service are really simple but are very usefull, because every time the raspberry is restarted, the service is also restarted. Also if any error happens the service restarts automatically. You can download the config files from here:
[https://gist.github.com/johannrichard/0ad0de1feb6adb9eb61a/#file-homebridge](https://gist.github.com/johannrichard/0ad0de1feb6adb9eb61a/#file-homebridge)

paste the config files in the correct folders, you can find the files in:

    sudo cp /pathToDownloadedFiles/homebridge /etc/default
    sudo cp /pathToDownloadedFiles/homebridge.service /etc/systemd/system

Change the required access of the files ...

    sudo chmod 644 /etc/systemd/system/homebridge.service

It should be something like this ...

    root@osmc:/etc/default# ls -la
    -rw-r--r-- 1 root root 368 oct 2 21:59 homebridge

    root@osmc:/etc/systemd/system# ls -la
    -rw-r--r-- 1 root root 312 oct homebridge.service

Inside the file **homebridge.service**, change the user to root

    sudo nano /etc/systemd/system/homebridge.service

    User=root

you have to include the full path of the node 

    EnvironmentFile=/etc/default/homebridge
    ExecStart=/usr/local/lib/node_modules/homebridge/bin/homebridge start $HOMEBRIDGE_OPTS

_(maybe the path differs in raspbian jessie: ExecStart=/usr/lib/node_modules/homebridge/bin/homebridge start $HOMEBRIDGE_OPTS)_

the first time run...

    sudo systemctl daemon-reload
    sudo systemctl enable homebridge
    sudo systemctl start homebridge

Everytime you want to check the service state use ...

    sudo systemctl status homebridge

To stop de service use ...

    sudo systemctl stop homebridge

To see the log output you can use this, and this log is timestamped !!! The second one only shows the log info for the service homebridge.

    sudo journalctl -f
    sudo journalctl -f -u homebridge

To update the files, I usually edit the accessory files and then run this on the console :

    sudo systemctl stop homebridge && sleep 3 && systemctl start homebridge && journalctl -f -u homebridge

This line makes all the steps, stops the service, wait a second, and restart the service. This means that it reloads the node service with the updated accessories.