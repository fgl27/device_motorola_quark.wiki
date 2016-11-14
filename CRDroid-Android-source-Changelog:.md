
============================================================
  CRDroid Android source and Quark Changelog:
============================================================

====================
     11-14-2016
====================

**Device specific Changes of 11-14-2016 Start:**

 Kernel_quark/
3a17348 qcacld-2.0: Remove wlan firmware and driver debug logging as per Moto stock driver Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
8805680 wcnss: Avoid user buffer overloading for write cal data compare size of allocated cal data buffer from heap and count bytes provided to write by user to avoid heap overflow for write cal data.
831cdc9 wlan: fix buffer overflow in linkspeed ioctl In linkspeed ioctl handler, mac address array is allocated a size of MAC_ADDRESS_STR_LEN, which is 18 bytes taking account of null terminator '\0'. But in code, a null terminator is being manually added at index MAC_ADDRESS_STR_LEN. This would overflow the buffer and hence null terminator should be added at MAC_ADDRESS_STR_LEN -1.
f46cfeb qcacld-2.0: Resolve buffer overflow issue while processing GET_CFG IOCTL There is a possibility of buffer overflow while processing GET_CFG IOCTL to retrieve ini parameters from a global array, because of invalid if condition. Resolve buffer overflow issue by correcting if condition.
61494e4 Defconfig dis Metallica finger print sensor device doesnot have the hard

**Device specific Changes of 11-14-2016 End**

   * CRDroid Android changes of 11-14-2016:

 frameworks/base/
ea3a60f SettingsProvider: allow ambient display/doze mode to be overlayed

 hardware/qcom/media/
c69ed02 media: Correct symlink for msm8084

 hardware/qcom/media-caf/apq8084/
84d4fa5 mm-video: vidc: Disable test modules
1e8cf83 mm-video-v4l2: vidc: fix matching of extension strings
1314de6 mm-video: vidc: Advertise the correct max supported level

 packages/apps/Settings/
796caff Revert "Add CPU & RAM info."
2f98d04 Settings: display: Clean up expanded desktop

 packages/apps/crDroidSettings/
bb2704f Merge pull request #10 from beroid/7.1
54389c3 crDroid: Update RU translations

 vendor/cm/
ddb0200 Enable Root app only as default
71499ff Add Moto MAXX/Turbo Droid Turbo (quark) maintaner
afd750c crdroid: Correct links to lg g2 and lg g3
1ec71b6 crdroid: Add README with links

   * CRDroid Android changes of 11-14-2016 End**

====================
     11-13-2016
====================

**Device specific Changes of 11-13-2016 Start:**

 Kernel_quark/
d66bcd7 power:qpnp-charger: extended charge time from 30s to 100s when battery status is near to full
8991826 mmc: do not build tests
970f015 ARM: dts: msm: disable support of 50MHz for i2c for apq8084
74b4d25 ARM: dts: msm: Disable U1U2 low power mode on 8084
88d81b3 ext4: fix potential use after free in __ext4_journal_stop
72b7e90 block: fix use-after-free in sys_ioprio_get()
98f27c0 perf: Fix race in swevent hash
bf51681 cpufreq: stats: Don't update cpufreq_stats_table if it's NULL
a9d7f65 cpufreq: stats: Print error messages if table initialization fails
13d366e timer: make deferrable cpu unbound timers really not bound to a cpu
363885e proc: stat: fix idle time jump
4c527fe Revert "Revert "nohz: Fix idle ticks in cpu summary line of /proc/stat""
9504b7c tick: don't update idle time if cpu offline
3b8935e ipv6: addrconf: validate new MTU before applying it
57d0ec3 net: tcp: Scale the TCP backlog queue to absorb packet bursts
e0e797b ipv4: Don't do expensive useless work during inetdev destroy.
4cee4eb msm: perf: fix potential memory errors
f6bf7ff sdcardfs: Added top to sdcardfs_inode_info
f9c482c sdcardfs: Fix locking
a43aadf sdcardfs: Check for other cases on path lookup
e39a718 sdcardfs: override umask on mkdir and create
78d8f1d sdcardfs: fix external storage exporting incorrect uid
815973e sdcardfs: Flag files as non-mappable
b9b2020 sdcardfs: Remove stale dentries when reusing an inode.
e76b52e mm-video: venc: Correct a typo in variable name depeds on below fix in media https://github.com/bhb27/android_hardware_qcom_media/commit/d2c1e24b65f0b53e4714d1ff7c3a6c692fcbe6d5

