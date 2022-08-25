# OTG Cables

* OTB cables only work after installing kernel
* This is a small list of OTG cables that work. This should give you an idea on what to look for in a OTG cable

Working|Notes
:------|:----|
[Chromecast Ethernet Adapter](https://www.amazon.com/Chromecast-Ethernet-Adapter-Micro-RJ45/dp/B07BDJN76M/)|Includes Ethernet Adapter
[HUB OTG 1](https://www.amazon.com/SUYAMA-Adapter-All-New-Nintendo-Playstation/dp/B07VVNNQ8Q/)|
[HUB OTG 2 UK](https://www.amazon.co.uk/SUYAMA-Adapter-All-New-Nintendo-PlayStation/dp/B07Z4RHJ2D)
[Octopus 1](https://www.amazon.com/gp/product/B00LTHBCNM)|
[Octopus 2 UK](https://www.amazon.co.uk/SAMTECH-Multi-function-Adapter-Connector-Smartphone-Black/dp/B00TZZM5UY)|
[Y Adapter 1](https://www.ebay.com/itm/224981826889)|
[Y Adapter 2](https://www.amazon.com/gp/product/B07FY9Z9GD)|
[Y Adapter 3](https://www.amazon.com/gp/product/B00JCZ2FQQ)|

# Wifi

* Always insert your Wifi adapter into an OTG or externally powered USB hub
* Drivers can be placed in `project_eris\etc\project_eris\SUP\modules`
* Edit and include the name of the module in `project_eris\etc\project_eris\CFG\modules_to_load` to add your module
* Firmware needs to be placed in `project_eris\network\lib\firmware`

Working|Notes
:------|:----|
MT7601U|Requires [driver](https://drive.google.com/drive/folders/11KGGd-qUwgZXwzrYyuI98rTB_6SqMZqa) and [firmware](http://git.kernel.org/cgit/linux/kernel/git/firmware/linux-firmware.git/plain/mt7601u.bin)
R8152|Requires [driver](https://drive.google.com/drive/folders/11KGGd-qUwgZXwzrYyuI98rTB_6SqMZqa)
RTL8188EU|
RTL8188FTV (RTL8188FU chip)|Requires [driver](https://drive.google.com/drive/folders/11KGGd-qUwgZXwzrYyuI98rTB_6SqMZqa)
[TL-WN725N](https://www.amazon.com/wifi-adapter-usb-pc-network/dp/B008IFXQFU)|

<details>
<summary>Cannot connect to wpa supplicant</summary>
<br>

Create a `ssid.cfg` file

First line SSID 
Second line password.

Example:
```
MicrowaveToasterSSID
MicrowavedBananasPassword
```

Save file in
`project_eris\etc\project_eris\CFG\`

Confirm if WiFi is working by loading RetroArch and checking Network Information

</details>