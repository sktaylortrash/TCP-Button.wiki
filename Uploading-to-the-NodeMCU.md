> At this point you should have completed the Arduino IDE & NodeMCU setup as well as having obtained the project files and customized the two json configuration files

## SPIFFS data upload
* Open the TCP-Button sketch.
* Make sure you have selected a board and port as described in [Selecting the ESP8266 Arduino Board](https://github.com/sktaylortrash/TCP-Button/wiki/Arduino-IDE-&-NodeMCU-Setup#6-selecting-the-esp8266-arduino-board)
* Select Tools > ESP8266 Sketch Data Upload menu item.
  * ![Imgur](https://i.imgur.com/P8PMxuL.png) 
* This should start uploading the files into ESP8266 flash file system. When done, the IDE status bar will display SPIFFS Image Uploaded message. It might take a few minutes for large file system sizes.
  * ![Imgur](https://i.imgur.com/dyE63Vn.png)

## Sketch upload
> The Arduino IDE very conveniently includes a serial monitor to see the output from the esp8266 module. It can be launched from the Tools menu and selecting Serial Monitor
* The NodeMCU needs to be placed in programming mode 
  * This is done by holding down the FLASH button and then pressing and releasing the RST button. If you have the serial monitor open you will see a string of garbage similar to the image below.
    * ![Imgur](https://i.imgur.com/FixR0tc.png)
* You can now upload the sketch by going to the Sketch menu and then choosing Upload
  * The sketch will compile and upload this will take several minutes. Once complete you should see similar output in the serial monitor as below
    * ![Imgur](https://i.imgur.com/F85uPie.png)
* The web interface should now be available at the IP address you specified