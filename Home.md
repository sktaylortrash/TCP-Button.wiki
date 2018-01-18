![Imgur](https://i.imgur.com/021hTHZ.jpg)
# DIY remote switches
## 1 or 2 device switches connected through an esp8266 microcontroller

> Controls lights managed with https://github.com/bren1818/TCPLightingWebInterface

All testing was performed with NodeMCU development boards V2 but should be reproducable on any esp8266 based board. The NodeMCU board was chosen as it already has a 5v --> 3.3v convertor and breadboad sized pinouts attached.

![Imgur](https://i.imgur.com/NAeLlJM.png)

> This is in no way meant to be an exhaustive tutorial on the use of the Arduino IDE and the eps8266 microcontroller. There are exhaustive tutorials available on both subjects


### Pre-Requisites 
* A working installation of [TCPLightingWebInterface](https://github.com/bren1818/TCPLightingWebInterface)
  * With SSL/HTTPS Enabled
* A basic understanding of static VS DHCP provided IP addresses and how they work in your home network

***
## Please note that by using this project you are responsible for understanding and adhering to any and all local codes applicable to where this project might be implemented. Including but not limited to fire and electrical codes. The creator assumes no liability and is simply providing a description of a project he completed for his own personal use
***
 