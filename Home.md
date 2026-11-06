Welcome to the EMMC-FLASHING-NXP wiki!
# Flashing the eMMC

> The eMMC flashing procedure requires the NXP Universal Update Utility (UUU) tool. Please access the link below to download the tool.

[NXP Universal Update Utility Tool](https://github.com/nxp-imx/mfgtools/releases/tag/uuu_1.5.243)

**Host requirements**
- Windows 10 or later PC
- Free USB port and USB cable to connect the board
- Serial terminal software ( Tera Term) to view the debug console

**Downloading UUU on Windows**

Open the release page, expand **Assets**, and download `uuu.exe`.

> Put the iMX93 CALIXTO VERSA board into Serial Download(USB1) mode. 

| B1    |  B2   |  B3   |  B4   |        Boot Mode         |
|-------|-------|-------|-------|--------------------------|
| 1     |  0    |  0    |  0    | uSDHC1 8-bit eMMC 5.1    |

> Remove SD card before flashing.

 
