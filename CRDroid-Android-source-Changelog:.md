
* ============================================================
*   CRDroid Android source and Quark Changelog:
* ============================================================

* ====================
*      11-14-2016
* ====================

*    * Device specific Changes of 11-14-2016 Start:

*      * Kernel_quark/
* * 3a17348 qcacld-2.0: Remove wlan firmware and driver debug logging as per Moto stock driver Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
* * 8805680 wcnss: Avoid user buffer overloading for write cal data compare size of allocated cal data buffer from heap and count bytes provided to write by user to avoid heap overflow for write cal data.
* * 831cdc9 wlan: fix buffer overflow in linkspeed ioctl In linkspeed ioctl handler, mac address array is allocated a size of MAC_ADDRESS_STR_LEN, which is 18 bytes taking account of null terminator '\0'. But in code, a null terminator is being manually added at index MAC_ADDRESS_STR_LEN. This would overflow the buffer and hence null terminator should be added at MAC_ADDRESS_STR_LEN -1.
* * f46cfeb qcacld-2.0: Resolve buffer overflow issue while processing GET_CFG IOCTL There is a possibility of buffer overflow while processing GET_CFG IOCTL to retrieve ini parameters from a global array, because of invalid if condition. Resolve buffer overflow issue by correcting if condition.
* * 61494e4 Defconfig dis Metallica finger print sensor device doesnot have the hard
* * d66bcd7 power:qpnp-charger: extended charge time from 30s to 100s when battery status is near to full
* * 8991826 mmc: do not build tests

*    * Device specific Changes of 11-14-2016 End

*    * CRDroid Android changes of 11-14-2016:

*      * frameworks/base/
* ea3a60f SettingsProvider: allow ambient display/doze mode to be overlayed

*      * hardware/qcom/media/
* c69ed02 media: Correct symlink for msm8084

*      * hardware/qcom/media-caf/apq8084/
* 84d4fa5 mm-video: vidc: Disable test modules
* 1e8cf83 mm-video-v4l2: vidc: fix matching of extension strings
* 1314de6 mm-video: vidc: Advertise the correct max supported level

*      * packages/apps/Settings/
* 796caff Revert "Add CPU & RAM info."
* 2f98d04 Settings: display: Clean up expanded desktop

*      * packages/apps/crDroidSettings/
* bb2704f Merge pull request #10 from beroid/7.1
* 54389c3 crDroid: Update RU translations

*      * vendor/cm/
* ddb0200 Enable Root app only as default
* 71499ff Add Moto MAXX/Turbo Droid Turbo (quark) maintaner
* afd750c crdroid: Correct links to lg g2 and lg g3
* 1ec71b6 crdroid: Add README with links

*    * CRDroid Android changes of 11-14-2016 END

* ====================
*      11-13-2016
* ====================