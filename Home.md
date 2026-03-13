![frontpage](https://github.com/user-attachments/assets/fbbcbb49-75f6-446d-9c4b-c874d7140232)
### global working
The software can dim and switch a led light (strip). Above you see the frontpage. Clicking the on/off button wil toggle the on/off state of the light. The state is reflected in the color and text of the button. 

When other entities like MQTT, GoogleHome, a button, domoticz, change the state, this is reflected in al the user interfaces.

If we operate the slider, the light goes on at the set dim level. With the small button, the dim level can be saved as default. At switch-on this level is used. The device has its own time management that is synchonized every night with the internet. It calculates the switch times for each timer at the present day. 

The menu is only accessable with a admin password. There are links to several settings and information, a reboot command and a factory reset command.
### various means of control
We can control the device with the web-ui, rainmaker app, voice commands (google home), mosquitto and http commands. All these controllers have to communicate to reflect the current state in their user interfaces. If we p.e. move the slider in rainmaker app, this is also seen by domoticz and the webui of the ESP. And vice versa.
 

