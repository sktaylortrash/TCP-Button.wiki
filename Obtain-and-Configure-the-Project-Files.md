## Obtain and place the files

* Download the latest release from [https://github.com/sktaylortrash/TCP-Button/releases](https://github.com/sktaylortrash/TCP-Button/releases)
* Extract the files and rename the resulting folder to remove the version number ie. TCP-Button-0.1.1 - > TCP-Button
* For simplicity you should move the folder to the Arduino user directory - ie. C:\Users\\<UserName\>\Documents\Arduino

## Editing the config files

The settings are defined by two JSON files: config.json and tcp.json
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

```
{
  "ssid": "WIFI-Network-Name",
  "password": "WIFI-Password",
  "localhost": "HOSTNAME-Of-Device",
  "ip": [
    172,
    16,
    33,
    152
  ],
"gw": [
    172,
    16,
    33,
    253
  ],
  "sn": [
    255,
    255,
    255,
    0
  ],
  "ns": [
    172,
    16,
    33,
    4
  ]
}
```

### tcp.json
```
{
  "tcphost": "lighting.local",
  "port": 443,
  "bttnNm": "Button",
  "NdMdl": "2BTN",
  "dvcnm1": "Living Room",
  "dvctyp1": "Room",
  "dvcid1": 2147483643,
  "dvcnm2": "Lamp",
  "dvctyp2": "Device",
  "dvcid2": 216773570733536747,
  "fwUrlBase": "http://lighting.local/firmware/", (hostname of server containing Firmware updates),
  "fngrprnt": "2d 55 4b dc 65 fa a7 4a a7 d0 28 52 03 85 6e 74 11 75 f0 6f"  
}
```