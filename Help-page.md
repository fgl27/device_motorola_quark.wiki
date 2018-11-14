# Below are some of the helps and or workarounds for the most occurring problems for Quark.

## GPS / Radio:
Changing/Updating the ROM may cause GPS lock problem, this also help in situations that the device after a boot up doesn't have a radio or show a missing SIM card.

**option 1) For GPS only problem** Install [GPS Status & Toolbox](https://play.google.com/store/apps/details?id=com.eclipsim.gpsstatus2), open the app, slide the left option and open "Manage A-GPS state" click in **Reset**, after repete the process and now click in **Download**, close the app after receive the OK, wait a few seconds and try a gps lock using the same app, if that doesn't help try again after a reboot, if that doesn't help go to **option 2** below

**option 2) For GPS and others Radio problem** If the above doesn't help you can try to erase all the radio status
Erase the radio status also applies to the case you have No SIM Card or no Cell Signal level in status bar.
To erase the radio status is very simple just flash this zip [Clean_modem_status.zip](https://www.androidfilehost.com/?fid=24531035584725320) via TWRP no wipe is need, is also recommended to try **option 1** after this if you flashed because of a GPS problem.

If after flashing the cleaner you find any problem related to lost of signal, re-try the flash of "Clean_modem_status.zip", if the problem persist, flash latest radio.img version via fastboot (aka "via bootloader")

`mfastboot flash radio radio.img`

find the radio.img inside the stock ROM xml.zip, [some xml.zip and fastboot for windows can be found here (click here)](https://www.androidfilehost.com/?w=files&flid=39558)


