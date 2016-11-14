
============================================================
  CRDroid Android source and Quark Changelog:
============================================================

====================
11-14-2016
====================

**Device specific Changes of 11-14-2016 Start:**

Kernel_quark/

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
