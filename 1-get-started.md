### flashing the ESP32C3
A very convenient way to do this is via espressif launchpad, an online flashing tool. Connect the esp via the usb cable to your pc. You can put your esp in programming mode (keep boot button pressed while click rst button). Open espressif launchpad on your browser and connect your ESP. You need the file merged.bin, you can download it from the readme page.  Flash this file to the ESP on address 0x0.
The console shows you what is happening. When flashed you can disconnect the esp. Now open the arduino serial monitor and reset the esp.

### connect to wifi
When resetted after flashing, a qr-code appears in the monitor. When not, push the onboard boot button 3 seconds. With the rainmaker app on your phone you can scan the QR (you should have bluetooth on) and connect the esp to your wifi. 

When this all succeeded you should be able to find the device with http://esp32.local.

### settings
For the timekeeping it is important to provide your geographical position (google) and fill this up in the page 'time config'. This data is needed to calculate the sunrise and sunset. The offset to GMT is also needed, in Central Europe this is +60. When DST applies in your country, check the checkbox. Now click save.

### security
The user paswd is by default 0000. If you change that, be sure that you remember it.  You can only reset it via serial monitor. Or reflash the device ofcourse.

