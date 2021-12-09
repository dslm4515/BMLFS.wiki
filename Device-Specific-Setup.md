# Samsung Chromebook 3 (CELES, Braswell)
- [x] Audio (GalliumOS Kernel)
- [x] Wifi (GalliumOS kernel) with iwd
- [x] Wayland - Tested with Wayfire + wlroots
- [ ] Bluetooth (GalliumOS kernel) ..pending
- [ ] Patched mainstream kernel - pending
- [ ] Wayland - pending
- [ ] Audio on patched mainstream kernel - pending

## Kernel 
Boot Parameters: `tpm_tis.interrupts=0 acpi_osi=Linux`

### Kernel Drivers

SD Card Slot & eMMc [ mmcblk ]  
``` 
Device Drivers -->  
[*] MMC/SD/SDIO card support  --->
   <*> MMC block device driver
   <*> Secure Digital Host Controller Interface support
   <*> SDHCI support for ACPI enumerated SDHCI controllers
```

Touchpad [ Atmel maXTouch Touchpad ]
```
Device Drivers --> 
 Input device support  --->
   <*> Mouse interface
   [*] Mice  --->
       <M> PS/2 mouse
   [*] Touchscreens  --->
       <M> Atmel mXT I2C Touchscreen
 I2C support  --->
   <*> I2C device interface
   I2C Hardware Bus support  --->
      <M> Synopsys DesignWare Platform      
```
### Kernel Source:
For 5.10.1, use [Hurrico's Fork](https://github.com/Hurricos/linux) with `v5.10.1-galliumos` branch

To compile:
```
cd linux
# Clean
make mrproper

# Apply patches
bash galliumos/bin/apply_patches

# Copy base config
cp galliumos/config .config

# Apply this patch as to enable module signing with SHA512 & LibreSSL
#diff --git a/scripts/sign-file.c b/scripts/sign-file.c
#index fbd34b8e8f57..fd4d7c31d1bf 100644
#--- a/scripts/sign-file.c
#+++ b/scripts/sign-file.c
#@@ -41,9 +41,10 @@ 
#  * signing with anything other than SHA1 - so we're stuck with that if such is
#  * the case.
#  */
#-#if defined(LIBRESSL_VERSION_NUMBER) || \
#-    OPENSSL_VERSION_NUMBER < 0x10000000L || \
#-    defined(OPENSSL_NO_CMS)
#+#if defined(OPENSSL_NO_CMS) || \
#+    ( defined(LIBRESSL_VERSION_NUMBER) \
#+    && (LIBRESSL_VERSION_NUMBER < 0x3010000fL) ) || \
#+    OPENSSL_VERSION_NUMBER < 0x10000000L
# #define USE_PKCS7
# #endif
# #ifndef USE_PKCS7

# Validate config and update with new kernel [config] symbols
make oldconfig

# Modify config if desired:
make menuconfig

# Build kernel & modules
make bzImage modules

# Install modules
make INSTALL_MOD_PATH=${BUILD} modules_install

# Install kernel, config and symbol map:
cp -iv arch/x86/boot/bzImage   ${BUILD}/boot/vmlinuz 
cp -iv .config ${BUILD}/boot/config
cp -iv .config ${BUILD}/boot/config

```
source [ArchLinux Build](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=linux-galliumos)

[source for module-siging with LibreSSL](https://patchwork.kernel.org/project/keyrings/patch/f13b4174-bcfa-6569-0601-65a9bfc9bb92@rosalinux.ru/)

### Initrd.img
_in progress_

To re-pack:
```
$ cd initrd-build
$ find . | cpio -o -H newc > /tmp/initrd.img
40 blocks
$ file /tmp/initrd.img
/tmp/initrd.img: ASCII cpio archive (SVR4 with no CRC)
```
[Unpack stock GalliumOS initrd.img](https://stelfox.net/blog/2020/extracting-dracut-built-initramfs/)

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