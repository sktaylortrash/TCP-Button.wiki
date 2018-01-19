## Just a few caveats and notes on this project

* The firmware on these devices keeps track of the last light state in Real-Time only for it's own activations
  * If you turn a light, room or scene on elsewhere; either from the Web Interface, TCP's remote or the mobile app. It may take up to a minute before the button device is aware of this change. This is because it only polls for external status changes every 60 seconds. 
  * The only real side effect of this delay is that if you attempt to turn a light on or off within 60 seconds of toggling it elsewhere you may need to press the button twice to achieve the desired result
* The firmware assumes you are not requiring the API password for local connections only external.
* More as I think of them or questions arise :)