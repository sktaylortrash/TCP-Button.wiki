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