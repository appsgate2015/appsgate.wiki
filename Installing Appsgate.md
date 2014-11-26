Appsgatebox is a ready to use platform, in which database, Appsgate CHMI and Appsgate APP are installed. Besides they are automatically available as soon as the appsgatebox is turned on. Although Raspberry Pi takes about 5' to get ready.

Their respective addresses are:

* Database runs on localhost interface on the port **27017** and its external access is blocked

* Appsgate CHMI on **http://_address_:8080/CHMI/index.html** 

* Appsgate APP on **http://_address_:8181**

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

#### Improvements

Nowadays a _initscript_ is used, but as a prospection for the future would be interesting to change it for _upstart_ script, since _upstart_ is much more flexible and controls all instances created which avoid _zombie_ processes in case of an error, besides it allosw to take actions based on events on the machine.  