**Device specific Changes of 11-13-2016 End**

   * CRDroid Android changes of 11-13-2016:

 build/
092821f Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1
c84c6b6 core: Remove more color leftovers
7a6a13b core: Remove color leftover

 frameworks/base/
82e50da Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
b897f65 base: Add permissions for default apps
72d4dcf Add back button to navbar tuner
2afe0b5 base: Switch PolicyControl to WindowManagerPolicyControl
291ea44 Add transparency porn [1/2]
a09664b Rename the backup file to base file when backup exists.
0c89b1c Check if anyone could possibly provide service.
6674c43 fixed applyConfigurationToResourcesLocked WeakReference is null
a5c1ca1 Fix static analyzer warnings.
34e5aae fixed the watchdog due to the dead lock

 frameworks/native/
f404a5d binder: protected against null Parcelable
e608ee6 Rely on the platform -std default.
6049712 Remove unused include.
8019c2d binder: use sysconf(_SC_PAGESIZE) to get pagesize
5de9ee3 Split increments to silence a compiler warning.
06d7df7 Switch GLES wrappers over to using Clang (and fix inline assembly).
a9f989d Atrace: Fix Buffer Overflow when checking kernel function
805616a Input: improve touch response slightly

 frameworks/opt/net/wifi/
a5190f3 WifiQualifiedNetworkSelector: turn down the logspam

 hardware/qcom/display-caf/apq8084/
5b0eb0f gralloc: Handle RAW_OPAQUE formats similar to blob
ab928d0 hwc: Start with ROI set to destination
73b7937 qservice: Allow camera server to call into HWC
558151a Fix duplicate copy file rules
bed7f10 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-display into cm-14.1-caf-8084
eca54e1 Revert "hwc: Fix compile errors after display-frameworks removal"
49d11fd Revert "gralloc: Add a switch to use 16 byte pixel alignment"

 hardware/qcom/media-caf/apq8084/
58277d2  mm-video: venc: Correct a typo in variable name
e0fb3f3 mm-video-v4l2: vdec: allocate secure buffer as native_handle
73411b9 omx_venc: Handle output buffer parameter in secure mode
6d25db7 libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type
350a283 mm-video-v4l2: venc: update metadata-type used for HAL1 based recording
42accbd DO NOT MERGE mm-video-v4l2: venc: add checks before  accessing heap pointers
8c08710 DO NOT MERGE Fix wrong nAllocLen
0255938 mm-video-v4l2: venc: Avoid processing ETBs/FTBs in invalid states
24beae3 mm-video-v4l2: vdec: Avoid processing ETBs/FTBs in invalid states
c3c6951 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-media into cm-14.1-caf-8084

 packages/apps/CMParts/
cfc95d3 Revert "CMParts: applications: Add Expanded Desktop settings"

 packages/apps/Messaging/
03b3372 Replace orange with pixel blue

 packages/apps/OmniSwitch/
739dcd3 OmniSwitch: launcher: change from translucent to transparent bars
b7266f5 OmniSwitch: use gradient backgrounds
6489f0d OmniSwitch: time for a fresh look

 packages/apps/Settings/
da8ebb1 Fix advanced reboot default value
af4ff89 Update switchbar for expanded desktop

 packages/apps/crDroidSettings/
a4a1eac Bring back expanded desktop settings
ffe7e65 Add transparency porn [2/2]

 system/core/
f422f00 init: Fix possible open file pointer

 vendor/cm/
