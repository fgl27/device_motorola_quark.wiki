# Below are some of the helps and or workarounds for the most occurring problems for Quark.


* [GPS / Radio](https://github.com/fgl27/device_motorola_quark/wiki/Help-page#gps--radio)
* [Random Power off or reboots?](https://github.com/fgl27/device_motorola_quark/wiki/Help-page#random-power-off-or-reboots)

#

## GPS / Radio:
Changing/Updating the ROM may cause GPS lock problem, this also help in situations that the device after a boot up doesn't have a radio or show a missing SIM card.

**option 1) For GPS only problem** Install [GPS Status & Toolbox](https://play.google.com/store/apps/details?id=com.eclipsim.gpsstatus2), open the app, slide the left option and open "Manage A-GPS state" click in **Reset**, after repete the process and now click in **Download**, close the app after receive the OK, wait a few seconds and try a gps lock using the same app, if that doesn't help try again after a reboot, if that doesn't help go to **option 2** below

**option 2) For GPS and others Radio problem** If the above doesn't help you can try to erase all the radio status
Erase the radio status also applies to the case you have No SIM Card or no Cell Signal level in status bar.
To erase the radio status is very simple just flash this zip [Clean_modem_status.zip](https://www.androidfilehost.com/?fid=24531035584725320) via TWRP no wipe is need, is also recommended to try **option 1** after this if you flashed because of a GPS problem.

If after flashing the cleaner you find any problem related to lost of signal, re-try the flash of "Clean_modem_status.zip", if the problem persist, flash latest radio.img version via fastboot (aka "via bootloader")

`mfastboot flash radio radio.img`

find the radio.img inside the stock ROM xml.zip, [some xml.zip and fastboot for windows can be found here (click here)](https://www.androidfilehost.com/?w=files&flid=39558)

## Random Power off or reboots?
To identify if the device random reboot or simply power it self off there is two ways.

**1)** If after the device goes black you can't power it up again without plunging the charger, then is because the battery is dead, even if yours battery had good % left before it shutdown yours battery is probably damage doesn't matter if the device/battery is new a battery can go bad simply by charging the device wrong, a wrong way to do it is let the device constantly go bellow 20% if charge as low you let it get worse yours battery will be over time.

**2)** Check the boot reason prop "ro.boot.bootreason" if it is like the example bellow set to **power_key_press** the device didn't reboot it sled power off.

`[ro.boot.bootreason]: [power_key_press]`

**Check the prop using :**
Kernel Audiutor app > logs section > search in a log > mark getprop > search key word "reason".

If the Random power off are related to battery, BCL can help mitigate the problem. 

**BCL can be controlled via BHB27 kernel adiutor Power and battery section.**
Lowering the BCL Max frequency or Making the number of hot unplugged core higher will help to mitigate the CPU power.
But if the problem persist is necessary to change the BCL low and high voltage threshold to higher values to make BCL to start sooner, the recommendation is to set they to 3700mV (Low) and 4000mV(High) and if the problem is resolved after that, the device stops randomly power it self off, lower the values 100mv it until you find a perfect value, or if the problem persist make the values 100mV higher.

Is also recommended to set the battery "Automatic power saver" from default 15% to a higher value, with is today max at 25%

If the device did just reboot just share a log as recommended on the bottom of this help.
