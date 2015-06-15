You have two ways of doing it, using the installer (which is available for debian/ubuntu/raspiberryPi) or manual installation method. 

# Using Installer 

* Add a debian custom repository in the raspberry sources.list

`sudo echo "deb http://dl.bintray.com/botelho/deb /" >> /etc/apt/sources.list`

* Update the repository cache and install the domicube
 
`sudo apt-get update ; sudo apt-get install domicube`

## Util

* Checking if the service is running `/etc/init.d/domicube status`
* Read the internal domicube log `tail -f /var/log/domicube.log`
* Stop domicube service `/etc/init.d/domicube stop`
* Start domicube service `/etc/init.d/domicube start`

## Troubleshooting

* bluetooth is not correctly installed (check with `hcitool dev`, you should see a BT device), if not:
 * Install ``rfkill`` (``apt-get install rfkill``) and unlock bluetooth devices (``rfkill unblock bluetooth``) 
* Restart the domicube service (``/etc/init.d/domicube stop; /etc/init.d/domicube start``)
* Change the Domicube battery
* IPv4 was assigned to your network adapter(using ``ifconfig``)
 * If not add the text below into ``/etc/sysctl.conf`` and restart the machine
```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1 
```
* Init script /etc/init.d/domicube does not work properly:
 * Seems that ```/lib/lsb/init-functions``` take precedence of start and stop commands, just add the corresponding line in comment
```
#. /lib/lsb/init-functions
```



# Manual installation

## General
Domi cube bluetooth client (GATT) or Master (connection) getting domi_cube position and other info to publish using MQTT (refer to [MQTT topics]#MQTT_DATA )


## Prerequisities
Linux machine

### Bluetooth setup
   - needs a Bluetooth 4.0 dongle
   - bluez installed with bt 4.0 support - www.bluez.org - On debian based distributions :
   
        sudo apt-get install bluetooth bluez bluez-utils blueman libbluetooth-dev
	    sudo apt-get install libusb-dev libdbus-1-dev libglib2.0-dev
	    
	    # check bluetooth installed
        bluetoothd -v
        
   - to check your setup - with BT4.0 dongle plugged :

        # get local devices and identify your usb dongle
        hcitool dev 
        # Domi cube advertisements messages should be received - its name is SensorTag
        sudo hcitool lescan -i your_bt4.0_dongle 

### Nodejs
Get a nodejs recent version >= 0.10.2 On debian based distributions : 

    sudo apt-get install nodejs
    sudo apt-get install npm
    npm config set registry http://registry.npmjs.org/

For rpi, nodejs version too old, for newer version intall refer : https://learn.adafruit.com/raspberry-pi-hosting-node-red/setting-up-node-dot-js

### MQTT broker
Domi cube communicates with distant remotes using MQTT protocol. It needs an MQTT broker. You can install it on domi_cube 
On debian based distributions : 
    sudo apt-get install mosquitto

## Install
    git clone git@gitlab.inrialpes.fr:creativitylab/cubi_dome.git
    cd cubi_dome/domi_cube_master_software/domi_cube_node/
    npm install
    
If permission blocks install ``` sudo chown -R $USER /usr/local``` http://howtonode.org/introduction-to-npm   
    
    # for debug
    npm install debug 

## Launch domi cube
    #domi cube launched in detection mode - MQTT broker in this case is localhost
    sudo DEBUG=domi_cube_node_launch,domi_cube_node node domi_cube_node_launch.js
    
    #domi cube launched in detection mode - MQTT broker in this case is Eclipse public broker
    sudo DEBUG=domi_cube_node_launch,domi_cube_node DOMI_CUBE_MQTT_URL=mqtt://iot.eclipse.org:1883:1883 node domi_cube_node_launch.js    

## Test domi_cube_node
To run test :

** run enable cube detection threw MQTT and listen domi_cube ** 
    # MQTT broker in this case is localhost
    sudo DEBUG=domi_cube_node_test node domi_cube_node_test.js
    
** run enable cube detection ** 

    # MQTT broker in this case is localhost
    sudo DEBUG=domi_cube_node_launch_test node domi_cube_node_launch_test.js

** listen on domi_cube ** 

    # MQTT broker in this case is localhost
    sudo DEBUG=domi_cube_node_listen_test node domi_cube_node_listen_test.js

## Domi cube published / subscribed data {#MQTT_DATA}
Over MQTT on topic 

** Data published : **
Optionally a place location (cube_place) can be given when launching domi_cube, refer "Domi cube arguments".

- active cube face 'amiqual4home/hmi/cube/(cube_place/)cube_uuid/active_face', string representing unsigned int in [1, 6]
  ex : cube with printed faces
    - '1' man working on computer 
    - '2' no symbol, stop
    - '3' music note
    - '4' question mark
    - '5' night with clouds
    - '6' meal

- current battery level 'amiqual4home/hmi/cube/(cube_place/)cube_uuid/battery_level', string representing unsigned int in [0, 100]
- current dim value amiqual4home/hmi/cube/office/(cube_place/)cube_uuid/dim_value', string representing float with 1 decimal in [-100.0, 100.0] 
- TODO vertical push on cube 'amiqual4home/hmi/cube/office/(cube_place/)cube_uuid/vertical_push', boolean to 1

** Data subscribed : **

- 'amiqual4home/hmi/cube/(cube_place/)cube_uuid/distant' - '1' to enable cube state detection, '2' to stop cub detection

By default data published on : tcp://localhost:1883
To change broker just set variable DOMI_CUBE_MQTT_URL to node, ex :

    sudo DEBUG=domi_cube_node_launch,domi_cube_node DOMI_CUBE_MQTT_URL=tcp://your_broker:1883 node domi_cube_node_launch.js