You have two ways of doing it if you are using raspberry pi, either by using the ready to use debian installer package, or manual installation method. 

# Using Installer 

* Add a debian custom repository in the raspberry sources.list

`sudo echo "deb http://dl.bintray.com/botelho/deb /" >> /etc/apt/sources.list`

* Update the repository cache and install the domicube
 
`sudo apt-get update && sudo apt-get install -y --assume-yes domicube`

# Manual installation

TBD