### serial monitor
In case of problems, you can open a terminal to the ESP. Connect the esp to your pc with a USB cable. Now, in Arduino IDE / tools, point to the relevant com port and open the serial monitor. In the menu 'settings' you should have 'serial debug' checked.
In the monitor you can see all kinds of debug information during handling of the various processes. 
When you type 'LIST-COMMANDS' you will see some commands you can issue to the esp. 

### forgot admin password
For security reasons you can only reset this when you have fysical contact with the device, meaning via the serial monitor. Just type RESET-PASSWD. This resets the passwd back to 0000. In the menu 'settings' you should change this.

