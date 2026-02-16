### flashing
Connect the esp via the usb cable to your pc. You can put your esp in programming mode (keep boot button pressed while click rst button) You can flash via the online espressif launchpad. The settings (for an esp32c3) you need:<br>
- 0x0000  RMakerdimmer_v3.bootloader.bin
- 0x8000 RMakerdimmer_v3.partitions.bin
- 0x10000 RMakerdimmer_v3.ino.bin 
The console shows you what is happening.

## connect to wifi
You should have the hardware ready with software installed. Connect the ESP32C3 with an USB cable to your PC. Have a terminal open. Now the esp will boot and  Now you can power up the ESP32_C3. 

If your device is powered the first time, the blue led lights up continuously. This means that it is not connected to a network and an accesspoint is opened. Open the network settings on a pc/laptop/smartphone and connect to a network 'ESP32C3...etc'. When prompted for a passwd this is 123456789. When connected, open a webbrowser and go to '192.168.4.1 Now you'l get a form where you can fill-up your wifi credentials.
admin password: This password is needed to access the webinterface of the ESP32-ECU. (default 0000).
security level: This value is used to set the security level. 7 will work in most cases. ([See here](https://github.com/patience4711/ESP32-read-APS-inverters/wiki/08-MISCELLANEOUS#software-update))

Follow the on-line instructions, when done your ESP-ECU is connected and you'l know its ip. The led flashes 3 times at reboot, this means that there is a wifi connection. Now connect your pc/laptop/smartphone back to your wifi. You can browse to the address of the ESP32-ECU. When there is a ledstrip connected you can control it now. Start to slide to a level. The lamp will go on. Save this dim level by clicking the button below the slider. Now every time the strip is switched, this dim level is used. 

## settings
For the timekeeping it is important to provide your geographical position (google) and fill this up in the page 'time config'. This data is needed to calculate the sunrise and sunset. The offset to GMT is also needed, in Central Europe this is +60. When DST applies in your country, check the checkbox. Now click save. In the menu item 'settings' you should provide some data too, click help for more information. 

