# Make your own remote switches for TCP Connected bulbs
## 1 or 2 device switches connected through an esp8266 microcontroller

> Controls lights managed with https://github.com/bren1818/TCPLightingWebInterface

All testing was performed with NodeMCU development boards V2 but should be reproducable on any esp8266 based board. The NodeMCU board was chosen as it already has a 5v --> 3.3v convertor and breadboad sized pinouts attached


### Bill of Materials
> As my assumption is that most people interested in this setup will not be Canadian like myself the Amazon links I will include are for .com and not .ca. If you are a fellow Canuck and would like localized links let me know.

1. ESP8266 based device: The offical Amica produced NodeMCU V2 as pictured was used for all testing: [http://amzn.to/2mUXJZh](http://amzn.to/2mUXJZh)

[![Imgur](https://i.imgur.com/NAeLlJM.png)![Imgur](https://i.imgur.com/IzlJZnr.png)](http://amzn.to/2mUXJZh){:target="_blank"}
> I have also heard good things about the Geekcreit unit from Banggood.com: http://bit.ly/2DqFqFG

2. Momentary Push Button: This is not a switch in the traditional sense that it flips to an on/off position but rather a button.
    1. For consistency of look as all my home switches are of the decora style I followed the instructions in this video
[![IMAGE ALT TEXT](http://img.youtube.com/vi/_QJgYJfNKRI/0.jpg)](http://www.youtube.com/watch?v=_QJgYJfNKRI "Decora Style paddle switch conversion to momentary button action")


