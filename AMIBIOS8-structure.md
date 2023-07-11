The modules in AMIBIOS8 are listed as follows:

![AMI8 BIOS in MMTool](https://user-images.githubusercontent.com/103080794/161878365-a716741d-de0d-4431-9c5e-06f184dcca3d.png)


***

## Modules list and description


* **08** - Bootblock
* **04**
* **0C** - contains ROMID, the ID of current BIOS

![ROMID](https://user-images.githubusercontent.com/103080794/161885873-ec86c31b-6265-48b2-9000-173d0cc2733a.png)

* **0E** - Full screen logo at BIOS startup
* **1A** - AMI logo in the upper right corner during POST. Similar to EPA logo during Award BIOS POST
* **18** - Font module
* **19** - Display manager
* **1B** - [System BIOS](https://github.com/antinomy-au/BIOS/wiki/AMIBIOS8-1B). The one we are going to work with the most
* **21** - contains all BIOS text strings. BIOS can have multiple modules one for each language (localizable strings). The most important part to mention is the text label address ("token" column on the picture below). They are linked to from BIOS in little-Endian order. For example, token 0017h "DRAM ECC Mode" will be referred to by 1700h sequence in the BIOS

![21](https://user-images.githubusercontent.com/103080794/161884945-129aa9d1-579b-4927-9e77-ab239fd0c760.png)

* **20** - [Option ROM](https://github.com/antinomy-au/BIOS/wiki/General-modifications#option-rom-mods)
* **11** - CPU microcode module. Contains CPU microcodes that can be viewed via AMIBCP

![Microcodes](https://user-images.githubusercontent.com/103080794/161887624-970ff8f0-4929-455e-9086-221b4c2758ec.png)

* **06** - contains DMI tables

![DMI](https://user-images.githubusercontent.com/103080794/161888254-16bde387-8381-4911-a228-b98a0d709c9f.PNG)

* **80** - ROM information