## working
Via mosquitto we can communicate with our domotica systems. The domotica system can be informed about the state of the lamp, or it can command the lamp to switch. 

## settings
In the settings menu you can edit the mosquitto properties. Set the format to 1 (0 is mqtt disabled). The idx value will be sent in the outgoing messages as an identifier. Now you can connect your domotica software to this id.
example:  if you work with 'domoticz' you define a dimmer sensor that has an idx xxx. If you set this in the idx field, the outgoing messages contain this value so that domoticz knows which switch to update. When the sensor in domoticz is controlled, it sends an update to 'domoticz/out which is received by our esp32. This way we can switch the lamp with domoticz and can have very complex and extended scenario's. Please read [chapter 8](https://github.com/patience4711/ESP32C3-SMART-LIGHT/wiki/8-domoticz) to find out how this works best with domoticz.

## outgoing messages
These messages are in a json format and contain the idx, the on/of and the dim level. <br>Example: 2 messageges are sent, one for the level and one for the switch.<br> 
{"command":"switchlight","idx":981,"nvalue":1}<br>
{"command":"switchlight","idx":981,"switchcmd":"Set Level","level":50}<br><br>

![mqttsettings2](https://github.com/user-attachments/assets/62ce13ba-d67f-4e52-b166-6eede3939bca)

