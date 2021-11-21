# Samsung Chromebook 3 (CELES, Braswell)
- [x] Audio (GalliumOS Kernel)
- [x] Wifi (GalliumOS kernel) with iwd
- [x] Wayland - Tested with Wayfire + wlroots
- [ ] Bluetooth (GalliumOS kernel) ..pending
- [ ] Patched mainstream kernel - pending
- [ ] Wayland - pending
- [ ] Audio on patched mainstream kernel - pending

## Kernel Parameters
`tpm_tis.interrupts=0 acpi_osi=Linux`

## Audio Setup (chtrt5650)
1. Install alsa-lib & alsa-ucm-conf
2. Create `/etc/asoundrc` with card 2 as default:
```
pcm.!default {
  type hw
  card 2
} 
ctl.!default {
  type hw
  card 2
} 
```
3. Configure soundcard: `alsaucm -c chtrt5650 set _verb HiFi set _enadev Speaker` ... not persistent between boots. May need to add to boot scripts.
4. Restart ALSA: `alsactl init`

Test with a WAV or MP3 file to test build-in speakers:
```
aplay -D sysdefault:CARD=chtrt5650 sample.wav
mpg123 -a sysdefault:CARD=chtrt5650 sample.mp3
```

## Wifi - Intel Wireless 7265
Requires firmware:
```
/lib/firmware/iwlwifi-7265D-22.ucode
/lib/firmware/iwlwifi-7265D-27.ucode
/lib/firmware/iwlwifi-7265D-29.ucode
```