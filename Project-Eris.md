# Project Eris Install

Requirements|Notes
:-----------|:----|
PlayStation Classic console|
5v 2a power supply|Make sure its not a quick/fast charger
USB Flash Drive or Micro/SD Adapter|Not all usb adapters work due to the front port low power limit
(Optional) External Powered USB Hub|To bypass front port power limit for install
(Optional) OTG Cable|To bypass front port power limit _after_ install
Project Eris|[Download](https://classicmodscloud.com/project_eris/Project_Eris-v1.0.0-fb9d576.zip)
MiniTool Partition Wizard|[Download](https://www.partitionwizard.com/free-partition-manager.html)

<details>
<summary>Install Tutorial Dropdown</summary> 
<br>

1. Insert USB/MicroSD adapter into your computer

2. Open MiniTool Partition Wizard

3. Locate the USB/MicroSD adapter > Right Click the USB/MicroSD adapter > Delete All Partitions

4. Right Click the empty partition > Select Create > Name the Partition Label `SONY` all caps > Change File System to FAT32 > Click ok and then Apply

5. Extract Project Eris zip contents to the newly formatted USB/MicroSD adapter

6. Plug the USB/MicroSD adapter into the PlayStation Classic console > Turn on console > Let it install Project Eris

7. After install make sure your PlayStation Classic console is off and eject the USB/MicroSD adapter > Insert the USB/MicroSD adapter > Copy/backup the files/folders from the USB/MicroSD adapter onto your computer (these will be needed in step 9)

8. Open MiniTool Partition Wizard and follow steps 3~4 again but choose NTFS or exFat for the File System

9. Copy back the file/folders from step 7 onto the USB/MicroSD adapter

10. Insert USB/MicroSD adapter into the PlayStation Classic console, power on, enjoy!

11. It's highly recommended to plug your Project Eris USB/MicroSD adapter into an OTG cable after install to prevent USB corruption and power related issues

</details>

<details>
<summary>Image Dropdown</summary>
<br>

Step|Image|
:----|:----:|
Step 3|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/install1.png)
Step 4|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/install2.png)
Step 8|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/install8.png)

</details>

* **Use an OTG cable or external USB powered hub to prevent damaging your PlayStation Classic and/or USB/MicroSD adapter**
* OTG cables can't be used until after Project Eris installs
* Not every USB Flashdrive or Micro SD Adapter works. This is due to the front ports only providing around 100mA. If the USB or Micro SD doesn't work try with another. Micro SD Adapter seem to require less among the two.

# Project Eris Boot Menu

### Settings

* Press `L1` in the Boot Menu to enter Project Eris Settings menu

<details>
<summary>Settings Dropdown</summary>
<br>

Options|Information
:------|:----------
Enable Logging|Enables log files in `logs\`
Clear Logs on Boot|
Force System Redump|Forces backup process
Link Internal & USB Games|Shows both Internal & External Games in the Stock UI
Display Games in Alphabetical Order|
Launch Games in RA from Stock UI|
Generate RA Playlist for Internal Games|
Generate RA Playlist for USB Games|
Network Support|Enables WiFi
Bluetooth Support|
Display RA Loading Screen|Launching Stock UI w/RA shows a loading screen
Display Project Eris Splay Screen|
Interrupt Sony Boot Animation|
Disable Health Warning|
Display App Launchers in Carousel|
Selected Theme|
Custom Theme Music|
Load Random Theme|
Boot Menu Music|
Enable Write Access to GAADATA|

</details>

### Network Manager

* Must enable `Network Support` in the `Settings` menu
* `Cannot connect to wpa supplicant` error: Create a `ssid.cfg` file with the first line with your WiFi's `ssid`. Second line as the `password`. Place file in `project_eris\etc\project_eris\CFG\`
* Confirm WiFi is working by opening `RetroArch` > `Information` > `Network Information`

> Example:
```
MicrowaveToasterSSID
MicrowavedBananasPassword
```

# Project Eris Desktop App

* [Download](https://modmyclassic.com/?download=1&kccpid=5532&kcccount=https://classicmodscloud.com/project_eris/ProjectErisDesktopUI1.0.0.zip)

### How to add PS1 games

<details>
<summary>Manually add PS1 games dropdown</summary>
<br>

Step|Image|
:---|:---:|
Click new game|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/addgame1.png)
Drag and drop your PS1 .bin/.cue/.iso/.img/.chd/.pbp rom into the filelist box|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/addgame2.png)
Click `Edit Game & Boxart` > Search game > Use the transfer info/cover buttons|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/addgame3.png)
Click all `Auto Rename` buttons > If using .bin/.cue click Edit cue file(s) > Auto|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/addgame4.png)
Generate Database > Generate|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/addgame5.png)

</details>

### How to scan roms folder

<details>
<summary>Scan roms dropdown</summary>
<br>

Step|Image
:---|:---:|
Click File > Scan `roms` folder > RetroArch roms|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/scan1.png)
Click accept for each rom|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/scan2.png)
Generate Database > Generate|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/scan3.png)

</details>

### How to scan transfer folder

<details>
<summary>Scan transfer dropdown</summary>
<br>

Step|Image
:---|:---:|
Place your PS1 .bin/.cue/.iso/.img/.pbp roms into the transfer folder|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/transfer1.png)
Click File > Scan `transfer` folder|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/transfer2.png)
Generate Database > Generate|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/addgame5.png)

</details>

### Errors

* If you get `Unhandled exception...` error use Compcoms Experimental build.
* [Download](https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/projectErisUI_experimental_test.zip) > Replace exe

# How to add PSX games (Transfer Folder)

* Place your PSX games into the `transfer\` folder
* They must be in `.bin/.cue`, `.pbp`, `.img`, or `.iso` format
* No sub folders