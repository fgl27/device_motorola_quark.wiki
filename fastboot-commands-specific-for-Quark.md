# Fastboot

## work in progress page

## Resetting to stock ROM

`mfastboot oem fb_mode_set `
`mfastboot flash partition gpt.bin`
`mfastboot flash radio radio.img`
`mfastboot flash logo logo.bin`
`mfastboot flash boot boot.img `
`mfastboot flash recovery recovery.img `
`mfastboot flash system system.img_sparsechunk.0`
`mfastboot flash system system.img_sparsechunk1`
`mfastboot flash system system.img_sparsechunk2`
`mfastboot flash system system.img_sparsechunk3`
`mfastboot flash system system.img_sparsechunk4`
`mfastboot flash system system.img_sparsechunk5`
`mfastboot flash system system.img_sparsechunk6`
`mfastboot flash system system.img_sparsechunk7`
`mfastboot flash system system.img_sparsechunk8`
`mfastboot flash system system.img_sparsechunk9`
`mfastboot flash system system.img_sparsechunk10`
`mfastboot erase cache `
`mfastboot erase userdata `
`mfastboot erase clogo`
`mfastboot oem fb_mode_clear `
`mfastboot reboot`