234ba86 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1
3681177 qcom_target: Restore original AOSP hardware/qcom/media pathmap
aa92150 config: Add missing \ in bootanimation pick
7cadb46 overlay: Reduce brightness level while doze
cc63849 overlay: Update default wallpaper
afa401d crdroid v1.2
a44d74e Doze: add doze overlays

   * CRDroid Android changes of 11-13-2016 End**

====================
     11-12-2016
====================

**Device specific Changes of 11-12-2016 Start:**

 Device_quark/
5b00074 Quark: Add more mem to dalvik.vm and fix rcs_config path
b11839c Quark: Volte remove untested services for now
4884fd1 Quark: add loging to .sh to make shore they are running just in case things stop running I can check via logcat I Can check via dmesg but I wanna the .sh to tell me it run Change-Id: I530d4c099d10c74a311ee58b422e20e5a5b0146f Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
356bc8a Quark: correct start of volte services and improve init.sh
60d018c Merge branch 'CR-N' of git+ssh://github.com/bhb27/device_motorola_quark into CR-N_volte2
1484287 Quark: update init rom
27f1dea Quark: init add radio and cid for xt1225 and xt1250 this prevents wrong setting, some devices don't have sku set
fa8da8c Quark: patch some SU deniel

 Vendor_quark/
a4d2e69 Quark: update iSu latest v 1.5 with selinux patch
0c65ee7 Quark: move supolicy to etc/sp rename it to prevent security fails set 444 in device tree to make shore is all "hide"

**Device specific Changes of 11-12-2016 End**

   * CRDroid Android changes of 11-12-2016:

 external/fsck_msdos/
674d58f fsck_msdos: Don't use Snapdragon LLVM

 frameworks/base/
8a059b0 Handle onOptionsItemSelected for TunerActivity
da1e768 base: Clean up systemUI tuner
c24a463 Fix NPE with action bar

 hardware/qcom/media/
88d7385 media: Undo damage to pathmapping
3f66f09 mm-video: vidc: Remove hardcoding of BufCountActual
2a513bd mm-video: venc: update color format in port-def
29d5565 mm-video: venc: Use correct flag for buffer index selection
bd9d609 mm-video: venc: update allocation-size check for meta-buffer

 packages/services/Telecomm/
1d532d3 Telecomm: Forward port phone_type switch support

 system/core/
422f671 healthd: dock battery
deda0d8 healthd: Detect power supply type for all charger devices
dde613d Revert "healthd: dock battery"

 vendor/cm/
660c16e Revert "crdroid: Add back CM setup wizard"
410f5ce crdroid: Bring in google assistant
09c6a3f crdroid: Add back CM setup wizard

   * CRDroid Android changes of 11-12-2016 End**

====================
     11-14-2016
====================

**Device specific Changes of 11-14-2016 Start:**

 Kernel_quark/
3a17348 qcacld-2.0: Remove wlan firmware and driver debug logging as per Moto stock driver Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
8805680 wcnss: Avoid user buffer overloading for write cal data compare size of allocated cal data buffer from heap and count bytes provided to write by user to avoid heap overflow for write cal data.
831cdc9 wlan: fix buffer overflow in linkspeed ioctl In linkspeed ioctl handler, mac address array is allocated a size of MAC_ADDRESS_STR_LEN, which is 18 bytes taking account of null terminator '\0'. But in code, a null terminator is being manually added at index MAC_ADDRESS_STR_LEN. This would overflow the buffer and hence null terminator should be added at MAC_ADDRESS_STR_LEN -1.
f46cfeb qcacld-2.0: Resolve buffer overflow issue while processing GET_CFG IOCTL There is a possibility of buffer overflow while processing GET_CFG IOCTL to retrieve ini parameters from a global array, because of invalid if condition. Resolve buffer overflow issue by correcting if condition.
61494e4 Defconfig dis Metallica finger print sensor device doesnot have the hard

**Device specific Changes of 11-14-2016 End**

***

   * CRDroid Android changes of 11-14-2016:

 frameworks/base/
ea3a60f SettingsProvider: allow ambient display/doze mode to be overlayed

 hardware/qcom/media/
c69ed02 media: Correct symlink for msm8084

 hardware/qcom/media-caf/apq8084/
