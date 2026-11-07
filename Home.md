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
  > Ensure the USB cable is connected to the USB port of the board that supports Serial Download Mode. Refer to your machine's hardware user manual to set up USB Serial Download Mode.


4. Power on the board.
5. Connect the board to the PC using the USB cable. To view the flash logs, the serial debug connector can also be connected.
6. Open Command Prompt in the folder created in step 1 and verify that the board is detected:

   ```
   uuu.exe -lsusb
   ```

   >The board is detected if it appears in the output list with its SoC name and a protocol entry such as `SDPS:`.

7. Flash the image to the eMMC using one of the following commands.
 
   Bootloader only:
   
   ```
   uuu.exe -b emmc <Bootloader>.bin
   ```
   Bootloader and root filesystem image:

   ```
   uuu.exe -b emmc_all <Bootloader>.bin <rootfs>.wic.zst
   ```

8. Wait until UUU reports **Success**.

   >Flashing is now complete. Proceed to the eMMC booting steps to boot the board from the eMMC.