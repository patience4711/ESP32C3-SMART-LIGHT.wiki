### serial monitor
In case of problems, you can open a terminal to the ESP. Connect the esp to your pc with a USB cable. Now, in Arduino IDE / tools, point to the relevant com port and open the serial monitor. In the menu 'settings' you should have 'serial debug' checked.
In the monitor you can see all kinds of debug information during handling of the various processes. 
When you type 'LIST-COMMANDS' you will see some commands you can issue to the esp. 

### forgot admin password
For security reasons you can only reset this when you have fysical contact with the device, meaning via the serial monitor. Just type RESET-PASSWD. This resets the passwd back to 0000. In the menu 'settings' you should change this.

### The onboard buttons
The reset button can be uset to reset the device. The boot button on the ESP32 board has multiple functions.
- Click the button to switch on and off.
- Press and Hold the Boot button for more than 3 seconds and then release to reset Wi-Fi configuration. 
= Press and Hold the Boot button for more than 10 seconds and then release to reset to factory defaults.

