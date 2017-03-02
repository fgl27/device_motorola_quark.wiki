![logo](https://dl.dropboxusercontent.com/u/281742759/rr/1.jpg)


This are the changes made to the ROM during 2015
All the changes made by RR can be seen on 
#[RR changelog](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)

#[The Marshmallow changelog included all most all the changes made for quark on Lollipop RR, click here to see it all](https://github.com/bhb27/android_device_motorola_quark/wiki/Changelog-L)
some are:
* Add Notification Led (ported from NX)
* "Dark mode" enable the lowest brightness level supported. I really like this feature, long time wanna to implemented...
* Low Brightness at boot (boot logo and boot animation), using now 1/4 of max value, the device uses max Brightness possible at boot really necessary, as this generates a lot of heat and power draw.* improve led blink on and off default time (1 on 9 off)in seconds.
* Add Motorola apps play store props and permissions (the user now can install almost all moto app from paly)
* Media_profiles Fix Slow motion on Moto camera
* and many many more fix, improves and features...

===================
Marshmallow Quark RR changelog
===================

Mar-02-2017 (OTA)
====================
* Improves to kernel and kernel modules, latest Linux version and kernel bugs fixed
Add one wifi change that improves ping, change one line one value ini WCNSS_qcom_cfg init, if the users fell that need to use the file that has be passed on XDA fell free, just don't report bugs about it
* Speaker audio mono fix
* [XDA Post](https://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page419#post71255842)

Jan-24-2017
====================
* General improves, fix's and optimizations.
* Complete list of updates and bugs fix check below Source changelog
* Latest RR and CM bugs fix and improves + kernel individual changes in [Resurrection Remix OS - Marshmallow source and Quark Changelog](https://github.com/bhb27/scripts/blob/master/etc/changelogs/Changelog_RR_M.md)
* [XDA Post](https://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page415#post70704082)

Jan-17-2017
====================
* General improves, fix's and optimizations.
* Complete list of updates and bugs fix check below Source changelog
* Latest RR and CM bugs fix and improves + kernel individual changes in [Resurrection Remix OS - Marshmallow source and Quark Changelog](https://github.com/bhb27/scripts/blob/master/etc/changelogs/Changelog_RR_M.md)
* [XDA Post](https://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page411#post70597408)

====================
Dec-06-2016
====================
* General Bug fix and improves, update blobs from latest Moto stock ROM
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's check those in [Resurrection Remix OS - Marshmallow source and Quark Changelog](https://github.com/bhb27/scripts/blob/master/etc/changelogs/Changelog_RR_M.md)
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page403#post69959796)

====================
Nov-22-2016
====================
* Gestures Add Warning in Ambient display title when it is disabled, prevent misuse and wrong bug reports of the featuring
* init use radio and cid to prevent wrong device config
* Improve image quality
* Disable flac audio improves also disable in kernel side
* Add f2fs support for cache
* Update Display ad media Libs
* Included latest version of TurboToast, iSu and Kernel adiutor
* General updates check [Resurrection Remix OS - Marshmallow source and Quark Changelog](https://github.com/bhb27/scripts/blob/master/etc/changelogs/Changelog_RR_M.md)
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* RR is not update they changelog anymore so I made one with latest 60 days source changes [Resurrection Remix OS - Marshmallow source and Quark Changelog](https://github.com/bhb27/scripts/blob/master/etc/changelogs/Changelog_RR_M.md)
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page396#post69742798)

====================
Nov-03-2016
====================
* Included latest version of TurboToast, iSu and Kernel adiutor
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page387#post69444243)

====================
Oct-25-2016
====================
* Linux update 3.10.104
* Add latest Kernel Security patch
* Fix camera start problem when Temporal Noise Reduction is enable in Moto camera hidden settings 
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page373#post69303228)

====================
Oct-20-2016
====================
* Included the latest Version of BHB27 [Kernel Adiutor 0.9.9.4.+29](https://github.com/bhb27/KA27/wiki/Changelog)
* Included the latest Version of iSu [iSu 1.3](https://github.com/bhb27/isu/wiki/Changelog)
* Improve the support for deactivate SU, to better support none ROOT apps.
* Included CM_Action Fix to Wave gesture that fix proximity sensor random freeze
* Update Power profiles, add correct battery status for Radio, Wifi, camera, video and audio playback (lets see if this helps with the wrong battery consumption display to some system status)
* Enable Audio compress offload features (Reduce CPU load in audio playback)
* Add Flac support to Audio compress offload
* Enable Audio Gain control (Kernel Adiutor Sound)
* Enable bootanimation optimization (Reduce CPU load to display bootanimation)
* Included the latest android version + latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page366#post69224608)

====================
Oct-06-2016
====================
* [Official iSu integration and released](https://www.androidfilehost.com/?w=files&flid=120360)
* Included the latest Version of BHB27 [Kernel Adiutor 0.9.9.4.+27](https://github.com/bhb27/KA27/wiki/Changelog)
* Fix safetynet verification of course without ROOT
* [Official iSu integration and released](https://www.androidfilehost.com/?w=files&flid=120360)
* General Improves.
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page350#post69008260)

====================
Sep-29-2016
====================
* Included the latest Version of BHB27 [Kernel Adiutor 0.9.9.4.+25](https://github.com/bhb27/KA27/wiki/Changelog)
* Update Audio files to included extra VoLTE and BLUETOOTH values
* Update VZW overlays
* General updates and improves
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page345#post68913400)

====================
Sep-22-2016
====================
* Included the latest Version of BHB27 [Kernel Adiutor 0.9.9.4.+24](https://github.com/bhb27/KA27/wiki/Changelog)
* Included all the changes of [ResurrectionRemix - v5.7.4]
(https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Fix reported bugs of XT1254 (those I can test of course)
* General init improves
* Up turbo toast to the latest version.
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page339#post68813567)

===================
Sep-15-2016
====================
* Kernel Linux update 3.10.103 + security patches
* Reset some VoLTE related flags
* General improves
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page330#post68700887)

===================
Sep-12-2016
====================
* Included the latest Version of BHB27 [Kernel Adiutor 0.9.9.4.+22](https://github.com/bhb27/KA27/wiki/Changelog)
* Update VZW dependency (app, libs and frameworks) from Nexus 6 latest Stock.
* Disable RR update app and Status app unused on my build
* Add "clean_devices" script - It cleans off VZW config/app/etc of none VZW devices (A lot was add and is not need to XT1225/XT1250 user or none Verizon users)
* Init.build.prop Update fingerprint and VZW VoLTE related, Add more logs flags to better understand way VoLTE is not working
* Enable Hotspot 2.0/Passpoint
* General improves
* Included the latest android version, + latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page324#post68657459)

===================
Sep-5-2016
====================
* Included the latest Version of BHB27 [Kernel Adiutor 0.9.9.4.+21](https://github.com/bhb27/KA27/wiki/Changelog)
* Fix Wake Gesture, it individual option can now works without S2W be enable. Thanks for flar2 for point the difference between N6 and Maxx
* Update Google contacts to the latest version (Test with gapps open.pico from June yes June no problem if users have problem try a old version of open, open is know for pushing experimental gapps to the latest version)
* Re add Calendar.apk
* Add missing Libs.
* Update VZW dependency app and frameworks.
* Add all VZW dependency (app, libs and frameworks) from Nexus 6 (this may not bring any change but I wanna leave they in the ROM, as this is the better option for AOSP VZW files that we have, as CM ROM is a AOSP ROM this may bring good results, VZW user report any changes...)
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page313#post68546654)

===================
Sep-1-2016
====================
* Not including some app all are unneeded, Calendar doesn't work the rest is wallpaper related (Galaxy4, HoloSpiralWallpaper, MagicSmokeWallpapers, NoiseField, PhaseBeam, PhotoTable, PhotoPhase, Calendar, BasicDreams) If any one need some of this let me know on the thread.
* Replace AOSP Contacts app by Google one, the AOSP is not as good as Google and some time can cause problem...
* General performance improves of apps.
* Enable one more layer of compression to the ROM .zip making it around 270MB (this add 20 to 25 seconds to the install process of the ROM .zip not a big deal, the storage gods prefer smaller files :) )
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page308#post68478183)

===================
Ago-25-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+20
* Enable Proximity Check On Wake
* Disable auto power mode
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page302#post68361844)

===================
Ago-18-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+19
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page295#post68248394)


===================
Ago-11-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+17
* Included all the changes of [ResurrectionRemix - v5.7.3]
(https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Optimized PNG of build apps (improves app load and the ROM is 5% small)
* Included missing stock libs
* Included the latest CM13.0 and RR Marshmallow Improves and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page289#post68140608)

===================
Ago-05-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+16
* Included Turbo toast app Mod to ResurrectionRemix (this doesnot need run as Root as long the ROM uses a version of my kernel, BHB27-Kernel or CM-13.0 Mod by BHB27)
*  Fix auto brightness lower values was too low
* Set sync_threshold as per stock 1728Mhz
* Included all the changes of [ResurrectionRemix - v5.7.2]
(https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Included the latest Marshmallow android version + CM13.0 and RR Marshmallow changes and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page284#post68059063)

===================
Jul-27-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+15
* Included the update CM-13.0 Kernel it is base on Moto 6.0.1 kernel source
* Included all the CM-13.0 update that included all the changes to support new kernel (lates Moto libs frameworks etc).
* Included a update version of Wake gestures
* Included the latest CM13.0 and RR Marshmallow changes and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page272#post67927629)

===================
Jul-20-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+14
* Fix fstab to not have problem after erase of data partition via fastboot
* Overlay add Verizon-specific config overlay (General improves to LTE, MMS and tethering for VZW users)
* Update build.fingerprint of xt1225 singlela to 6.0.1
* Cmactions: Fix Gestures at first boot (no need to disable then enable wave and pick featuring they will work when Ambient display is enable)
* Remove busybox, adapt start scripts to run on .sh
* Patch the ROM for no gapps situation, If the user choose not to flash gapps some app will not install/restore/run, add a patch to prevent that.
* Fix Verizon firmware load, some was not load during the build process (this may help LTE signal and battery discharge)
* Add missing Adaway libs and Fix webserver
* Use google libs to fix CM Keyboard gesture typing when there is no gapps install
* Included all the changes of [ResurrectionRemix - v5.7.1]
(https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Included the latest CM13.0 and RR Marshmallow changes and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/post67835258)

===================
Jun-28-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+12
* Included the latest CM13.0 and RR Marshmallow changes and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page241#post67519782)

===================
Jun-22-2016
====================
* Included the latest Version of BHB27 Kernel Adiutor 0.9.9.4.+11
* Included all the changes of [ResurrectionRemix - v5.7.0]
(https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Included the latest CM13.0 and RR Marshmallow changes and Bugs Fix's
* [XDA Post](http://forum.xda-developers.com/moto-maxx/development/rom-resurrection-remix-t3316232/page229#post67442014)

===================
Jun-14-2016
====================
* Included the latest android version + CM13.0 and RR Marshmallow changes and Bugs Fix's

===================
Jun-07-2016
====================
* Included the latest CM13.0 and RR Marshmallow changes and Bugs Fix's

===================
May-25-2016
====================
* Included all the changes of [ResurrectionRemix - v5.6.9]
(https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Enable VoLTE [Included a zip with the VoLTE files from verizon](https://www.androidfilehost.com/?fid=24545065934258912)
* Included the new CM browser Gello
* Included the latest android version/updates + latest CM13.0 and RR Marshmallow changes and Bugs Fix's

* Kernel updates:
* Input_boost_ms to 500 for better performance.
* General Linux Updates

===================
May-16-2016
====================
* Included the latest android version + latest CM13.0 and RR Marshmallow changes and Bugs Fix's
* Remove chop-chop from gestures
CM developer has update the libs to Moto soak 3 and Motorola has removed the chop-chop sensor 

* Kernel updates:
* Update wifi driver to Release 4.4.23.22
* General Linux Updates
* Set CONFIG_HZ to 300, like google did to N6 performance improves
* Correct a few direct references to HZ
* Set S2W timeout to 900ms to correct not working direction after lates changes.

===================
20160509
====================
* Included all the changes of [ResurrectionRemix - v5.6.8](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Included the latest android version + latest CM13.0 and RR Marshmallow changes and Bugs Fix's

=================
20160501
====================
* Included the  latest CM13.0 and RR Marshmallow changes and Fix's

=================
20160425
====================
* Selinux prevent it from block users app or init scripts, no need to user to ever change it state selinux now will not denied a thing.
* Included latest CAF 8084 changes to the kernel
* Better adapt init files for Marshmallow #2
* Included the latest android version + latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160414
====================
* Stable for now as every featuring is working.
* included all the changes of [ResurrectionRemix - v5.6.7](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Fix Screen Rec
* Fix Snapchat video recording
* Fix Whatsapp camera glitch
* Also fix others app bugs that are related to video and or camera
* Selinux fix some new denials
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160407
====================
* Wip almost stable.
* Fix auto brightness (adaptive brightness)
* Fix HDR sequential shots
* Update media profiles from moto MM
* Included all the latest Android, CM13.0 and RR Marshmallow changes and Fix's
* CM developer has improve and fix some things, like... torch, USB related, Radio, camera, sensor, etc... and add some blobs from Moto 6.0.1 ...
* RR included a new android welcome optimization screen
* Included the latest android version.
* very minor things to Fix to 100% stable build.

===================
20160404
====================
* Wip almost stable.
* included all the changes of [ResurrectionRemix - v5.6.6]
* Broke auto brightness (Will Fix on a next build)
* Stock Kernel improves, Fix simple_ondemand GPU_GOV, Disable ondemand CPU_GOV as it is broke.
* Add DT2W and S2W to stock kernel, enable it via BHB27 Kernel adiutor app
* General android improves.
* Included the latest version of BHB27 Kernel adiutor 0.9.9.4.+6
* Included all the latest Android, CM13.0 and RR Marshmallow changes and Fix's

===================
20160308
====================
* Wip almost stable.
* included all the changes of [ResurrectionRemix - v5.6.5](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
* Replace Kernel Adiutor by BHB27 Kernel Adiutor, integrate BHB27 KA to the ROM settings performance, and Kernel adiutor tile
* Fix About a phone CPU and RAM (again)
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160308
====================
* Wip almost stable.
* General Improve to the ROM.
* Improve media libs.
* Minor improve to radio networks on XT1225
* Building busybox. (if the user need busybox can now uninstall and remove it as the kernel building will do the job)
* Fix Init.d Support
* Selinux improves
* Set Sync Threshold to 300Mhz to prevent CPU Over Heating
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's
* All the changes from the lates android-6.0.1_r17 from google
* Update toolchains 
* About a phone CPU and RAM bug is back but is just a display bug will be fix on the next update...

===================
20160302
====================
* Wip almost stable.
* General Improve to the ROM.
* Included missing libs.
* Included a Fix do flashlight/torch (the feature is not perfect yet, some times it have a delay usually the 1° time you try but works, some time the QS flashlight tile disappear... a reboot may fix the tile)
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160228
====================
* Wip 
* General Improve to the ROM...
* Included all the lates CAF changes to M stock kernel Over 150 changes specific to apq8084 chipset:
wifi, netlink, msm: vidc, net: msm_rmnet, wcd9xxx, diag, nl80211, netfilter, msm: wlan, neigh, msm camera ISP, net: ping, net: ipv6, net: ipv4, cfg80211, dwc3: gadget, seccomp, arch arm, iommu: msm, usb: dwc3-msm, avtimer etc...
* Update media codecs profiles
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's
* There is a general improve on the performance of RR and some new features included, full change-log when 5.6.5 is released. I have not fix any of the to do bug list in this version...

===================
20160223
====================
* Wip 
* Fix Cellular Preferred network type change.
* Set default network preference
* Set radio access family
* Minor Improve to the wifi..
* General Improve to the ROM...
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160220
====================
* Wip 
* Fix about a phone display of CPU and RAM
* Included the last version of wifi driver qcacld-2.0 4.4.23.18
* Improve the wifi driver, remove any featuring that may be the couse of wifi bug to some users
* Enable CPUSETS
* General Improve to the ROM...
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160218
====================
* Wip 
* Enable HW keys on setting/buttons and in the tiles
* Fix Video Rec sound
* TCP buffers improves
* Clean the ROM remove unneeded not working features and app.
* Improve TCP buffers
* Improve default network/radio attributes preference
* Included all the latest CM13.0 and RR Marshmallow changes and Fix's

===================
20160216
====================
* **1° released of RR Marshmallow for Quark WIP**
* Fix USB OTG
* Fix camcorder in mixer_paths
* Included all the changes made for quark on Lollipop RR
* Included all Fix and improves made to M by CM dev.

![logo](https://dl.dropboxusercontent.com/u/281742759/rr/27.png)