> The way you wire the buttons will depend greatly on your button choice and whether or not you are using a breadboard.

* Button 1 is triggered by connecting the pin labelled D7 to one of the pins labelled GND
* Button 2 is triggered by connecting the pin labelled D6 to one of the pins labelled GND

Below are several examples of how I connected buttons in testing. But there are many variations. If using the 2 button version you can either tie one ground to both buttons and return their second legs to D7 & D6 or if it makes more sense in your configuration you could use the second ground on the other side of the board.

![Imgur](https://i.imgur.com/HYspemO.png)
![Imgur](https://i.imgur.com/gymZSM7.png)
![Imgur](https://i.imgur.com/IL4RhFK.png)


Once you have a button wired between D7 or D6 and GND  you should be able to test the triggering you previously tested from the web interface.