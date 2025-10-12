This project is a guide to the R36H and R36S handheld retro consoles.
Since I own a Boyhom R36H and have gone through the process of updating, configuring, and customizing it, I’d like to share my findings and the knowledge I gathered along the way.

## (DRAFT...)
### Useful links

Install ArkOS YT video guide: https://www.youtube.com/watch?v=5y-zTkEGJkI

Written guide: https://www.teamxnl.com/installing-or-updating-arkos-r36s-r36h/

How to add Amiga game YT guide: https://www.youtube.com/watch?v=t5Nd4uEVsHY

Recommended microSD Cards (dirtwave) guide: https://dirtywave.com/pages/recommended-microsd-cards

Official ArkOS github project: https://github.com/christianhaitian/arkos

RG351MP FAQ: https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG351MP

Community Maitained ArkOS: https://github.com/AeolusUX/ArkOS-R3XS

Dirtywave M8 headless tracker project on Github: https://github.com/Dirtywave/M8Firmware

ZX Spectrum SoundTracker 1.1 running on R36H (YT): https://www.youtube.com/watch?v=729jATLRYW4

Amiga ProTracker 2.3f running on R36H (YT): https://www.youtube.com/watch?v=Z08yWQFMKy4

Libreto Retroarch guide: https://docs.libretro.com/

Libreto Retroarch ZX Spectrum guide: https://docs.libretro.com/library/fuse/

Libreto Retroarch Amiga guide: https://docs.libretro.com/library/puae/

### SSH connection into console
You can have wifi connection when you use supported WIFI USB dongle. I ame using MSI one.
In "Options" menu in console UI you have "WIFI" section. In this section you can connect to any of wifi networks available.
First you have to "Connect to new WIFI connection", where you can connect yo wifi network you want. Of course you also need to put password to this network.  
After successful connection you have your network info in "Current Network Info" within network manager.  
For succesful remote connection you need to enable "Enable Remote Services" in main "Options". You will have connection "Address" in "Network Info".

For example:
```
ssh ark@192.168.0.104
```
When you successfully connect console to the internet also system time of console will be updates according to selected Time Zone (START button > Advanced Settings > Time Zone)

### ArkOS OTA update
Because updates of the original ArcOS aren't that frequent, you can use OTA (over-the-air) update.  
You need stable wifi connection. Then you can use "UPDATE" section in main "OPTIONS".

## ArkOS is Ubuntu
ArkOS is based on Ubuntu 19.10, so you can use normal shell commands and also `apt install` command.

## Amiga emulation

### Enabling UAE settings
Amiga emulator engine supports .UAE configuration files which are widely used by the Amiga emulators.  
You can copy your .uae files to /roms/amiga/ folder, but by default you can see them. You can use them via "Load Content" in RetroArch menu (SELECT+X while app running or from RetroArch main menu).  
If you want to display files with .uae extension, you need to modify RetroArch configuration file.  
To do that you have to ssh into console and modify "/etc/emulationstation/es_systems.cfg" file.  
Files are displayed normally in alfabetical order, so when you have for example application.adf and application.uae, you can load the second one, to use UAE settings.

Find following section:
```xml title="es_systems.cfg"
<system>
    <name>amiga</name>
    <fullname>Commodore Amiga</fullname>
    <path>/roms/amiga</path>
    <extension>.adf .adz .dms .ipf .zip .7z</extension>
    <command>...</command>
</system>
```

Edit the <extension> line and add .uae like so:
```
<extension>.uae .adf .adz .dms .ipf .zip .7z</extension>
```
You can use command "sudo vi es_systems.cfg" for file edit.  
Now you can see also files with .uae extension. By default you can see no extension in listing just filename.


### Amiga ProTracker 2.3f
Download Amiga ProTracker 2.3f: https://github.com/8bitbubsy/pt23f

#### Amiga ProTracker UAE configuration file
```ini title="Pt23f.uae"
# Pt23f.uae

# --- PUAE config for ArkOS ---
kickstart=auto

# Boot ProTracker floppy
floppy0=/roms/amiga/Pt23f.adf

# Mount a writable hard drive for your MODs
# modules have to be copied in /roms/amiga/modules/ folder
filesystem2=rw,DH0:Work:/roms/amiga/,0
filesystem2=rw,DH1:Mods:/roms/amiga/modules/,0

# Prevent auto-boot from HDDs
boot1=floppy
```
