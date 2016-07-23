![logo](https://dl.dropboxusercontent.com/u/281742759/rr/1.jpg)


This are the changes made to the ROM during 2015
All the changes made by RR can be seen on 
#[RR changelog](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/lollipop5.1/CHANGELOG.mkdn)

#[CM changelog](http://www.cmxlog.com/12.1/quark/)

Some changes of BHB27 Kernel are in the ROM but very little as I keep the RR kernel as close to CM-stock kernel [BHB27 Kernel changelog](https://github.com/bhb27/android_kernel_motorola_apq8084/wiki/Changelog) if you wanna a improve experience and more control try that kernel.
===================
20160313
====================
* Fix Video Rec sound
* TCP buffers improves
* Fix default network preference
* Include all the CM updates to the RR source
* Included the latest version of android 5.1.1 R35 LMY49H and android security pack
* init: power set sync_threshol to 300 void over heating
* Building busybox. (if the user need busybox can now uninstall and remove it as the kernel building will do the job)
* Give user full Init.d Support even if the ROM init.d is broken
* Improve USB_OTG
* Replace Kernel Adiutor by BHB27 Kernel Adiutor, integrate BHB27 KA to the ROM settings configurations performance tuning Kernel, and Kernel adiutor tile
* General Improve to the ROM

===================
20160203
====================
* Fix on screen navigation bar buttons on landscape
* Small carrier label on lock screen
* Update Lollipop to 5.1.1_r34 - LMY49G
* Update Display libs
* Included my Kernel auditor local V +03
* Included all the latest CM 12.1 source updates.
* Update Kernel GCC tool-chains UBERTC-4.8.5-20160201 (start again to use uber for Kernel)
* Update ROM GCC tool-chains UBERTC-5.3.1-20160201

===================
20160128
====================
* Fix the Netflix app bug that occurs to some users: If this happens to someone again let me know.
* Major Update to the Media Libs to prevent any video app to produce bugs, and improve a lot the media reproduction.
* Update to improve display libs
* Included kernel media and video drivers updates to support Fix the Netflix app bug.
* Included all the latest CM 12.1 source updates.

===================
20160125
====================
* Included the CM fix for distorted image for some app like web.whatsapp.com
* Improve display lib to see if that improves the bug to some users on Netflix
* Use Stock google GCC 4.8 to build the kernel to keep the modules and kernel close to stock 5.1 blobs and CM source, this prevent incompatibility and minor error.
* Included all the latest CM 12.1 source updates.


===================
20160120
====================
* Improve ambient display: Add more option to time settings Fade in and out 200ms to 3S, Visible duration 1s to 10s, Improve the pulse time to much new times.
* Include some missing lib from Moto 5.1
* Fix some minor Bugs from app's (Dialer, Contacts and Mms)
* Fix Proximity speaker on Dialer app.
* Included all the latest CM 12.1 source updates.

===================
20160113
====================
* Used the latest stable UBERTC tool-chains V 5.3.1-20160110 (before I used 4.9.4) to build the ROM Lets see how this can affect positively the ROM.
* Update Kernel GCC tool-chains UBERTC-4.8.5-20160110
* Included CM updates to Bluetooth call's (Fix a Bluetooth bug that only happens to some users)
* Included all the latest CM 12 source updates.
* RR developers are not updating the 5.1.1 source because they are focus only on android M source, but today the source is 100% update as I did all the updates possible to 5.1.1 source manually.

===================
20160108
====================
* Update media_codecs.xml improve video codecs
* Fix geofenceServicesProvider a bug that may affect some GPS app.
* Update android to 5.1.1_r33 LMY49F
* Included all the latest CM 12 source updates.

===================
20160104
====================
* Disable VoLTE for Verizon until IMS is supported, the not working VoLTE config may cause bugs.
* Remove all the VoLTE ims rcs verizon app
* Remove MotoGeofence replace it function by com.qualcomm.location (com.qualcomm.location is the default geofence app on CM source)
* Enable Bluetooth low energy, our device seems to have the capability to use it.
* Re enable user aware display feature include some build.prop lines to better support it.
* Audio fix, resolve audio bug's for some apps (Antuto 6 and horizon chase truncated sound fix (maybe other app had this bug), call rec fix.)
* Give a 6 DB bost to all audio in and out
* Enable call rec to telephony app
* Clean vendor foder remove unnecessary files
* Clean the ROM remove unnecessary app (all wallpapers app, email, printspooler and browser app)
* Made the ROM zip under 220Mb

===================
20151227
====================
* Set the default DPI to 560 (user can set this how they pleased)
* Included default VT and VoLTE flags on init script
* Included overlay ported from other device that have VoLTE working
* Fix the Data problem on XT1225

Was advice on the thread to add this lines on XT1254 in the build.prop to better LTE signal
I can't test this as I don't have a XT1254 if I put this on build.prop will cause bugs to XT1225
So is necessary to do it manually by the user.
ro.telephony.default_network=10
telephony.lteOnCdmaDevice=1


In the below may have forgot to describe some change. this are all most all the changes included in the build from 20151224 and before...
===================
December-2015
====================
* RR 5.5.9
* released versions:

1. 20151205
1. 20151209
1. 20151211
1. 20151224

* December Changes:
* Fix Set Minimum, Default and Maximum Brightness level enabling the minimum possible brightness value
* Included play store props and permissions for VVM 
* keep to included VoLTE and VT configurations (not working at this moment)
* Enable OpenGL 3.1 (before was set to 3.0)
* Low Brightness at boot (boot logo and boot animation), using now 1/4 of max value, the device uses max Brightness possible at boot really necessary, as this generates a lot of heat and power draw.* improve led blink on and off default time (1 on 9 off)in seconds.
* Include/change build.prop to enable features and to fix bugs reported on the thread (LTE improve the lock signal, sound/mic improves).
* Set selinux to permissive, to prevent selinux blocking features like voLTE, Bluetooth and others. 
Selinux can be change via kernel auditor plugin
There is the chance that the ROM will force set selinux to enforcing, so if have problems or bugs check that and try to change to permissive.
* "Dark mode" enable the lowest brightness level supported. I really like this feature, long time wanna to implemented...
* Add necessary support to VVM to work, (Verizon only) Experimental XT1254 user please report.
* keep porting VoLTE from Verizon ROM, if it didn't before, it must work now!, (Verizon only) Experimental XT1254 user please report.
* Bluetooth updates. I don't have Bluetooth devices that don't work, but user's report that some device don't so I change a few things, User that had Bluetooth bugs please report...
* MMS improves, included a build.prop tag to solve MMS/data problem, I never use MMS, User that had MMS bugs please report...
* Enable dex-preoptimization to speed up first boot sequence, really fast boot after install now!
* Included cid 0x0 for verizon XT1254.
* Improved auto Brightness
* The new recommended gaps is Slim GApps tested fully working(open gapps is not more working on RR)
* resolve some general bugs of the device

===================
November-2015
====================
* RR 5.5.9
* released versions:

1. 20151127
1. 20151129

* RR 5.5.8 
* released versions:

1. 20151105
1. 20151111
1. 20151120

* November changes:
* Included the platform review made by CM developers
* Add support for XT1254 and XT1250 check CM12.1 op in case of problem.
* Add experimental support for VoLTE and VT (Mobile network/Enhanced 4G LTE Mode) 1* this will only work if the carrier provides the features, 2* this is experimental and may be depending on other features that I have not fully ported.
So VoLTE may not work but in the future will. Users please report.
* Included some missing audio files
* Update media codecs and audio files
* Included some missing system/vendor files from Moto stock ROM to better support all the functions of the device.
* Add Motorola apps play store props and permissions (the user now can install almost all moto app from paly)
* update Camera Wrapper
* Add Notification Led
* Add apn settings for cdma variants
* ROM zip is now under 225MB
* Remove moto/audiomonitor/ (This package only works if Moto voice work, but we dont have Moto voice working) 
The package have over 150MB, and it doesn't change it time i make a new ROM, so i made a separated zip contain it, if Moto voice some day work will be necessary to use this package, if it never get supported to custom ROM is never need to download this package.
Click here to Download the audio monitor pack.
* Enable apn settings for cdma variants
* Change the default wallpaper, (include on the 2# post my personal wallpaper folder, it contains the old one in case some one need that + many other RR related and not related normal wallpapers) the new wallpaper in the attachments in case any one wanna to use on other's launcher.
* Add Notification Led (ported from NX)
* Update Camera Wrapper (in my test the camera seems to be faster to open and to save a picture after you click to take a pic(almost instant), before had a delay)
* Improve the support for all devices (XT1225, XT1250 and XT1254 ) 
* start to included VoLTE and VT configurations (not working at this moment)
* Google Security update — November 2015 this update the android to the latest android 5.1.1 version.
* Media_profiles Fix Slow motion + image video and picture quality improves … By kraatus90
* resolve some general bugs of the device

October and September I didn't keep a detailed description of my changes.
===================
October-2015
====================
* RR 5.5.6
* released versions:

1. 20151004
1. 20151008

* included all the RR 5.5.7 changes
* released versions:

1. 20151012

* RR 5.5.8
* released versions on:

1. 20151021
1. 20151027
1. 20151030

* October changes:
* Google Security update — October 2015 this update the android to the latest android 5.1.1 version.
* All the changes made by the CM developer to include all the updates made by Motorola regards android 5.1.1 kernel and ROM. 
* resolve some general bugs of the device

===================
September-2015
====================
* Started working on RR 5.1.1 included all android optimizations available
* RR 5.5.5
* released versions:

1. 20150909
1. 20150911
1. 20150917
1. 20150921

* included all the RR 5.5.6 changes
* released versions on:

1. 20150926

* September changes:
* started improving the kernel
* Fix charging only mode:
When device turned off and charging, it did not enter the charging only mode, and so the display never shut down staying on the boot logo screen.
* resolve some general bugs of the device
![logo](https://dl.dropboxusercontent.com/u/281742759/rr/27.png)