84d4fa5 mm-video: vidc: Disable test modules
1e8cf83 mm-video-v4l2: vidc: fix matching of extension strings
1314de6 mm-video: vidc: Advertise the correct max supported level

 packages/apps/Settings/
796caff Revert "Add CPU & RAM info."
2f98d04 Settings: display: Clean up expanded desktop

 packages/apps/crDroidSettings/
bb2704f Merge pull request #10 from beroid/7.1
54389c3 crDroid: Update RU translations

 vendor/cm/
ddb0200 Enable Root app only as default
71499ff Add Moto MAXX/Turbo Droid Turbo (quark) maintaner
afd750c crdroid: Correct links to lg g2 and lg g3
1ec71b6 crdroid: Add README with links

   * CRDroid Android changes of 11-14-2016 End**

***

====================
     11-13-2016
====================

**Device specific Changes of 11-13-2016 Start:**

 Kernel_quark/
d66bcd7 power:qpnp-charger: extended charge time from 30s to 100s when battery status is near to full
8991826 mmc: do not build tests
970f015 ARM: dts: msm: disable support of 50MHz for i2c for apq8084
74b4d25 ARM: dts: msm: Disable U1U2 low power mode on 8084
88d81b3 ext4: fix potential use after free in __ext4_journal_stop
72b7e90 block: fix use-after-free in sys_ioprio_get()
98f27c0 perf: Fix race in swevent hash
bf51681 cpufreq: stats: Don't update cpufreq_stats_table if it's NULL
a9d7f65 cpufreq: stats: Print error messages if table initialization fails
13d366e timer: make deferrable cpu unbound timers really not bound to a cpu
363885e proc: stat: fix idle time jump
4c527fe Revert "Revert "nohz: Fix idle ticks in cpu summary line of /proc/stat""
9504b7c tick: don't update idle time if cpu offline
3b8935e ipv6: addrconf: validate new MTU before applying it
57d0ec3 net: tcp: Scale the TCP backlog queue to absorb packet bursts
e0e797b ipv4: Don't do expensive useless work during inetdev destroy.
4cee4eb msm: perf: fix potential memory errors
f6bf7ff sdcardfs: Added top to sdcardfs_inode_info
f9c482c sdcardfs: Fix locking
a43aadf sdcardfs: Check for other cases on path lookup
e39a718 sdcardfs: override umask on mkdir and create
78d8f1d sdcardfs: fix external storage exporting incorrect uid
815973e sdcardfs: Flag files as non-mappable
b9b2020 sdcardfs: Remove stale dentries when reusing an inode.
e76b52e mm-video: venc: Correct a typo in variable name depeds on below fix in media https://github.com/bhb27/android_hardware_qcom_media/commit/d2c1e24b65f0b53e4714d1ff7c3a6c692fcbe6d5

**Device specific Changes of 11-13-2016 End**

***

   * CRDroid Android changes of 11-13-2016:

 build/
092821f Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1
c84c6b6 core: Remove more color leftovers
7a6a13b core: Remove color leftover

 frameworks/base/
82e50da Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
b897f65 base: Add permissions for default apps
72d4dcf Add back button to navbar tuner
2afe0b5 base: Switch PolicyControl to WindowManagerPolicyControl
291ea44 Add transparency porn [1/2]

 frameworks/opt/net/wifi/
a5190f3 WifiQualifiedNetworkSelector: turn down the logspam

 hardware/qcom/display-caf/apq8084/
5b0eb0f gralloc: Handle RAW_OPAQUE formats similar to blob
ab928d0 hwc: Start with ROI set to destination
73b7937 qservice: Allow camera server to call into HWC
558151a Fix duplicate copy file rules
bed7f10 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-display into cm-14.1-caf-8084
eca54e1 Revert "hwc: Fix compile errors after display-frameworks removal"
49d11fd Revert "gralloc: Add a switch to use 16 byte pixel alignment"

 hardware/qcom/media-caf/apq8084/
