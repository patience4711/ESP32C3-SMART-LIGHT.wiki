This project has very minimal hardware:
- an ESP32C3 super-mini
- a mosfet module
- a powersupply
- a LED strip or other (power) LED lights<br>
![esp32c3-dimmer](https://github.com/user-attachments/assets/857f2268-d5d0-4fa2-82b6-ba505a69dfe7)



### the mosfet module
This is the transistor that switches the load. You can choose a ready to use module that is powerfull enough to handle the current of the load you are going to use. Say you have a 5v ledstrip of 20 watt, the mosfet has to handle 20/5 = 4 Ampere. Also your powersupply must be powerfull enough.

### other voltage loads
If you want to use a 12v ledstrip, you need a 12v power supply and a step-down converter to deliver the 3.3v (or 5v) to the ESP.  