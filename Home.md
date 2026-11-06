# Flashing the eMMC

The eMMC flashing procedure requires the NXP Universal Update Utility (UUU) tool. Please access the link below to download the tool.

[NXP Universal Update Utility Tool](https://github.com/nxp-imx/mfgtools/releases)

**Host requirements**

- Windows 10 or later PC
- Free USB port and USB cable to connect the board
- Serial terminal software (Tera Term) can be used to view the debug console

**<ins>Download UUU on Windows </ins>**

Open the release page, expand **Assets**, and download `uuu.exe`.

### Flashing Procedure

1. Copy `uuu.exe`, `Bootloader` and `<rootfs>.wic.zst` into the same folder on the Windows PC.
2. Power off the board and remove the SD card from the card slot.
3. Set the board into Serial Download mode.

  > [!NOTE]
  > Refer to your machine's hardware user manual to set up Serial Download Mode.


4. Connect the board to the PC using the USB cable. To view the boot logs, the serial debug connector can also be connected.
5. Power on the board.
6. Open Command Prompt in the folder created in step 1 and verify that the board is detected:

   ```
   uuu.exe -lsusb
   ```

   The board is detected if the output shows `MX93` with `SDPS:`.

7. Flash the bootloader and image to the eMMC:

   ```
   uuu.exe -b emmc_all flash.bin <rootfs>.wic.zst
   ```

8. Wait until UUU reports **Success**.

### Booting from eMMC

1. Power off the board.
2. Set switch **S2** to eMMC boot mode.

   | B4 | B3 | B2 | B1 | Boot Mode             |
   |----|----|----|----|-----------------------|
   | 1  | 0  | 0  | 0  | uSDHC1 8-bit eMMC 5.1 |

3. Power on the board. It now boots from the eMMC.