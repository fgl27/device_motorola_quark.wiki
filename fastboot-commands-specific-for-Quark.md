# Fastboot

## work in progress page

## Resetting to stock ROM

	fastboot oem fb_mode_set
	fastboot flash partition gpt.bin
	fastboot flash radio radio.img
	fastboot flash logo logo.bin
	fastboot flash boot boot.img
	fastboot flash recovery recovery.img
	fastboot flash system system.img_sparsechunk.0
	fastboot flash system system.img_sparsechunk1
	fastboot flash system system.img_sparsechunk2
	fastboot flash system system.img_sparsechunk3
	fastboot flash system system.img_sparsechunk4
	fastboot flash system system.img_sparsechunk5
	fastboot flash system system.img_sparsechunk6
	fastboot flash system system.img_sparsechunk7
	fastboot flash system system.img_sparsechunk8
	fastboot flash system system.img_sparsechunk9
	fastboot flash system system.img_sparsechunk10
	fastboot erase cache
	fastboot erase userdata
	fastboot erase clogo
	fastboot oem fb_mode_clear
	fastboot reboot

