## global working
At boot, the system reads the settings from SPIIFS memory, connects to wifi and synchronizes the time. If applicable it connects to mosquitto. Next it calculates the switch times for the present day. The boot is completed when the blue onboard led, and the connected lamp flash 3 times.

Now the ESP's webinterface is up an we can browse to it.
The default dim level will be 0 so we first have to set this. Slide to a level, the lamp will go on. Now click the button below.
The lamp can be switched on and off to that default value. In the menu you can do the needed settings and view the log and system information.
 
The harware and wiring are explained in the picture below.<br>
![Naamloos](https://github.com/user-attachments/assets/7d59d56f-403c-453a-99b7-8e2aea8bc0be)
As for the ledstrip, you can vary the length. The mosfet can handle a 30A so 5 meter should not be a problem. If you have a hollow plastic object, you can wind a piece of strip around it and hide the mosfet and esp in it. You have a perfect bulb now.
