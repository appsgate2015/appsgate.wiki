Tested against Ubuntu 14.10 Utopic Unicorn (64bits)

## Install the distribution:
* Installation through a USB key
* Remember to check "Install Third Party plugins" (used for playing MP3 files)
* Specify "appsgate" as main user (with sudoers privilege) 
* Warning with some computers using UEFI boot, it won't boot until setting manually /boot/uefi partition, see http://doc.ubuntu-fr.org/uefi

## Configure the distribution
* Installing SSH server
> sudo apt-get install openssh-server

* To enable EnOcean USB dongle
Edit ```/etc/groups```file, adding appsgate (or your main user) to the dialout group declaration with the following:
````
dialout:x:20:appsgate 
````

* Add the custom debian repository to /etc/apt/sources.list
````
deb http://dl.bintray.com/botelho/deb /
````

* Update the repository cache
> sudo apt-get update

## Install Appsgate release
> sudo apt-get install appsgate

(you may have to configure the script /etc/init.d/appsgate if your main user is not appsgate)

## Install Domicube release
> sudo apt-get install domicube

see [Installing Domicube](https://github.com/appsgate2015/appsgate/wiki/Domicube) for troubleshooting