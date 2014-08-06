Appsgatebox is a ready to use platform, in which database, Appsgate CHMI and Appsgate APP.

Their respective addresses are:

* Database runs on localhost interface on the port **27017** and its external access is blocked

* Appsgate CHMI on **http://_address_:8080/CHMI/index.html** 

* Appsgate APP on **http://_address_:8181**

## Appsgatebox naming convention

The **Appsgatebox** name is published in the network in order not to use IP to access it. 

The naming convention is appsgatebox<NUMBER>.local. Th

## Address definition

In order to simplify the **Appsgatebox** access, a mDNS (old Bonjour) is used in order to access the **Appsgatebox**. So intead of using the IP to access it, we use a name in which the convention is 

## Building **Appsgateboxes**

### Raspiberry Pi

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