58277d2  mm-video: venc: Correct a typo in variable name
e0fb3f3 mm-video-v4l2: vdec: allocate secure buffer as native_handle
73411b9 omx_venc: Handle output buffer parameter in secure mode
6d25db7 libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type
350a283 mm-video-v4l2: venc: update metadata-type used for HAL1 based recording
42accbd DO NOT MERGE mm-video-v4l2: venc: add checks before  accessing heap pointers
8c08710 DO NOT MERGE Fix wrong nAllocLen
0255938 mm-video-v4l2: venc: Avoid processing ETBs/FTBs in invalid states
24beae3 mm-video-v4l2: vdec: Avoid processing ETBs/FTBs in invalid states
c3c6951 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-media into cm-14.1-caf-8084

 packages/apps/CMParts/
cfc95d3 Revert "CMParts: applications: Add Expanded Desktop settings"

 packages/apps/Messaging/
03b3372 Replace orange with pixel blue

 packages/apps/OmniSwitch/
739dcd3 OmniSwitch: launcher: change from translucent to transparent bars
b7266f5 OmniSwitch: use gradient backgrounds
6489f0d OmniSwitch: time for a fresh look

 packages/apps/Settings/
da8ebb1 Fix advanced reboot default value
af4ff89 Update switchbar for expanded desktop

 packages/apps/crDroidSettings/
a4a1eac Bring back expanded desktop settings
ffe7e65 Add transparency porn [2/2]

 system/core/
f422f00 init: Fix possible open file pointer

 vendor/cm/
234ba86 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1
3681177 qcom_target: Restore original AOSP hardware/qcom/media pathmap
aa92150 config: Add missing \ in bootanimation pick
7cadb46 overlay: Reduce brightness level while doze
cc63849 overlay: Update default wallpaper
afa401d crdroid v1.2
a44d74e Doze: add doze overlays

   * CRDroid Android changes of 11-13-2016 End**

***

====================
     11-12-2016
====================

**Device specific Changes of 11-12-2016 Start:**

 Device_quark/
5b00074 Quark: Add more mem to dalvik.vm and fix rcs_config path
b11839c Quark: Volte remove untested services for now
4884fd1 Quark: add loging to .sh to make shore they are running just in case things stop running I can check via logcat I Can check via dmesg but I wanna the .sh to tell me it run Change-Id: I530d4c099d10c74a311ee58b422e20e5a5b0146f Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
356bc8a Quark: correct start of volte services and improve init.sh
60d018c Merge branch 'CR-N' of git+ssh://github.com/bhb27/device_motorola_quark into CR-N_volte2
1484287 Quark: update init rom
27f1dea Quark: init add radio and cid for xt1225 and xt1250 this prevents wrong setting, some devices don't have sku set
fa8da8c Quark: patch some SU deniel

 Vendor_quark/
a4d2e69 Quark: update iSu latest v 1.5 with selinux patch
0c65ee7 Quark: move supolicy to etc/sp rename it to prevent security fails set 444 in device tree to make shore is all "hide"

**Device specific Changes of 11-12-2016 End**

***

   * CRDroid Android changes of 11-12-2016:

 external/fsck_msdos/
674d58f fsck_msdos: Don't use Snapdragon LLVM

 frameworks/base/
a09664b Rename the backup file to base file when backup exists.
0c89b1c Check if anyone could possibly provide service.
6674c43 fixed applyConfigurationToResourcesLocked WeakReference is null
a5c1ca1 Fix static analyzer warnings.
34e5aae fixed the watchdog due to the dead lock
8a059b0 Handle onOptionsItemSelected for TunerActivity
da1e768 base: Clean up systemUI tuner
c24a463 Fix NPE with action bar

 frameworks/native/
f404a5d binder: protected against null Parcelable
e608ee6 Rely on the platform -std default.
6049712 Remove unused include.
8019c2d binder: use sysconf(_SC_PAGESIZE) to get pagesize
5de9ee3 Split increments to silence a compiler warning.
06d7df7 Switch GLES wrappers over to using Clang (and fix inline assembly).
a9f989d Atrace: Fix Buffer Overflow when checking kernel function
805616a Input: improve touch response slightly

 hardware/qcom/media/
