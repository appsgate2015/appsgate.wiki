(Work in progress)

# Distribution:
Tested against Ubuntu 14.10 Utopic Unicorn (64bits)
* Installation through a USB key
* Remember to check "Install Third Party plugins" (used for playing MP3 files)
* Specify "appsgate" as main user (with sudoers privilege) 

* To enable EnOcean USB dongle
Edit ```/etc/groups```file, adding appsgate to the dialout group declaration with the following:
````
dialout:x:20:appsgate 
````

* To enable 


## Reminder List
Remove /etc/init.d/conf/domicube.conf

## Reminder List
Install open-ssh server