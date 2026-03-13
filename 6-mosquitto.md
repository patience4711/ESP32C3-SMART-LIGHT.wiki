## working
Via mosquitto we can communicate with our domotica systems. The domotica system can be informed about the state of the lamp, or it can command the lamp to switch. 
## settings
In the menu mosquitto you can edit the settings. The idx value will be sent in the outgoing messages as an identifier. Now you can connect your domotica software to this id.
example:  if you work with 'domoticz' you define a dimmer sensor that has an idx xxx. If you set this in the idx field, the outgoing messages contain this value so that domoticz knows which switch to update. When the sensor in domoticz is controlled, it sends an update to 'domoticz/out which is received by our esp32. This way we can switch the lamp with domoticz and can have very complex and extended scenario's. Please read [chapter 8] ( ) to find out how this works best with domoticz.

![mosquitto](https://github.com/user-attachments/assets/3019ed1e-09b6-49d0-9c82-ab80f37608da)
