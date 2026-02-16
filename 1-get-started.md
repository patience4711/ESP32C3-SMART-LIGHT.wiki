### flashing
Connect the esp via the usb cable to your pc. You can put your esp in programming mode (keep boot button pressed while click rst button) You can flash via the online espressif launchpad. You need the file merged.bin and you flash that to address 0x0

alternatively you can flash these 3 files at the adresses:

- 0x0     [RMakerdimmer_v3.ino](https://github.com/patience4711/ESP32C3-SMART-LIGHT/blob/main/RMakerdimmer_v3.ino)<br>
- 0x8000  [bootloader.bin](https://github.com/patience4711/ESP32C3-SMART-LIGHT/blob/main/RMakerdimmer_v3.ino.bootloader.bin)<br>
- 0x10000 [partitions.bin](https://github.com/patience4711/ESP32C3-SMART-LIGHT/blob/main/RMakerdimmer_v3.ino.partitions.bin)<br>


The settings (for an esp32c3) you need:<br>
- 0x0000  RMakerdimmer_v3.bootloader.bin
- 0x8000 RMakerdimmer_v3.partitions.bin
- 0x10000 RMakerdimmer_v3.ino.bin 
The console shows you what is happening. When flashed you can disconnect the esp. Now open the arduino serial monitor and reset the esp. 

## connect to wifi
When resetted after flashing, there appears a qr-code in the monitor. When not, push the onboard boot button 3 seconds. With the rainmaker app on your phone you can scan this qr and connect the esp to your wifi 

When this all succeeded you should be able to find the device with http://esp32.local.
## settings
For the timekeeping it is important to provide your geographical position (google) and fill this up in the page 'time config'. This data is needed to calculate the sunrise and sunset. The offset to GMT is also needed, in Central Europe this is +60. When DST applies in your country, check the checkbox. Now click save.

## security
The user paswd is by default 0000. If you change that, be sure that you remember it.  For now you can only reset it via reflash. In future i will add a means of reset it via serial monitor.

