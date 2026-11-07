# Flashing the eMMC

This page describes how to flash the bootloader and root filesystem image into the on-board eMMC of an NXP i.MX board using the NXP Universal Update Utility (UUU).

## 1. Prerequisites

### <ins>Host Requirements</ins>

| Hosts   | Operating system	           |
|---------|--------------------------------|	
|Ubuntu   | Ubuntu 20.04 or later (64-bit) |
|Windows  | Windows 10 or later (64-bit)   |

### <ins>Required Files</ins>

| File              | 	Description                                     |
|-------------------|---------------------------------------------------|	
| Bootloader        | Bootloader image for the machine                  |
| <rootfs>.wic.zst  | Root filesystem disk image for the machine.       |

## 2. Install UUU Tool

>The eMMC flashing procedure requires the NXP Universal Update Utility (UUU). 
Releases are available on the [NXP UUU release page](https://github.com/nxp-imx/mfgtools/releases).

<ins>**Windows Host**</ins>

Open the release page, expand **Assets**, and download `uuu.exe`.

<ins>**Ubuntu Host**</ins>

Install UUU using one of the following methods.

**Method 1: Install from the Ubuntu package repository:**

```
   sudo apt-get install uuu
   ```

**Method 2: Download the prebuilt binary**

1. Open the release page, expand **Assets**, and download the Linux binary `uuu`.
2. Make the file executable:

```
   chmod +x uuu
   ```
Verify the installation:

```
   uuu -h
   ```

> Successful Installation: It displays the help menu for NXP mfgtools uuu (Universal Update Utility), listing version info, usage syntax, command-line flags, and supported targets.

## 3. Prepare the Board

>These steps are the same for Windows and Ubuntu hosts.

1. Power off the board and remove the SD card from the card slot.
2. Set the board to Serial Download Mode as described in your machine's hardware user manual.
3. Connect the board to the host PC using the USB cable.

> [!NOTE]
> Ensure the USB cable is connected to the USB port of the board that supports Serial Download Mode. Refer to your machine's hardware user manual to identify the correct port.

4. To view the flash logs, connect the serial debug connector to the host PC and open the serial terminal.
5. Power on the board.

## 4. Flash the eMMC

**<ins>Windows Host</ins>**

1. Create a folder and copy uuu.exe, `Bootloader` and `<rootfs>.wic.zst` into it.  
2. Open Command Prompt in that folder and verify that the board is detected:

   ```
      uuu.exe -lsusb
      ```
3. Flash the eMMC using one of the following commands.

   Bootloader only:

   ```
   sudo uuu -b emmc <Bootloader>.bin
   ```

   Bootloader and root filesystem image:

   ```
   sudo uuu -b emmc_all <Bootloader>.bin <rootfs>.wic.zst
   ```

**<ins>Ubuntu Host</ins>**

1. Create a folder and copy uuu.exe, `Bootloader` and `<rootfs>.wic.zst` into it. If UUU was installed using Method 2, copy the uuu binary into the same folder.
2. Open Command Prompt in that folder and verify that the board is detected:
   ```
      sudo uuu -lsusb
      ```
3. Flash the eMMC using one of the following commands. 
   Bootloader only:

   ```
      sudo uuu -b emmc <bootloader>.bin
      ```

   Bootloader and root filesystem image:

   ```
      sudo uuu -b emmc_all <bootloader>.bin <rootfs>.wic.zst
      ```
>[!NOTE] 
> If UUU was installed using Method 2, run it from the current folder as `sudo ./uuu` instead of `sudo uuu`.
  
**<ins>Verify Board Detection</ins>**

The board is detected if it appears in the `-lsusb` output with its Chip name and a protocol entry such as `SDPS`:.

  | Machine                      | Chip Name    |
  |------------------------------|--------------|	
  |i.MX6ULL CALIXTO TINY SOM     | MX6UL        |
  |i.MX93 CALIXTO VERSA SOM      | MX93         |
  |i.MX8MP CALIXTO OPTIMA SOM    | MX8MP        |
  |i.MX95 CALIXTO OPTIMA SOM     | MX95         |





## <ins>Flashing from an Windows Host</ins>

**Host requirements**

- Windows 10 or later PC
- Free USB port and USB cable to connect the board
- Serial terminal software can be used to view the debug console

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
   uuu.exe -b emmc <Bootloader>
   ```
   Bootloader and root filesystem image:

   ```
   uuu.exe -b emmc_all <Bootloader> <rootfs>.wic.zst
   ```

8. Wait until UUU reports **Success**.

   >Flashing is now complete. Proceed to the eMMC booting steps to boot the board from the eMMC.