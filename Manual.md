The BareMetal OS Manual

# Startup

The system will boot via BIOS or UEFI. This boot process will load Pure64, BareMetal, and Monitor to memory. PXE boot via BIOS is also possible.

Pure64 starts as soon as the BIOS or UEFI boot loader is finished.

A grid of squares is displayed in the center of the screen to show the startup progress:

![](https://github.com/ReturnInfinity/BareMetal-OS/blob/master/images/Startup.png?raw=true)

These squares represent the following (starting at the top left moving across):

Top row (Pure64):
- Pure64 has entered 64-bit mode
- Pure64 has transitioned to using its final page map
- Pure64 has built the interrupt map, parsed the ACPI information, and configured the BSP
- Pure64 has started all other CPU cores and built the info map for the kernel

Bottom row (BareMetal):
- The kernel has completed basic initialization
- The kernel has completed initialization of the bus
- The kernel has completed initialization of the storage
- The kernel has completed initialization of the network

If a square is missing it means that the step it represents did not complete. Please open an issue with the details of your system if this is the case.

# Command Prompt

On successful system initialization you will be presented with the BareMetal Monitor:

![](https://github.com/ReturnInfinity/BareMetal-OS/blob/master/images/Screenshot.png?raw=true)

You can enter the `help` command to see what other commands are available.