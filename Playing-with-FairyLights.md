# The FairyLights aren't available
1. Check if they are connected to the Local Area Network (to the same box to which is connected the AppsGate Server)
2. From a Web browser on this local Area Network, try to open the Web page http://guirlande.local/ -> you must get the list of light and their colors
3. Logged on the appsgate server (using ssh) try to ping guirlande.local
4. If none of the previous, try with the IP Address (using the router administration panel of the DHCP Clients)
5. If the IP address works but not the 'guirlande.local' name you have an mDNS issue


# Workaround with mDNS issue
1. Configure the router so that the DHCP address deliver the same IP to the FairyLights
2. On appsgate Server, configure the file /etc/host adding the static address
````
19.168.1.34	guirlande.local
````

