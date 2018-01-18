## Obtain and place the files

* Download the latest release from [https://github.com/sktaylortrash/TCP-Button/releases](https://github.com/sktaylortrash/TCP-Button/releases)
* Extract the files and rename the resulting folder to remove the version number ie. TCP-Button-0.1.1 - > TCP-Button
* For simplicity you should move the folder to the Arduino user directory - ie. C:\Users\\<UserName\>\Documents\Arduino

## Editing the config files

The settings are defined by two JSON files: config.json and tcp.json they are located in the DATA directory
> **config.json** contains the settings fir accessing your network ie. Wifi credentials and ip settings

> **tcp.json** contains the settings for interfacing with the API presented by the [TCPLightingWebInterface](https://github.com/bren1818/TCPLightingWebInterface)

In testing I found that the DHCP client on these units has an issue with sending bad requests on restart.  If the unit was for some reason restarted repeatedly it could consume all the available IP's in your DHCP scope.  As such this software requires that each microcontroller have a static IP

### config.json 
This file is relatively self explanatory. Edit the entries to match your local network. SSIDs and Passwords are case sensitive.
* ssid -  name of your wifi network
* password - password of your wifi network
* localhost - These units provide mDNS services so if you have bonjour installed on your PC you would be able to access the devices by using the url **localhost**.local
> ip, gw, sn & ns are stored in arrays so are comma separated rather the common period deliminated that you would usually see. As such for simplicity and to remind you of this they are in the example listed on 4 separate lines but could also be entered in the config file like 172, 168, 100, 101
* ip - static ip of device
* gw - default gateway - usually your firewall
* sn - subnet mask.  In most home networks this will be 255, 255, 255, 0 - you can confirm this by checking another host on your network
* ns - name server, or DNS server


### tcp.json
This File defines the settings needed to communicate with your local implementation of [TCPLightingWebInterface](https://github.com/bren1818/TCPLightingWebInterface)
* tcphost - Hostname or ip address of your TCPLightingWebInterface box
* port - Usually 443 unless you are running on a non-standard port
* bttnNm - Display only used in web interface
* NdMdl - Mandatory - needed to define whether you are setting up a 1 or 2 button device
  * Accepted values **BTN** or **2BTN**
* dvcnm1 - Display Only - used to identify device in web interface
* dvctyp1 - Mandatory - used to identify what type of item you intend to control
  * Accepted values **Device**, **Room** or **Scene**
* dvcid1 - Mandatory - This number is most easily visible in the IFTTT query builder of your TCPLightingWebInterface
> The fields ending in 2 are only relevant for a 2 button implementation
* dvcnm2  - Display Only - used to identify device in web interface
* dvctyp2 - Mandatory - used to identify what type of item you intend to control
  * Accepted values **Device**, **Room** or **Scene**
* dvcid2 - Mandatory - This number is most easily visible in the IFTTT query builder of your TCPLightingWebInterface
* fwUrlBase - hostname of server containing Firmware updates - this feature is disabled by default
* fngrprnt - This is the fingerprint or thumbprint of your SSL certificate ie. "2d 55 4b dc 65 fa a7 4a a7 c0 28 52 13 85 6e 74 11 75 f0 6f"
  * To find it in Chrome
``` 
Go to the Three Dots Menu -> More Tools -> Developer Tools, and click on the Security Tab. 
This will give you a Security Overview with a View Certificate Button. 
Click it and the windows certificate viewer will open. 
Click the Details tab. Scroll down to the field called Thumbprint. 
Copy and paste the value there making sure you keep the spaces
```