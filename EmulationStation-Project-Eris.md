# Emulators

* RetroArch bios go in the `project_eris\opt\retroarch\system\` folder
* Some bios require extra folders:

System/Core|Folder Name
:----------|:----------
BlueMSX|`Databases\` & `Machines\`
Final Burn Neo (Arcade)|`fbneo\`
Flycast|`dc\`
Fuse (Sinclair ZX 81)|`fuse\`|
Mame 2003|`mame2003-plus\samples\`|
Neko Project II/Kai (NEC PC-98)|`np2kai\`
NeoCD (NeoGeoCD)|`neocd\`
Quasi88 (NEC PC-88)|`quasi88\`

System|Emulator|Rom format|BIOS|
:-----|:-------|:---------|:---|
3DO Interactive Multiplayer| Opera|.iso, .chd, .bin/.cue|_**Required:**_ panafz1.bin, panafz10.bin, panafz10-norsa.bin, panafz10e-anvil.bin, panafz10e-anvil-norsa.bin, panafz1j.bin, panafz1j-norsa.bin, goldstar.bin, sanyotry.bin, 3do_arcade_saot.bin
Amstrad CPC| Caprice32|.cpc, .dsk|
Arcade (Daphne)| Daphne|.zip, .bat, .exe|
Arcade (FBA)| Final Burn Alpha 2012|.zip|_**Various Required**_
Arcade (FBNeo)| Final Burn Neo|.zip|_**Various Required**_ 
Arcade (MAME)| Mame2003Plus|.zip|_**Various Required**_ 
Atari 800| Atari800|.a52, .bas, .bin, .xex, .atr, .xfd, .dcm, .atr.gz, .xfd.gz|
Atari 2600| Stella|.a26, .bin, .zip, .7z|
Atari 5200| Atari800|.a52, .bin, .zip, .7z|_**Required:**_ 5200.rom, ATARIBAS.ROM
Atari 7800| ProSystem|.a78, .zip|_**Required:**_ 7800 BIOS (U).rom
Atari Jaguar| Virtual Jaguar| .j64, .jag, .rom, .abs, .cof, .bin, .prg|
Atari Lynx| Beetle Lynx, Handy|.7z, .lnx, .zip|_**Required:**_ lynxboot.img
Atari ST| Hatari|.st, .msa, .stx, .dim, .ipf, .zip|_**Required:**_ tos.img
Bandai WonderSwan| Beetle Cygne|.ws, .zip, .7z|
Coleco Vision| blueMSX|.bin, .col, .rom, .zip, .7z|_**Required:**_ [blueMSX](http://bluemsx.msxblue.com/download.html)
Commodore Amiga| PUAE|.adf, .hdf, .lha, .zip|_**Required:**_ kick33180.A500, kick34005.A500, kick40068.A1200
Commodore C64| VICE x64|.d64, .zip, .7z, .t64, .crt, .prg, .nib, .tap|
DOS| DOSBox-SVN|.exe, .bat, .zip, .7z|
Handheld Electronic| GW|.mgw, .zip, .7z|
Mattel Intellivision| FreeIntv|.bin, .int, .zip, .7z|_**Required:**_ exec.bin, grom.bin
MSX| blueMSX|.cas, .dsk, .mx1, .mx2, .rom|_**Required:**_ [blueMSX](http://bluemsx.msxblue.com/download.html)
NEC PC Engine/TurboGrafx-16| Beetle PCE Fast|.pce, .zip, .7z|
NEC PC Engine CD/TurboGrafx CD| Beetle PCE Fast|.chd, .cue, .m3u|_**Required:**_ syscard3.pce _**Optional:**_ gexpress.pce, syscard1.pce, syscard2.pce
Nintendo 64| Parallel|.z64, .n64, .v64, .zip, .7z|
Nintendo DS| Drastic|.nds, .zip, .bin, .7z|
Nintendo Entertainment System| FCEUmm|.nes, .fds, .zip, .7z|
Nintendo GameBoy Advance| mGBA|.gba, .zip, .7z|_**Optional:**_ gba_bios.bin
Nintendo GameBoy| Gambatte|.gb, .zip, .7z|_**Optional:**_ gb_bios.bin, sgb_bios.bin
Nintendo GameBoy Color| Gambatte|.gbc, .zip, .7z|_**Optional:**_ gbc_bios.bin, sgb_bios.bin
Nintendo SNES| Snes9x|.fig, .smc, .sfc, .zip, .7z|
Nintendo Virtual Boy| Beetle VB|.vb, .vboy, .zip, .7z, .bin|
ScummVM| ScummVM|.zip, .svm, .7z|
Sega 32X| PicoDrive|.32x, .7z, .bin, .md, .smd, .zip|
Sega CD/Mega CD| Genesis Plus GX|.chd, .bin/cue, .iso|_**Required:**_ bios_CD_U.bin, bios_CD_E.bin, bios_CD_J.bin
Sega Dreamcast| Flycast|.chd, .bin/.cue, .bin/.gdi, .bin/cdi, zip, .7z|_**Required:**_ dc/dc_boot.bin, dc/dc_flash.bin
Sega Game Gear| Genesis Plus GX|.gg, .zip, .7z|_**Optional:**_ bios.gg
Sega Genesis/MegaDrive| Genesis Plus GX|.7z, .bin, .gen, .md, .sg, .smd, .zip|_**Optional:**_ bios_MD.bin
Sega Master System| Genesis Plus GX|.7z, .sms, .zip|_**Optional:**_ bios_E.sms, bios_U.sms, bios_J.sms
Sega Naomi| Flycast|.ist, .bin, .chd/.zip|_**Required:**_ naomi.zip, hod2bios.zip, f355dlx.zip, f355bios.zip, airlbios.zip
Sega Saturn| Yabause|.iso, .mdf, .bin/.cue, .chd, .m3u|_**Optional:**_ saturn_bios.bin
Sega SG-1000| Genesis Plus GX|.7z, .bin, .sg, .zip|
Sinclair ZX Spectrum| Fuse|.sna, .szx, .z80, .tap, .tzx, .gz, .udi, .mgt, .img, .trd, .scl, .dsk|
SNK Neo Geo|Final Burn Alpha 2012|.chd, zip, .7z|_**Required:**_ neogeo.zip
SNK Neo Geo CD| Final Burn Alpha 2012|.chd, zip, .7z|_**Required:**_ neocd_f.rom, neocd_sf.rom, front-sp1.bin, neocd_t.rom, neocd_st.rom, top-sp1.bin, neocd_z.rom, neocd_sz.rom, neocd.bin, ng-lo.rom, 000-lo.lo, uni-bioscd.rom, neocd.zip
SNK Neo Geo Pocket| Beetle NeoPop|.ngp, .zip, .7z|
Sony PlayStation| PCSX-ReArmed|.chd, .pbp, .bin/.cue, .m3u, .cbn, .img, .iso, .mdf|_**Required:**_ scph5000.bin, scph5001.bin, scph5002.bin, psxonpsp660.bin
Sony PlayStation Portable| PPSSPP|.iso, .cso, .pbp|

# Launching Drastic/PPSSPP Standalone

<details>
<summary>Launching Drastic/PPSSPP Standalones in EmulationStation</summary>
<br>

1. Download [ES Additions from ShreyaRayne](https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/ES_Additions.zip)

2. Download [PPSSPP](https://classicmodscloud.com/project_eris/mods/1.0.0/ppsspp_1.9.3_SONYPSC-2a76633.mod) and [Drastic](https://classicmodscloud.com/project_eris/mods/1.0.0/drastic_2.5.0.4_SONYPSC-8217665.mod) standalone and place it in the mods folder of your Poject Eris adapter

3. Copy and overwrite the `project_eris` folder/files from the ES_Additions.7z over to your Project Eris adapter

</details>

# Launching N64

<details>
<summary>Launching N64</summary>
<br>

1. Open `project_eris\opt\emulationstation\.emulationstation\es_systems.cfg` with a notepad editor

2. CTRL+F `n64` 

3. Switch `<command>es_launch_ra parallel_n64_libretro.so %ROM%</command>` to one of these choices:

[Glupen64 core](https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/km_glupen64_libretro.zip)|Mupen64plus Next|
:----|:----|
`<command>es_launch_ra km_glupen64_libretro.so %ROM%</command>`|`<command>es_launch_ra mupen64plus_next_libretro.so %ROM%</command>`

4. Save file

</details>

# Launching Atari 2600

<details>
<summary>Launching Atari 2600</summary>
<br>

1. Open `project_eris\opt\emulationstation\.emulationstation\es_systems.cfg` with a notepad editor

2. CTRL+F `a2600` 

3. Switch `<command>es_launch_ra stella_libretro.so %ROM%</command>` to `<command>es_launch_ra stella2014_libretro.so %ROM%</command>`

4. Save file

</details>

# Launching Atari 800

<details>
<summary>Launching Atari 800</summary>
<br>

1. Make sure to add your atari800 bios before launching the core

2. If you launched the core beforehand then simply delete the file `atari800.cfg` in `project_eris\opt\retroarch\config\retroarch\`

</details>


# Launching Dreamcast

<details>
<summary>Launching Dreamcast/Genesis</summary>
<br>

1. Switch out the Dreamcast core with [kmfd's Flycast core](https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Files/km_flycast_xtreme_libretro.zip) to fix launching issues.

2. Rename the Flycast core to `flycast_libretro.so` or edit the `es_systems.cfg` to reflect the change

</details>

# Launching Genesis

<details>
<summary>Launching Genesis</summary>
<br>

1. Download an [updated build of Genesis Plus GX](https://raw.githubusercontent.com/Jetup13/PlayStation-Classic-Wiki/main/Cores/cores/genesis_plus_gx_libretro.so)

</details>

# Launching Mame

<details>
<summary>Launching MAME</summary>
<br>

1. Create a folder called `Mame` in the roms folder

2. Use a MAME 2003-Plus or MAME 0.78 romset. Libretro info [here](https://docs.libretro.com/guides/arcade-getting-started/#step-2-use-the-correct-version-romsets-for-that-emulator)

</details>

# Skraper UI

|Name|Required|Notes|
|:------------|:----------------:|:-------------|
[Skraper UI Download](http://skraper.net/)|🟢||
[Screen Scraper Acccount](https://www.screenscraper.fr/)|🔴|Not required but useful for faster scraping|


<details>
<summary>Tutorial Dropdown</summary>
<br>

|Step|Image|
|:------------|:----------------:|
#1 Login into your account or select I don't have an account > Next|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/1skraper.png)|
#2 Select Generic Emulation > Next|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/2skraper.png)|
#3 Click the folder icon and locate your `roms\` folder on your usb adapter > Next|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/3skraper.png)|
#4 Click Next on the media setup wizard|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/4skraper.png)|
#5 Click the `Media` tab > Press the minus bottom to remove one of the medias > Switch the remaining media type to `Image` and `Box2D` > Make sure `Link from node none` is set to on in the Gamelist link section|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/5skraper.png)|
#6 Click the `Game List` tab and click the arrow in the gamelist type field till its on emulationstation gamelist.xml|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/6skraper.png)|
#7 (Not recommended) If you want faster scraping you can have it set to match by filename only.|![](https://github.com/Jetup13/PlayStation-Classic-Wiki/blob/main/Images/7skraper.png)|

</details>