88d7385 media: Undo damage to pathmapping
3f66f09 mm-video: vidc: Remove hardcoding of BufCountActual
2a513bd mm-video: venc: update color format in port-def
29d5565 mm-video: venc: Use correct flag for buffer index selection
bd9d609 mm-video: venc: update allocation-size check for meta-buffer

 packages/services/Telecomm/
1d532d3 Telecomm: Forward port phone_type switch support

 system/core/
422f671 healthd: dock battery
deda0d8 healthd: Detect power supply type for all charger devices
dde613d Revert "healthd: dock battery"

 vendor/cm/
660c16e Revert "crdroid: Add back CM setup wizard"
410f5ce crdroid: Bring in google assistant
09c6a3f crdroid: Add back CM setup wizard

   * CRDroid Android changes of 11-12-2016 End**

***

====================
11-14-2016
====================

**Device specific Changes of 11-14-2016 Start:**

Kernel_quark/
3a17348 qcacld-2.0: Remove wlan firmware and driver debug logging as per Moto stock driver Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
8805680 wcnss: Avoid user buffer overloading for write cal data compare size of allocated cal data buffer from heap and count bytes provided to write by user to avoid heap overflow for write cal data.
831cdc9 wlan: fix buffer overflow in linkspeed ioctl In linkspeed ioctl handler, mac address array is allocated a size of MAC_ADDRESS_STR_LEN, which is 18 bytes taking account of null terminator '\0'. But in code, a null terminator is being manually added at index MAC_ADDRESS_STR_LEN. This would overflow the buffer and hence null terminator should be added at MAC_ADDRESS_STR_LEN -1.
f46cfeb qcacld-2.0: Resolve buffer overflow issue while processing GET_CFG IOCTL There is a possibility of buffer overflow while processing GET_CFG IOCTL to retrieve ini parameters from a global array, because of invalid if condition. Resolve buffer overflow issue by correcting if condition.
61494e4 Defconfig dis Metallica finger print sensor device doesnot have the hard

**Device specific Changes of 11-14-2016 End**

***

**CRDroid Android changes of 11-14-2016:**

frameworks/base/
ea3a60f SettingsProvider: allow ambient display/doze mode to be overlayed

hardware/qcom/media/
c69ed02 media: Correct symlink for msm8084

hardware/qcom/media-caf/apq8084/
84d4fa5 mm-video: vidc: Disable test modules
1e8cf83 mm-video-v4l2: vidc: fix matching of extension strings
1314de6 mm-video: vidc: Advertise the correct max supported level

packages/apps/Settings/
796caff Revert "Add CPU & RAM info."
2f98d04 Settings: display: Clean up expanded desktop

packages/apps/crDroidSettings/
bb2704f Merge pull request #10 from beroid/7.1
54389c3 crDroid: Update RU translations

vendor/cm/
ddb0200 Enable Root app only as default
71499ff Add Moto MAXX/Turbo Droid Turbo (quark) maintaner
afd750c crdroid: Correct links to lg g2 and lg g3
1ec71b6 crdroid: Add README with links

**CRDroid Android changes of 11-14-2016 End**

***

====================
11-13-2016
====================

**Device specific Changes of 11-13-2016 Start:**

