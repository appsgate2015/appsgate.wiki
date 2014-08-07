# AppsGate 

## Device Support (beta support)

### KNX

#### Description

KNX is a industrial large scale protocol that requires a ready to use infrastructure. In order to use the KNX infra you have know couple informations about the device:

* KNX gateway, the gateway to access the KNX network
* Group address, group address of the device 
* Data point type (DTP), the [data type](http://www.knx.org/media/docs/downloads/KNX-Standard/KNX%20Standard%20Public%20Documents/03_07_02%20Datapoint%20Types%20v1.07.00%20AS.zip) associated with the Group address, today its supported is Step (1.001) and Switch(1.007) 

#### Installing KNX support

At this point, as the KNX support is experimental, it is not integrated in the distribution generation. Thus, for the moment it is necessary that the dependencies and the KNX importer are deployed manually.

##### Required Bundles

* Apache Commons IO, depency library [download](http://central.maven.org/maven2/commons-io/commons-io/2.4/commons-io-2.4.jar)
* Filebased discovery, as KNX is a static infrastructure, thus no discovery exists for those devices. In order to bypass this protocol limitation a file can be deployed to represent the discovery [download](http://repository.ow2.org/nexus/service/local/repositories/snapshots/content/org/ow2/chameleon/fuchsia/discovery/org.ow2.chameleon.fuchsia.discovery.filebased/0.0.3-SNAPSHOT/org.ow2.chameleon.fuchsia.discovery.filebased-0.0.3-20140804.093233-27.jar)
* KNX Base file, base interfaces for KNX support [download](http://repository.ow2.org/nexus/service/local/repositories/snapshots/content/org/ow2/chameleon/fuchsia/base/knx/org.ow2.chameleon.fuchsia.base.knx.calimero/0.0.3-SNAPSHOT/org.ow2.chameleon.fuchsia.base.knx.calimero-0.0.3-20140804.093137-7.jar)
* KNX importer, responsible for creating a proxy to access the KNX device [download](http://repository.ow2.org/nexus/service/local/repositories/snapshots/content/org/ow2/chameleon/fuchsia/importer/org.ow2.chameleon.fuchsia.importer.knx/0.0.3-SNAPSHOT/org.ow2.chameleon.fuchsia.importer.knx-0.0.3-20140804.093214-7.jar)
* Appsgate Specification for OnOff actuator [download source](https://github.com/appsgate2015/appsgate/tree/master/sources/appsgate-project/core-specifications/CoreOnOffActuatorSpec)
* Appsgate adaptor, appsgate device instantiation [download source](https://github.com/appsgate2015/appsgate/tree/master/sources/appsgate-project/integrated-technologies/KNX4Appsgate/KNXSwitchAdapter)

##### Device deployment file

Deployment files representing devices from _Domus_ are stored in the appsgate repository [here](https://github.com/appsgate2015/appsgate/tree/master/sources/appsgate-project/integrated-technologies/KNX4Appsgate/KNXSwitchAdapter/src/main/resources/domus-devices). Those files must be copied into a **Felix** folder. This folder located at _FELIX_HOME/load/import_ is created and maintained by **Fuchsia**. Once the files are deployed **Fuchsia** will obtain a connection to the device, as long as the information given in the file are correct and the device is available, **Fuchsia** will create and maintain a connection with it.

#### Acting on KNX devices

It is possible to verify that the device has been created correctly by using a knx command implemented by **Fuchsia**. The commands given below should be executed in _felix console_. 

#### Listing Devices

You can use the command _list_ which required no parameter at all in order to know all the KNX devices that were imported by Fuchsia.

```
$ knx:list
                  ._____________________________
                  |id = knx-bureau-spot-01
knx-bureau-spot-01|datapoint type (DPT) = SWITCH
                  |group addr = 12/2/36
                  |_____________________________

$ 
```

#### Checking Reading/Writing into the Device

In order to check the device state, its necessary that we have as info the device **id** (which is can be obtained from the _list_ command) and the method, to know the method name to be invoked you can check the method name in the interface which represents the **DPT** of your fuchsia [device interface](https://github.com/ow2-chameleon/fuchsia/tree/jander/importers/knx/src/main/java/org/ow2/chameleon/fuchsia/importer/knx/device/iface).

##### Changing device state

```
knx:write -id knx-bureau-spot-01 -method on
```

##### Checking Device state

```
knx:write -id knx-bureau-spot-01 -method isOn
```


#### Checking Device state

In order to actuate on a KNX device, you have to know 
#### Architecture

##### Fuchsia responsibility

KNX do not announce the devices available in the platform. For this reason, Fuchsia is responsible for picking up files deployed in a specific directory located in **felix** and announce them in Fuchsia as devices. Those files must contain enough information to identify the KNX network and the device in which we want to connect to.

In the image below this reponsibility is illustrated in the diagram below.  

![fuchsia role in appsgate KNX support](https://github.com/appsgate2015/appsgate/blob/master/documentation/appsgate/diagram/wiki/diagramfuchsiageneric.png)

A more detailed diagram is shown below

![fuchsia sequence diagram](https://raw.githubusercontent.com/appsgate2015/appsgate/master/documentation/appsgate/diagram/wiki/Fuchsia-Importer.png)


##### Appsgate responsibility

In order to add the KNX support in Appsgate we must instantiate a device that implements the proper interfaces so the device is accessible by the upper layers.

![KNX support with fuchsia, high level diagram](https://github.com/appsgate2015/appsgate/blob/master/documentation/appsgate/diagram/wiki/diagramfuchsiageneric2.png)


![sequence diagram for appsgate KNX support with fuchsia ](https://raw.githubusercontent.com/appsgate2015/appsgate/master/documentation/appsgate/diagram/wiki/Fuchsia-Appsgate-Importer.png)