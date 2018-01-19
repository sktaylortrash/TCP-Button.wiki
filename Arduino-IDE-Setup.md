## 1: Download and install the Arduino IDE
> Everything was tested with version 1.8.5 but should be fine in later versions
* Go to [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) 
* Download the correct installer for your operating system. 
  * I will explain all things going forward assuming you use windows
* Double click the '.exe' and carryout the install. Selecting Yes when prompted.

## 2: Add the ESP8266 to the Boards Manager
* Open Arduino IDE.
* Select; 'File' -> 'Preferences'.
* From 'Settings' Tab enter the following URL into the 'Additional Boards Manager URLs:' Text box. 
  * https://github.com/esp8266/Arduino/releases/download/2.4.0-rc2/package_esp8266com_index.json
    * We are using the release candidate branch as the current stable branch doesn't incorporate a fix for the [Krack Attack](https://www.krackattacks.com/) for WPA2
* Click 'Ok'

![Imgur](https://i.imgur.com/WoN5vCF.jpg)

## 3: Install the ESP8266 Board definition
* Select; 'Tools' -> 'Board:(Your current board selection)' -> 'Boards Manager...'
* From the 'Boards Manager' Dialogue, locate the entry for ESP8266 by ESP8266 Community (it was right at the bottom for me) and select 'Install' (the button on the right). At the time of writing v2.4.0-rc2 is what was used. Note: It may take some time, there is a lot to download.
* Click close.

![Imgur](https://i.imgur.com/HNUDIiA.jpg)

## 4: Installing ESP8266 filesystem uploader (SPIFFS)
> The ESP8266 microcontroller has an onboard flash storage area of 1-4Mb we will store our config files and web page data there
* Download the current release of the tool from [https://github.com/esp8266/arduino-esp8266fs-plugin/releases/latest](https://github.com/esp8266/arduino-esp8266fs-plugin/releases/latest)
* In your Arduino sketchbook directory, create tools directory if it doesn't exist yet. (ie. C:\Users\\<UserName\>\Documents\Arduino\tools\)
* Unpack the tool into tools directory (ie. C:\Users\\<UserName\>\Documents\Arduino\tools\esp8266fs.jar).
* Restart Arduino IDE.

## 5: Required Library installations
> This firmware requires 3 additional libraries to be installed. Each has a slightly different installation method. 
### ArdiunoJSON
[![IMAGE ALT TEXT](http://img.youtube.com/vi/GUTpaY1YaXo/0.jpg)](http://www.youtube.com/watch?v=GUTpaY1YaXo "How to install ArduinoJson")
### Bounce2
**DOWNLOAD**
* Download the latest version (version 2) here: https://github.com/thomasfredericks/Bounce2/archive/master.zip<br>

**INSTALL/IMPORT**
* From the menu choose Sketch -> Include Library -> Add .zip Library
* Browse to where you downloaded the file above and click Open
  * ![Imgur](https://i.imgur.com/kHUB4In.png)
### SimpleTimer
Follow the instructions as provided by the author [http://playground.arduino.cc/Code/SimpleTimer#Download](http://playground.arduino.cc/Code/SimpleTimer#Download)

## 6: Installing & Connecting the NodeMCU
> The boards I used have a built in serial programmer with the CH340G chipset. So serial drivers must be installed
* Download the appropriate drivers from [https://github.com/nodemcu/nodemcu-devkit/tree/master/Drivers](https://github.com/nodemcu/nodemcu-devkit/tree/master/Drivers)
* Extract and install as appropriate for your operating system
* Plug the board into your computer using a standard USB-A --> Mini-USB cable 
* Confirm the drivers have been installed and note the COM Port that was assigned by looking in Device Manager
![Imgur](https://i.imgur.com/FxhSxJP.jpg)

## 7: Selecting the ESP8266 Arduino Board
* Select; 'Tools' -> 'Board:(Your current board selection)' -> NodeMCU 1.0 (ESP-12E Module)
* Select; 'Tools' -> 'Flash Size:(Default selection)' -> 4M (1M SPIFFS)
* Select; 'Tools' -> 'Port' -> COMx (Where x is the port you noted in Device Manager)
![Imgur](https://i.imgur.com/uZvEdNF.jpg)