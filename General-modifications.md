General information.

## Intoduction
There are things that are common for all BIOS files despite their software platform.
First of all, what does a BIOS consist of? It is a self extracting archive of modules that initialize and set parameters of your hardware.
This means that it consists of an unpacked module named the bootblock that does early initialization and unpacks the rest modules.
After that the main BIOS (referred to as original.tmp for Award and 1B for AMI8) goes through POST and sets up and loads everything else.

## Option ROM mods
Option ROM mods are BIOS modifications done by changing Option ROMs. And option ROM is a BIOS module that contains a BIOS for additional onboard hardware - IDE, RAID controllers, integrated graphics, LAN cards. This hardware requires its own BIOS. When it's an add-in peripheral board (VGA, RAID, IDE, LAN) the BIOS is flashed in a BIOS chip on the card. When it's an onboard device, its BIOS is packed as a module inside the system BIOS. This module is called an Option ROM.
Most popular reason to do an Option ROM mod is to upgrade to a newer version. It can add support for larger disks (in case of RAID/SATA/IDE controllers), performance, compatibility or fixes.
There are utilities to work with modules within system BIOS. For Award it's CBROM and for AMI it's MMTool.

![modules](https://user-images.githubusercontent.com/103080794/161874840-36ca1e8f-c1bd-4eca-90fd-b3ccd0f1fe28.PNG)

Sample screenshot of a system BIOS with three Option ROMs. You can see their Ven_ID and Dev_ID to identify them.