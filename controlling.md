## means of controlling
The lamp can be controlled in several ways. There are some important things to know as to the behaviour of the control elements. Below some explanation. 

### 1. The webinterface. 
We have 2 control elements here, the ui button and the slider. The button toggles the lamp on/of. When switched on, the lamp fades to the last set dim level. With the slider we can also switch on/of and/or set a dim level. When we slide to a value, the lamp goes on when it was off. Else, the dim level changes. We can also switch off when we slide completely to the left. Better is to switch off with the virtual button because the last dim level is remembered then. (When this is made 0 with the slider, the default level is set). 

When we switch off, a timer that has switched on at that moment, will be disabled. Otherwise, when we switch the lamp off, the timer would put it on again.

When we click the small ui button, the current dimlevel will be saved as default. This level is used when switched-on after a reboot, when there is no known last level.

### 2. Via the rainmaker app and google-home
We can use voice commands, like "hey google, dimmer on" or "dimmer 20%". When we say dimmer 20% it goes on when it was off.  If we say 'dimmer 0%' it switches off. Just like moving the slider. When we switch off, a timer that has switched on at that moment will be disabled.

### 3. The optional fysical button. 
When we click the button the lamp goes on or off. If we hold the button, the level changes in a direction. Next time if we hold the button, this direction is reversed. We can only switch of with the buttonclick. Like above, an eventual timer will be disabled. (override) 

### 4. Mosquitto. 
Sending in a message that contains the idx of the device and nvalue=1 in a valid json format, wil switch the lamp. Example {"idx":123,"nvalue":1} will switch the lamp on. a message like {"command":"switchlight","idx":123,"switchcmd":"Set Level","level":30} will switch the lamp on (when it was off to level 30, or when it was on, dim to level 30. 
Normally these commands are send by domoticz when we handle the webui or a timer switches on.

This way we can make the lamp go on p.e. when our domotica program sees motion via a sensor. Or other events (timers) that should trigger the lamp.

### 5. Http. 
When we send an api like ip_of_esp32/SW=ON the lamp goes on, SW-OFF and it goes off. The level can be controlled like so: 'http://ip_of_esp32/submitPwm?pwmVal=80' (max 100). This also overrides an eventual timer.

