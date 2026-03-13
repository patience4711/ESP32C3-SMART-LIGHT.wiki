### serial monitor
In case of problems, you can open a terminal to the ESP. Connect the esp to your pc with a USB cable. Now, in Arduino IDE / tools, point to the relevant com port and open the serial monitor. In the menu 'settings' you should have 'serial debug' checked.
In the monitor you can see all kinds of debug information during handling of the various processes. 
When you type 'LIST-COMMANDS' you will see some commands you can issue to the esp. 

### the journal
This is a list that shows the last 18 events. We can see switch or dim actions, system events (like sinc time) and errors. When somethings is not working as expected, this list can provide some clou as where it goes wrong.

### forgot admin password
For security reasons you can only reset this when you have fysical contact with the device, meaning via the serial monitor. Just type RESET-PASSWD. This resets the passwd back to 0000. In the menu 'settings' you should change this.

### The onboard buttons
The reset button can be uset to reset the device. The boot button on the ESP32 board has multiple functions.
- Click the button to switch on and off.
- Press and Hold the Boot button for more than 3 seconds and then release to reset Wi-Fi configuration. 
- Press and Hold the Boot button for more than 10 seconds and then release to reset to factory defaults.

### rainmaker failes
The rainmaker connection can be a hassle sometimes. You have to be sure that you start with a clean sheet. A way to do this is to open the esp-dashboard https://dashboard.rainmaker.espressif.com. Here you can see which nodes are installed, what there properties are and you can delete them.
If you started the esp launchpad, the first thing you should do is erase the flash. Now you can flash the binary RMakerdimmer_vx.ino.merged.bin at address 0x0. When done, click disconnect.

Now go to arduinoIDE and open the serial monitor. If you do not see the QR-code, click the reset button on the ESP32C3. The QR appears.

Open the rainmaker app and click "add a device", scan the QR and wait. In the provisioning process the wifi association will succeed, but sometimes the node association failes. In that case keep the boot button pressed for 10 seconds. Now in the monitor you'l see "reset to factory'. Then the QR-code appears again. With rainmaker start again to add the device. Now in most cases it will work. If not repeat the steps above. Sometimes the esp server refuses the connection, this means you have to wait a while and try again