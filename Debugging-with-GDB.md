Debugging with GDB
==================

To debug the operating system, you'll need [QEMU](https://www.qemu.org/) and [GDB](https://www.gnu.org/software/gdb/) installed.

First, build the project.

```
./setup.sh
```

Then, run the project using QEMU.

```
./run.sh
```

To debug the kernel source code, in a new terminal, start GDB.

```
gdb -x gdb/kernel.gdb
```

You can then set breakpoints and monitor execution using traditional GDB commands.

To debug Alloy, use a similar GDB command.

```
gdb -x gdb/alloy.gdb
```