Kernel_quark/
d66bcd7 power:qpnp-charger: extended charge time from 30s to 100s when battery status is near to full
8991826 mmc: do not build tests
970f015 ARM: dts: msm: disable support of 50MHz for i2c for apq8084
74b4d25 ARM: dts: msm: Disable U1U2 low power mode on 8084
88d81b3 ext4: fix potential use after free in __ext4_journal_stop
72b7e90 block: fix use-after-free in sys_ioprio_get()
98f27c0 perf: Fix race in swevent hash
bf51681 cpufreq: stats: Don't update cpufreq_stats_table if it's NULL
a9d7f65 cpufreq: stats: Print error messages if table initialization fails
13d366e timer: make deferrable cpu unbound timers really not bound to a cpu
363885e proc: stat: fix idle time jump
4c527fe Revert "Revert "nohz: Fix idle ticks in cpu summary line of /proc/stat""
9504b7c tick: don't update idle time if cpu offline
3b8935e ipv6: addrconf: validate new MTU before applying it
57d0ec3 net: tcp: Scale the TCP backlog queue to absorb packet bursts
e0e797b ipv4: Don't do expensive useless work during inetdev destroy.
4cee4eb msm: perf: fix potential memory errors
f6bf7ff sdcardfs: Added top to sdcardfs_inode_info
f9c482c sdcardfs: Fix locking
a43aadf sdcardfs: Check for other cases on path lookup
e39a718 sdcardfs: override umask on mkdir and create
78d8f1d sdcardfs: fix external storage exporting incorrect uid
815973e sdcardfs: Flag files as non-mappable
b9b2020 sdcardfs: Remove stale dentries when reusing an inode.
e76b52e mm-video: venc: Correct a typo in variable name depeds on below fix in media https://github.com/bhb27/android_hardware_qcom_media/commit/d2c1e24b65f0b53e4714d1ff7c3a6c692fcbe6d5

**Device specific Changes of 11-13-2016 End**

***

**CRDroid Android changes of 11-13-2016:**

build/
092821f Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1
c84c6b6 core: Remove more color leftovers
7a6a13b core: Remove color leftover

frameworks/base/
82e50da Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
b897f65 base: Add permissions for default apps
72d4dcf Add back button to navbar tuner
2afe0b5 base: Switch PolicyControl to WindowManagerPolicyControl
291ea44 Add transparency porn [1/2]

frameworks/opt/net/wifi/
a5190f3 WifiQualifiedNetworkSelector: turn down the logspam

hardware/qcom/display-caf/apq8084/
5b0eb0f gralloc: Handle RAW_OPAQUE formats similar to blob
ab928d0 hwc: Start with ROI set to destination
73b7937 qservice: Allow camera server to call into HWC
558151a Fix duplicate copy file rules
bed7f10 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-display into cm-14.1-caf-8084
eca54e1 Revert "hwc: Fix compile errors after display-frameworks removal"
49d11fd Revert "gralloc: Add a switch to use 16 byte pixel alignment"

hardware/qcom/media-caf/apq8084/
58277d2  mm-video: venc: Correct a typo in variable name
e0fb3f3 mm-video-v4l2: vdec: allocate secure buffer as native_handle
73411b9 omx_venc: Handle output buffer parameter in secure mode
6d25db7 libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type
350a283 mm-video-v4l2: venc: update metadata-type used for HAL1 based recording
42accbd DO NOT MERGE mm-video-v4l2: venc: add checks before  accessing heap pointers
8c08710 DO NOT MERGE Fix wrong nAllocLen
0255938 mm-video-v4l2: venc: Avoid processing ETBs/FTBs in invalid states
24beae3 mm-video-v4l2: vdec: Avoid processing ETBs/FTBs in invalid states
c3c6951 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-media into cm-14.1-caf-8084

packages/apps/CMParts/
cfc95d3 Revert "CMParts: applications: Add Expanded Desktop settings"

packages/apps/Messaging/
03b3372 Replace orange with pixel blue

packages/apps/OmniSwitch/
739dcd3 OmniSwitch: launcher: change from translucent to transparent bars
b7266f5 OmniSwitch: use gradient backgrounds
6489f0d OmniSwitch: time for a fresh look

packages/apps/Settings/
da8ebb1 Fix advanced reboot default value
af4ff89 Update switchbar for expanded desktop

packages/apps/crDroidSettings/
a4a1eac Bring back expanded desktop settings
ffe7e65 Add transparency porn [2/2]

system/core/
f422f00 init: Fix possible open file pointer

vendor/cm/
234ba86 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1
3681177 qcom_target: Restore original AOSP hardware/qcom/media pathmap
aa92150 config: Add missing \ in bootanimation pick
7cadb46 overlay: Reduce brightness level while doze
cc63849 overlay: Update default wallpaper
afa401d crdroid v1.2
a44d74e Doze: add doze overlays

**CRDroid Android changes of 11-13-2016 End**

***
