Appsgatebox is a ready to use platform, in which database, Appsgate CHMI and Appsgate APP are installed. Besides they are automatically available as soon as the appsgatebox is turned on. Although Raspberry Pi takes about 5' to get ready.

Their respective addresses are:

* Database runs on localhost interface on the port **27017** and its external access is blocked

* Appsgate CHMI on **http://_address_:8080/CHMI/index.html** 

* Appsgate APP on **http://_address_:8189**

## Appsgatebox naming convention

The **Appsgatebox** name is published in the network in order not to use IP to access it. 

The naming convention is appsgatebox<NUMBER>.local. The _<NUMBER>_ is an incremental identifier for each **Appsgatebox**, the last used _<NUMBER>_ value is **02**. 

Thus, suppose we plugged the Appsgatebox named **appsgatebox02** on the network and we want to access it, we have to access the URL http://appsgatebox02.local:8181
 
## Address definition

In order to simplify the **Appsgatebox** access, a mDNS (old Bonjour) is used in order to access the **Appsgatebox**. So intead of using the IP to access it, we use a name in which the convention is 

# Installing appsgate 

* Add a debian custom repository in the raspberry sources.list

`sudo echo "deb http://dl.bintray.com/botelho/deb /" >> /etc/apt/sources.list`

* Update the repository cache and install the domicube
 
`sudo apt-get update ; sudo apt-get install appsgate`


# Manual installation procedure of **Appsgate**

The actual scripts used are stored in the repository [HERE](https://github.com/appsgate2015/appsgate/tree/master/distributions/felix.config.base/src/main/resources/conf/daemon)

![Arch daemon](https://raw.githubusercontent.com/appsgate2015/appsgate/master/documentation/appsgatebox/daemonarch.png)

### Raspberry Pi

#### Dependencies

* Java
* Mongo
* NodeJs

#### Current working versions: 

```
java: 1.7.0_40
npm: 1.3.26
nodejs: v0.6.19
httpserver: 0.1.0
mongo: db version v2.1.1-pre-
```

#### Issues and workaround

##### mDNS not available by default

Install mDNS

```
sudo apt-get install libnss-mdns
```

##### Certificate issue with NPM

Update version of _npm_

```
npm update npm -g
npm install npm -g --ca=""
```

###### Proper link for nodejs is not created

Create manually a link in **/usr/bin**, it is important that this link is created in this directory so the link is available for the _daemon_ Appsgate.

```
ln -s /usr/bin/nodejs /usr/bin/
```

###### Enable LocalAudioPlayer

Edit file **/etc/group** to add appsgate user to dialout group
```javascript
dialout:x:20:appsgate
```

replace file **/etc/init.d/appsgate** with the following:

```javascript
#! /bin/bash
### BEGIN INIT INFO
# Provides:          appsgate
# Required-Start:    $syslog $mongodb $local_fs
# Required-Stop:    
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Appsgate server (by Jander Nascimento)
### END INIT INFO

. /lib/lsb/init-functions

# Some things that run always
export JAVA_HOME=/opt/jre
export APPSGATE_SERVER=/opt/appsgate/server
export PATH=$JAVA_HOME/bin:$PATH
export PIDFILE=/var/run/appsgate.pid
export LOGFILE=/var/log/appsgate.log
export APPSGATE_USER=appsgate

function startAppsgate() {
	echo "Starting appsgate"
	chown -R $APPSGATE_USER $APPSGATE_SERVER
	cd $APPSGATE_SERVER
	/sbin/start-stop-daemon --start --chuid $APPSGATE_USER --background --no-close --make-pidfile --chdir $APPSGATE_SERVER --pidfile $PIDFILE --exec $JAVA_HOME/bin/java -- -Djava.library.path=/opt/jni-appsgate/ -Dlogback.configurationFile=$APPSGATE_
SERVER/conf/logback.xml -jar bin/felix.jar < /dev/null > $LOGFILE 2>&1
}

function stopAppsgate() {
    echo "Stopping appsgate"
    /sbin/start-stop-daemon --stop --retry=TERM/30/KILL/5 --pidfile $PIDFILE
}


# Carry out specific functions when asked to by the system
case "$1" in
  start)
    startAppsgate;
    ;;
  stop)
    stopAppsgate;
    ;;
  status)
    /sbin/start-stop-daemon --status --pidfile $PIDFILE
    STATS="$?" 
    if [ -f $PIDFILE -a $STATS -eq 0 ]; then 
        echo "* appsgate is running";
    else
        echo "* appsgate is stopped";
    fi
    ;;
  restart)
    echo "Restarting appsgate..";
    stopAppsgate;
    startAppsgate;
    ;;
  *)
    echo "Usage: /etc/init.d/appsgate {start|status|stop}"
    exit 1
    ;;
esac

exit 0
 ```

###### Domicube service does nothing

Remove init configuration file  **/etc/init/domicube.conf**