To get mosquitto work with domoticz here are some tips:
### testing
To see what is happening you can login on your device where the broker is running (raspberry?). In the teminal you type <br>**mosquitto_sub -h localhost -t domoticz/out/123** to view all messages that arrive in that topic. In domoticz you can switch the sensor with idx 123 and a message should appear.

### publish topic
In domoticz, set "hardware -> mosquitto -> publish topic" to "index". This means that a message from domoticz
is published in "domoticz/out/idx". When your sensor has idx 123 then its messages go to domoticz/out/123.
Now in your esp device the 'in topic' should be set to domoticz/out/123.

In this topic now only messages appear that are relevant to our device. So when a message arrives for a dimmer device, it contains a.o.: <br>

{<br>
        "Level" : 0,<br>"idx" : 947,<br>"nvalue" : 0,<br>"svalue1" : "0",<br>"switchType" : "Dimmer",<br>
}<br>

In this json the nvalue determines on (1) of (0) or 2(dim)
So when nvalue == 1 the lamp switches on, when nvalue == 0 the lamp switches off, and when nvalue == 2 the level is set. 
The webpage is updated accordingly and always reflects the dimmer value and on/off state. 