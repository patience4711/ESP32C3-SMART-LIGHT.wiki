To get mosquitto work with domoticz here are some tips:
Yo see what is happening you can login on your device where the broker is running (raspberry?). In the teminal you type <br>**mosquitto_sub -h localhost -t domoticz/out/123** to view all messages that arrive in that topic. In domoticz you can switch the sensor with idx 123 and a message should appear.

###publish topic
In domoticz, set "hardware -> mosquitto -> publish topic" to "index". This means that a message from domoticz
is published in "domoticz/out/idx". When your sensor has idx 123 then its messages go to domoticz/out/123.
Now in your esp device the 'in topic' should be set to domoticz/out/123.

In this topic now only messages appear that are relevant to our device. So when a message arrives like <br>
{
        "Battery" : 255,
        "LastUpdate" : "2026-03-09 16:13:56",
        "RSSI" : 12,
        "description" : "",
        "dtype" : "Light/Switch",
        "hwid" : "5",
        "id" : "00014403",
        "idx" : 947,
        "name" : "TIFFANY-EETHOEK",
        "nvalue" : 0,  // this value determines on (1) or off (0)
        "org_hwid" : "5",
        "stype" : "Switch",
        "svalue1" : "0",
        "switchType" : "On/Off",
        "unit" : 1
} 
The software analyzes this and when nvalue == 1 the lamp switches on and the webpage is updated accordingly. 