# Architecture

BareMetal OS is a [exokernel](https://en.wikipedia.org/wiki/Exokernel)-based [single address space](https://en.wikipedia.org/wiki/Single_address_space_operating_system) operating system.

It is written in [assembly](https://en.wikipedia.org/wiki/Assembly_language) to achieve high-performance computing with a minimal footprint and a "[just enough operating system](https://en.wikipedia.org/wiki/JeOS)” approach.

The operating system is primarily targeted towards physical and [virtualized](https://en.wikipedia.org/wiki/Virtualization) environments for [cloud computing](https://en.wikipedia.org/wiki/Cloud_computing), or [HPC](https://en.wikipedia.org/wiki/High-performance_computing) clusters. It could also be used as a [unikernel](https://en.wikipedia.org/wiki/Unikernel).

> “Do not try to do everything. Do one thing well.” — Steve Jobs

The premise of the OS is to "do one thing well" and that is to execute a program with zero overhead.

# Minimum requirements

- A physical or virtual 64-bit x86-based system (AMD/Intel)
- 8 MiB of RAM
- A NVMe, AHCI (SATA), Virtio-Block, or IDE storage device

Notes on the minimum requirements
- The kernel uses the first 4MiB of RAM. The kernel itself is only 16,384 bytes and the rest of the 4MiB is used for the various memory structures needed for 64-bit operation (GDT, IDT, PML4), buffers, and CPU stacks.
- All other available memory is mapped to the [higher half](https://en.wikipedia.org/wiki/X86-64#Canonical_form_addresses) of memory. This memory is only for the running application.

# Startup

The system will boot via BIOS or UEFI. This boot process will load Pure64, BareMetal, and Monitor to memory. PXE boot via BIOS is also possible.

Pure64 starts as soon as the BIOS or UEFI boot loader is finished.

A grid of squares is displayed in the center of the screen to show the startup progress:

![](https://github.com/ReturnInfinity/BareMetal-OS/blob/master/images/Startup.png?raw=true)

These squares represent the following (starting at the top left moving across):

Top row (Pure64):
- Pure64 has entered 64-bit mode
- Pure64 has transitioned to using its final page map
- Pure64 has configured interrupts and parsed the memory map
- Pure64 has parsed the ACPI information
- Pure64 has configured the BSP
- Pure64 has configured the timer
- Pure64 has started all other CPU cores and built the info map for the kernel
- Pure64 has started the kernel

Bottom row (BareMetal):
- BareMetal has configured video output, APICs and timer (init_64)
- BareMetal has configured the CPU core (init_64)
- BareMetal has completed PCI-e bus initialization (init_bus)
- BareMetal has completed xHCI bus initialization (init_bus)
- BareMetal has completed storage initialization (init_nvs)
- BareMetal has completed network initialization (init_net)
- BareMetal has configured supported HIDs (init_hid)
- BareMetal has started the payload (init_sys)

If a square is missing it means that the step it represents did not complete. Please open an issue with the details of your system if this is the case.

# Command Prompt

On successful system initialization you will be presented with the BareMetal Monitor:

![](https://github.com/ReturnInfinity/BareMetal-OS/blob/master/images/Screenshot.png?raw=true)

Some basic details about the system will be displayed (Core count and speed, memory available, network MAC address). You can enter the `help` command to see what other commands are available.

- `help` - List the commands that are available
- `dir` - List the files that are on storage
- `load` - Load a file from storage into memory
- `exec` - Execute the program that was loaded into memory
- `peek`, `poke`, `dump` - Commands for reading and writing memory

## The "rolling" command prompt

The Monitor has a "rolling" command prompt - which is somewhat unusual. This means the screen will not scroll as you enter more commands - it will instead "rollover" back to the top of the screen. The Yellow/Orange line delineates the current bottom of the screen. This was done for performance and memory reasons. A 1024x768x32bpp frame buffer would require 3MiB of RAM. 1920x1080x32bpp would require 8MiB.