### necessary tools
You need an esp32c3 super-mini, a pc with arduino ide installed (for the serial monitor), and an usb cable.
Furthermore you should have the firmware downloaded on your pc. (download via the link in readMe).

### flashing the ESP32C3
This term refers to writing software (firmware) to the memory of the microcontroller, in this case the ESP32C3<br>
A handy way to do this without extra tools is via espressif launchpad, an online flashing tool. Connect the ESP32C3 via the usb cable to your pc. Open espressif launchpad with your browser and connect your ESP. 
Now you have the option to erase flash, it is wise to do this when your ESP has been used. When erased, do not click the "reset" button in the ui, instead click DIY. Otherwise the esp gets in a bootloop. When this happens you see endless "invalid headers" in the console. To stop this, you have put your esp in programming mode (keep boot button pressed while click rst button).

You need the file e.g. RMakerdimmer_v5.ino.merged.bin, you can download it from the readme page.  Flash this file to the ESP on address 0x0.
The console shows you what is happening. When flashed you can disconnect the esp. Now open the arduino serial monitor and reset the esp by powercycle or onboard rst button. After some seconds you will see a QR-code picture in your monitor. When not, click the onboard rst to restart the esp.

### connect to wifi and rainmaker
For the provisioning we make use of a smartphone app "esp rainmaker". Please install this on your phone and use your google account to log-in. (the same account that is used for Google Home).  
With the rainmaker app you can scan the QR (you should have bluetooth on) and connect the ESP to your wifi. 
You can follow this process in your monitor.
When success you can see the obtained IP address and you should be able to find the device with http://esp32.local or the IP. The next thing to do is edit the settings.

### settings
Browse to the IP of the ESP, click 'menu' and 'settings'. For the timekeeping it is important to provide your geographical position (google) and fill this up in latitude an longitude. This data is needed to calculate the sunrise and sunset at your position. The offset to GMT is also needed, in Central Europe this is +60. When DST applies in your country, check the checkbox. Now click 'save settings' below in the page.

### security
The admin paswd is by default 0000. If you change it, be sure that you remember it.  You can only reset it via serial monitor. Or reflash the device with flash erase.

### Google-Home
When everything works as desired it is time to connect the device to Google Home. 
First open rainmaker app and click the 'dimmer' device. In the page that opens you can edit the name. Choose the name that you would like to use for the voice commands, e.g. 'sjaak' or 'gerald'.  

Now open the google home app on your phone. Here we can click the +, choose 'app or services', works with google, esp rainmaker. Follow the instructions and when ready you will see your device under the name you had set in rainmaker app. Now you can control it with voice.



