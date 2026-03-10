To get mosquitto nicely work with domoticz here are some tips:

### publish topic
In domoticz, set "hardware -> mosquitto -> publish topic" to "index". This means that a message from domoticz
is published in "domoticz/out/idx". When your sensor has idx 947 then its messages go to domoticz/out/947.
Now in your esp device, the 'in topic' should be set to domoticz/out/947 see below.
<br><br>
![mqttsettings](https://github.com/user-attachments/assets/3ae4d7e3-1fe0-41eb-b147-8476acd163f7)

In this topic now only messages appear that are relevant to our device. So when a message arrives for a dimmer device, it contains a.o.: <br>

{<br>
        "Level" : 0,<br>"idx" : 947,<br>"nvalue" : 0,<br>"svalue1" : "0",<br>"switchType" : "Dimmer",<br>
}<br>

In this json the nvalue determines 'on' (1), 'off' (0) or 'dim' (2).
The ESP dimmer software handles this as follows:<br>
- nvalue == 1 :the lamp switches on, 
- nvalue == 0 :the lamp switches off, 
- nvalue == 2 :the dimlevel is set and when the lamp was off, it goes on. 

The webpage is updated accordingly and always reflects the dimmer value and on/off state. 

### testing
To see what is happening you can login on your device where the broker is running (raspberry?). To subscribe to domoticz/out/123, you type in the teminal: <br>**mosquitto_sub -h localhost -t domoticz/out/123** <br>to view all messages that arrive in that topic (from domoticz). In domoticz you can switch the involved sensor and a message should appear.
If you subscribe to domoticz/in you can see whether your esp sends messages to domotics.