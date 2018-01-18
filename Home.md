# Make your own remote switches for TCP Connected bulbs
## 1 or 2 device switches connected through an esp8266 microcontroller

> Controls lights managed with https://github.com/bren1818/TCPLightingWebInterface

All testing was performed with NodeMCU development boards V2 but should be reproducable on any esp8266 based board. The NodeMCU board was chosen as it already has a 5v --> 3.3v convertor and breadboad sized pinouts attached


### Bill of Materials
> As my assumption is that most people interested in this setup will not be Canadian like myself the Amazon links I will include are for .com and not .ca. If you are a fellow Canuck and would like localized links let me know.

1. ESP8266 based device: The offical Amica produced NodeMCU V2 as pictured was used for all testing: [http://amzn.to/2mUXJZh](http://amzn.to/2mUXJZh)

[![Imgur](https://i.imgur.com/NAeLlJM.png)![Imgur](https://i.imgur.com/IzlJZnr.png)](http://amzn.to/2mUXJZh)
> I have also heard good things about the Geekcreit unit from Banggood.com: http://bit.ly/2DqFqFG

2. Momentary Push Button: This is not a switch in the traditional sense that it flips to an on/off position but rather a button.
    1. For consistency of look as all my home switches are of the decora style I followed the instructions in this video
[![IMAGE ALT TEXT](http://img.youtube.com/vi/_QJgYJfNKRI/0.jpg)](http://www.youtube.com/watch?v=_QJgYJfNKRI "Decora Style paddle switch conversion to momentary button action")
    2. If you wanted to build some buttons into a desktop or bedside table surface smaller more decorative buttons could be used. Like these: http://amzn.to/2FPz3sZ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[![Imgur](https://i.imgur.com/nevmru4.png)](http://amzn.to/2FPz3sZ)

3. Power Supply: Most sources seem to indicate that a NodeMCU board will run off a micro-usb power source of 1.0 amp. I would recommend at least 1.5 amp.  So basically any reasonably modern cellphone charger, that's not an Apple product.

4. Solderless breadboard: This is optional but if you don't want to solder things or you want to build a test unit on a table then these are invaluable. All of my prototyping including within electrical boxes with the decora switches made use of them. [http://amzn.to/2mSfIiP](http://amzn.to/2mSfIiP) ![Imgur](https://i.imgur.com/DZXL2vY.png) ![Imgur](https://i.imgur.com/KKz7Eps.png)

5. Dupont Wires: Again Optional. These wire have 2 types of ends male and female. Male ends will plug directly into a breadboard and female ends will fit over the pins on the NodeMCU. [http://amzn.to/2FR5erT](http://amzn.to/2FR5erT)
![Imgur](https://i.imgur.com/VAZDAwT.png)

6. Enclosure: What kind of enclosure you use will greatly depend on where you intend to mount the button and controller.