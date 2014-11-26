Appsgate discovers PhilipsHue bridges present in the current network.

## Troubleshooting

Those are some java options that might help you in case of issues in detecting your PhilipsHue bridge.

* **philips.discovery.scanNetwork** Looks for the PhilipsHue bridge on the network by scanning the IP's present on the same network
* **philips.java.preferences.disable** Disables java preferences usage to store the authentication of the bridge, this enforces the creation of a file containing the credentials for the Bridge

Those options should be added at the Appsgate startup script. Example: 
```
java -Dphilips.discovery.scanNetwork=true 
```