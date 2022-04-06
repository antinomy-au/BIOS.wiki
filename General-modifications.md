General information.

# Intoduction
There are things that are common for all BIOS files despite their software platform.
First of all, what does a BIOS consist of? It is a self extracting archive of modules that initialize and set parameters of your hardware.
This means that it consists of an unpacked module named the bootblock that does early initialization and unpacks the rest modules.
After that the main BIOS (referred to as original.tmp for Award and 1B for AMI8) goes through POST and sets up and loads everything else.