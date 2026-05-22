This project is a guide for the R36H and R36S handheld retro consoles.  
Since I own an Boyhom R36H and have gone through the process of updating, configuring, and customizing it, I’d like to share my findings and knowledge gathered along the way.

## Useful Links
- 📺 [Install ArkOS YouTube Guide](https://www.youtube.com/watch?v=5y-zTkEGJkI)  
- 📘 [Written ArkOS Install/Update Guide](https://www.teamxnl.com/installing-or-updating-arkos-r36s-r36h/)  
- 🎮 [How to Add Amiga Games (YouTube)](https://www.youtube.com/watch?v=t5Nd4uEVsHY)  
- 🧠 [Official ArkOS GitHub](https://github.com/christianhaitian/arkos)  
- 📖 [RG351MP FAQ (applies to ArkOS in general)](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG351MP)  
- ✅ [ArkOS Emulators and Ports information](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information)
- 🌱 [Community-maintained ArkOS (AeolusUX)](https://github.com/AeolusUX/ArkOS-R3XS)  
- 💻 [Libretro RetroArch Docs](https://docs.libretro.com/)  
- 🕹️ [Libretro ZX Spectrum (Fuse) Docs](https://docs.libretro.com/library/fuse/)  
- ⚙️ [Libretro Amiga (PUAE) Docs](https://docs.libretro.com/library/puae/)  
- 🧩 [ZX Spectrum SoundTracker 1.1 on R36H (YouTube)](https://www.youtube.com/watch?v=729jATLRYW4)  
- 🎶 [Amiga ProTracker 2.3f on R36H (YouTube)](https://www.youtube.com/watch?v=Z08yWQFMKy4)
- 💿 [PC FastTracker 2.09 on R36H (YouTube)](https://www.youtube.com/watch?v=ERfKWmY35WA)

## Hotkeys
**Exit Game**  
SELECT buttom + START button (second press to confirm)

**Pause Game**  
SELECT buttom + A button

**Restart Game**  
SELECT buttom + B button

**Access RetroArch Menu** (_just from game or running app, not from menu or submenus_)  
SELECT buttom + X button

**Adjust brightness**  
push Righ jostick (R3) + Up/Down on the D-pad

**Save / Load Game**  
SELECT button + L1/R1

**Save Position**  
SELECT button + Up/Down on the D-pad

## Accessing ArkOS terminal physically
* Plug in your usb keyboard
* Exit EmulationStation by hitting ALT+F4 on your connected USB keyboard
* You should now have a terminal login screen appear on the screen. Login: `ark` Password: `ark`
* If you'd like to go back to EmulationStation without restarting, do the following: `sudo systemctl restart emulationstation`

## SSH Connection to the Console

Wi-Fi connectivity works if you use a supported USB Wi-Fi dongle. _I’m using my very old MSI US300EX Lite._

In the **Options** menu of the console UI, open the **Wi-Fi** section.  
1. Choose **Connect to New Wi-Fi Network** and enter your network password  
2. To enable remote access (SSH/SFTP/SMB), go to the main **Options** menu and select **Enable Network Services**  
3. Once connected, your network details will appear under **Current Network Info**  

You’ll see your console’s IP address there, e.g.:

```bash
ssh ark@192.168.0.104
```
Default credentials:  
Username: ark  
Password: ark

When connected to the Internet, the system clock will automatically sync to your configured Time Zone (accessible via START → Advanced Settings → Time Zone).

### ArkOS OTA update
Official ArkOS releases are not frequent, but you can use OTA (over-the-air) updates directly.  
You’ll need a stable Wi-Fi connection, then ese the UPDATE section in the main OPTIONS menu.

**Note:** _When updating ArkOS from the official image 12242024, the initial automatic update will install version 03292025, after which subsequent updates will bring it to newer versions._

## Managing roms via web browser
Ensure you've configured your wifi connection to console [here](#ssh-connection-to-the-console). Then use ADDRESS from **Current Network Info** in your desktop or mobile browser along with http protocol, e.g.: `http://192.168.0.104`

## ArkOS is Ubuntu
ArkOS is based on Ubuntu 19.10, so you can use standard shell commands, including: `apt install`.

_**Use caution** — installing large packages can quickly fill your root partition._

## USB Drive Mount functionality doesn't work
Locate mount script "USB Drive Mount.sh" on path /opt/system.  
Script using spaces in its name so use command: `vim "USB Drive Mount.sh"`

Update script with following:
```bash title="USB Drive Mount.sh"
#!/bin/bash
# Enhanced ArkOS mount script — supports USB (/dev/sd*) and SD slot (/dev/mmcblk*)
# Handles FAT, VFAT, ExFAT, NTFS and both partitioned/unpartitioned cards
# Prefer first partition (p1) if multiple exist — ignore others like p2 (Windows system partition)

MOUNTPOINT="/mnt/usbdrive"

# Ensure mount point exists
if [ ! -d "$MOUNTPOINT" ]; then
    sudo mkdir -p "$MOUNTPOINT"
fi

# Auto-detect storage device: prefer partitioned (p1), else raw device
DEVICE=""
for dev in /dev/sda1 /dev/mmcblk1p1 /dev/sda /dev/mmcblk1; do
    if [ -e "$dev" ]; then
        DEVICE="$dev"
        break
    fi
done

if [ -z "$DEVICE" ]; then
    printf "\n\n\e[91mNo supported device found (USB or SD)...\n\033[0m\n"
    sleep 3
    exit 1
fi

# Detect filesystem type (case-insensitive)
filesystem=$(lsblk -no FSTYPE "$DEVICE" 2>/dev/null | tr '[:upper:]' '[:lower:]')

# Some devices (esp. ExFAT raw) may not show FSTYPE, try blkid
if [ -z "$filesystem" ]; then
    filesystem=$(sudo blkid -o value -s TYPE "$DEVICE" 2>/dev/null | tr '[:upper:]' '[:lower:]')
fi

# Map NTFS → ntfs-3g, ExFAT → exfat (depending on system driver)
case "$filesystem" in
    ntfs)
        filesystem="ntfs-3g"
        ;;
    exfat)
        # newer systems may use 'exfat' or 'exfat-fuse' interchangeably
        if ! grep -q exfat /proc/filesystems; then
            filesystem="exfat-fuse"
        fi
        ;;
esac

# Charset options for FAT-like filesystems
altCharSet=""
if [[ "$filesystem" =~ ^(vfat|fat|fat16|fat32|ntfs|ntfs-3g|exfat|exfat-fuse)$ ]]; then
    altCharSet=",iocharset=iso8859-1"
fi

# If still unknown, let mount auto-detect
if [ -z "$filesystem" ]; then
    filesystem="auto"
fi

# Attempt to mount
sudo mount -t "$filesystem" "$DEVICE" "$MOUNTPOINT" -o uid=1002,gid=1002$altCharSet
status=$?

if [ $status -eq 0 ]; then
    printf "\n\n\e[32m$filesystem device ($DEVICE) mounted successfully to $MOUNTPOINT\n\033[0m\n"
    sleep 3
else
    printf "\n\n\e[91mCould not mount device ($DEVICE) — not a supported filesystem (FAT, ExFAT, NTFS)...\n\033[0m\n"
    sleep 3
fi
```
Unmount script mostly works fine, but you can also improve it. Locate script "USB Drive Unmount.sh" and update it:
```bash title="USB Drive Unmount.sh"
#!/bin/bash

MOUNTPOINT="/mnt/usbdrive"

if mountpoint -q "$MOUNTPOINT"; then
    sudo umount "$MOUNTPOINT"
    status=$?
    if [ $status -eq 0 ]; then
        printf "\n\n\e[32mDrive has been safely unmounted from %s...\n" "$MOUNTPOINT"
    else
        printf "\n\n\e[91mFailed to unmount %s (device busy?)\n" "$MOUNTPOINT"
    fi
else
    printf "\n\n\e[93mNo device currently mounted at %s\n" "$MOUNTPOINT"
fi

printf "\033[0m"
sleep 3
```

## Amiga emulation
**Note:** _The official ArkOS, up to version 03292025, uses Amiberry as the default core. Version 07312025 and later use the UAE4ARM core._

### Enabling UAE Configuration Support
The Amiga emulator engine (PUAE) supports .uae configuration files used by desktop Amiga emulators.
You can copy .uae files into the /roms/amiga/ folder.

By default, only .adf and a few other extensions are visible.
To show .uae files directly in the game list, you need to modify the EmulationStation system configuration file.

SSH into your console and edit:
```bash
sudo vi /etc/emulationstation/es_systems.cfg
```

Locate the Amiga section:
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
Save and restart EmulationStation (or reboot the console).

Now .uae files will appear in the Amiga list.  
By default, file extensions are hidden — if both game.adf and game.uae exist, both will display under the same name.


### Amiga ProTracker 2.3f
Download from: https://github.com/8bitbubsy/pt23f

#### ProTracker .uae Configuration Example
```ini title="Pt23f.uae"
# Pt23f.uae

# --- PUAE config for ArkOS ---
kickstart=auto

# Boot ProTracker floppy
floppy0=/roms/amiga/Pt23f.adf

# Mount writable drives
# /roms/amiga/ → Work:
# /roms/amiga/modules/ → Mods:
filesystem2=rw,DH0:Work:/roms/amiga/,0
filesystem2=rw,DH1:Mods:/roms/amiga/modules/,0

# Prevent auto-boot from HDDs
boot1=floppy
```

You can place .mod files in /roms/amiga/modules/ and load them inside ProTracker from the Disk Options → MODS: path.

### Amiga multi-disk games (ADF method)
Some Amiga games come on multiple floppy disks (for example, Lemmings or Desert Strike).  
You can run these directly in ArkOS using a custom .uae configuration file.

Example 2-disk setup (Lemmings)
```ini
# Lemmings.uae
kickstart=auto
floppy0=/roms/amiga/Lemmings_1.adf
floppy1=/roms/amiga/Lemmings_2.adf
nr_floppies=2
boot1=floppy
```

Example 3-disk setup (Desert Strike)
```ini
# DesertStrike.uae
kickstart=auto
floppy0=/roms/amiga/Desert_Strike_Disk1.adf
floppy1=/roms/amiga/Desert_Strike_Disk2.adf
floppy2=/roms/amiga/Desert_Strike_Disk3.adf
nr_floppies=3
boot1=floppy
```

Copy the .uae file into your /roms/amiga/ folder.  
If .uae files are visible in your game list, you can launch them directly from the Amiga menu; otherwise, load them through RetroArch → Load Content.

💡 Tip:  
_While this works fine, floppy loading is slow and can affect gameplay experience._
_For smoother performance and faster load times, consider using WHDLoad (.LHA) versions instead — see the next section for that guide._

### Amiga multi-disk games (LHA method)
You can download multidisk games here: https://www.whdownload.com/  
Keep them in their .LHA files and copy them to `/roms/amiga` folder.

## PC emulation (DOS engine)
You can copy your MS-DOS games or applications into the /roms/dos/ folder.  
Each program should have its own subfolder containing all required files — this keeps paths clean and prevents conflicts.

### FastTracker
[FastTracker II](https://www.vgmpf.com/Wiki/index.php/Fasttracker_II) is a classic DOS-based music tracker.  
You can run it under the built-in DOS engine (DOSBox core).  
I tested version 2.09, which works well for smaller modules, but playback with more than 8 channels may cause audio lag or granular artifacts due to CPU emulation limits.

If that happens, you can improve performance by:

Setting CPU Core to dynamic

Setting CPU Cycles to max (or around 30000–40000)

Increasing the Audio Buffer Size to 4096

These can be adjusted from the RetroArch Quick Menu → Options, or through a custom .conf file for DOSBox.

## Useful commands
### Take a screenshot
```shell
sudo ffmpeg -f kmsgrab -i - -frames:v 1 -vf "hwdownload,format=bgr0" screenshot.png
```
### Copy file from handheld device
For shell commans uder Windows use for example Git Bash console (MINGW64)
```shell
scp ark@<IP_ADDRESS>:/home/ark/screenshot.png ~/Desktop/
```

## Portmaster
### Overview
PortMaster allows installing and managing standalone ports (games/apps) on ArkOS, including titles like Quake II. Some ArkOS builds already include PortMaster files but do not show it in the user interface by default. This section explains how to enable and update PortMaster directly from your console.

### Prerequisites
* ArkOS installed and updated
* Wi-Fi connection configured on the console
* SSH access optional but useful (username: ark)
* SD card with /roms/ports/ directory

### Enabling PortMaster in the Ports Menu
Even if PortMaster files are present in /roms/ports/PortMaster/, it will not show in the console UI unless a launcher script exists in /roms/ports/.

1. Check if PortMaster files exist in "/roms/ports/PortMaster/"

2. Create the launcher script: Using SSH or console terminal:

```cmd
cd /roms/ports


cat << 'EOF' > portmaster.sh
#!/bin/sh
cd /roms/ports/PortMaster
./PortMaster.sh
EOF

chmod +x portmaster.sh
```

3. Restart EmulationStation or reboot the console: `sudo systemctl restart emulationstation`

Now, PortMaster appears under the "PORTS" section in the ArkOS menu.

### Updating PortMaster
* Launch PortMaster from the Ports menu.
* If prompted with “Update available”, select Yes.
* Wait for the update to complete (requires stable Wi-Fi).
* After updating, PortMaster restarts with the latest features and port list.

