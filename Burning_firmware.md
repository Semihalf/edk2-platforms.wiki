# Burning the firmware

## Prepare prerequisites

   Download prebuilt Semihalf released image:

   [EDK2 SH 1.0: CN913x-DB](https://github.com/Semihalf/edk2-platforms/wiki/CN913xDB-SH_1.0)

   [EDK2 SH 1.0: MacchiatoBin](https://github.com/Semihalf/edk2-platforms/wiki/MacchiatoBin-SH_1.0)

   [EDK2 SH 1.1: CN913x CEx7 Evaluation Board](https://github.com/Semihalf/edk2-platforms/wiki/CN913x-CEx7-SH_1.1)

   or build your own image by following instruction from:
   [Build instructions](https://github.com/Semihalf/edk2-platforms/wiki/Build_firmware)

## Update firmware from u-boot:

Please follow instructions from [SolidRun documentation](https://github.com/SolidRun/documentation/blob/bsp/8040/u-boot.md#to-SPI-Flash).

## Update firmware from EDK2:

1. Copy the image onto USB stick and insert it into the board.

1. Enter 'UEFI Shell' by pressing ESC at boot process and selecting "Boot Manager" -> "UEFI Shell from UEFI UI.
   
1. Find the filesystem with the image. List files on each mounted filesystem to find the image file and then set active filesystem

   ```
   Shell> ls fs0:
   [...]
   Shell> ls fs3:
   Directory of: fs3:\
   03/08/2022  10:22           2,339,056  fip.bin
             1 File(s)   2,339,056 bytes
             0 Dir(s)
   
   ```
1. Burn the image using 'fupdate' command:

   ```
   fupdate fs3:fip.bin spi

   ```