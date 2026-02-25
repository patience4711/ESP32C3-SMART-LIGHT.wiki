### flashing the ESP32C3
A very convenient way to do this is via espressif launchpad, an online flashing tool. Connect the esp via the usb cable to your pc. You can put your esp in programming mode (keep boot button pressed while click rst button). Open espressif launchpad on your browser and connect your ESP. You need the file merged.bin, you can download it from the readme page.  Flash this file to the ESP on address 0x0.
The console shows you what is happening. When flashed you can disconnect the esp. Now open the arduino serial monitor and reset the esp.

### connect to wifi
For the provisioning we make use of a smartphone app "esp rainmaker". Please install this on your phone and use your google account to log-in. (the same account that is used for Googje Home). When the esp was resetted after flashing, a qr-code appears in the serial monitor. When not, push the onboard boot button down for 3 seconds. Now you see wifi reset in the monitor and the qrcode appears. With the rainmaker app you can scan the QR (you should have bluetooth on) and connect the esp to your wifi. 
Ik happens that this fails, reasons are printed in the serial monitor. Just reset your esp then and start over.
In the end this will succeed and you should be able to find the device with http://esp32.local.

### Google-Home
in the GH app we can click the +, choose app or services, works with google, esp rainmaker.  
### settings
Visit the page "settings" to setup your device. For the timekeeping it is important to provide your geographical position (google) and fill this up in latitude an longitude. This data is needed to calculate the sunrise and sunset at your position. The offset to GMT is also needed, in Central Europe this is +60. When DST applies in your country, check the checkbox. Now click 'save settings' below in the page.

### security
The user paswd is by default 0000. If you change that, be sure that you remember it.  You can only reset it via serial monitor. Or reflash the device with flash erase.

