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
    * We are using the release candidate branch as the current release branch doesn't incorporate a fix for the [Krack Attack](https://www.krackattacks.com/) for WPA2
* Click 'Ok'
![](https://user-images.githubusercontent.com/23568795/35067344-39c68e34-fb99-11e7-9858-e0e12b72784b.jpg)