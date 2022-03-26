Tested ATI/AMD Cards. Source is from [Gentoo](https://wiki.gentoo.org/wiki/Radeon)

# Mesa
| Family | Chipset| Product Name | OpenGL | OpenGL ES | Video Cards|
|--------|--------|--------------|--------|-----------|------------|
| R600   | R600, RV610, RV630, RV620, RV635, RV670, RS780, RS880 | HD2400-HD4290 | 3.3 | 2.0 | radeon r600 |
| Evergreen| CEDAR, REDWOOD, JUNIPER, CYPRESS, PALM (Wrestler/Ontario), SUMO, SUMO2 (Llano), SUMO2 (Llano) |  HD5430-HD5970, all HD6xxx not listed under Northern Islands, HD7350 | 3.3/4.2 | 2.0/3.2 | radeon r600 |
| Sea Islands | BONAIRE, KABINI, MULLINS, KAVERI, HAWAII | HD7790, R7 260, R9 290 | 4.6 | 3.2 | radeon radeonsi |
| Southern Islands | CAPE VERDE, PITCAIRN, TAHITI, OLAND, HAINAN | HD7750-HD7970, R9 270, R9 280, R9 370X, R7 240, R7 250, R5 430 | 4.6 | 3.2 | radeon radeonsi |

# Firmware (Kernel 4.14 & newer)
| Family | Chipset name | Product name | Firmware | 
|--------|--------------|--------------|----------|
| R600 | RS780, RS880 |HD3200, HD3300, HD4200 | `radeon/R600_rlc.bin radeon/RS780_uvd.bin radeon/RS780_pfp.bin radeon/RS780_me.bin` | 
| Evergreen | CEDAR | HD5450, HD6350, HD7350, R5 220 | `radeon/CEDAR_me.bin radeon/CEDAR_pfp.bin radeon/CEDAR_rlc.bin radeon/CEDAR_smc.bin radeon/CYPRESS_uvd.bin` |
| Sea Islands | KABINI | HD8180-HD8400 | `radeon/kabini_ce.bin radeon/kabini_me.bin radeon/kabini_mec.bin radeon/kabini_pfp.bin radeon/kabini_rlc.bin radeon/kabini_sdma.bin radeon/BONAIRE_uvd.bin radeon/BONAIRE_vce.bin` |
| Southern Islands | Oland | HD8550M-HD8790M, R7 240, R5 430 | `radeon/oland_ce.bin radeon/oland_mc.bin radeon/oland_me.bin radeon/oland_pfp.bin radeon/oland_rlc.bin radeon/oland_smc.bin radeon/TAHITI_uvd.bin` |

# Kernel General Config
```
Device Drivers  --->
    Graphics support  ---> 
        <*/M> Direct Rendering Manager (XFree86 4.1.0 and higher DRI support) --->
        <*/M> ATI Radeon
        [*] Enable modesetting on radeon by default

        -*- Support for frame buffer devices  --->
            < >   ATI Radeon display support
```
