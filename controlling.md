## means of controlling
The lamp can be controlled in several ways. This makes it suitable for all of your applications. We also have the option to make it voice controlled via our domotica software.

1. The webinterface. Via the webinterface we can switch the lamp on/of. We can handle the slider to set the dim level. With the slider we can also switch off when slided completely to the left. Better is to switch off with the virtual button. When we switch on, the dim level will be the last set dimlevel (when this is 0, the default level is set). When we switch off, eventually timers that have switched on at this moment are disabled. Otherwise, when we switch the lamp off, the timer would put it on again.

2. Via the rainmaker app and google-home we can use voice commands, like "hey google, dimmer on" or "dimmer 20%". 

3. The optional button. When we click the button the lamp goes on or off. If we hold the button, the level changes in a direction. Next time if we hold the button, this direction is reversed. 

3. Mosquitto. Sending in a message that contains the idx of the device and nvalue=1 {"idx":123,"nvalue":1} in a valid json format, wil switch the lamp. Example {"idx":123,"nvalue":1} will switch the lamp on. This way we can make the lamp go on whem our domotica program sees motion via a sensor. Or other events that should trigger the lamp.

5. Http. When we send an api like ip_of_esp32/SW=ON the lamp goes on, SW-OFF and it goes out. The level can be controlled like so: 'http://ip_of_esp32/submitPwm?pwmVal=80' (max 100)