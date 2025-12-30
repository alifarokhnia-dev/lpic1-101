# 101.1 Determine and configure hardware settings - Introduction

Hardware should be supported by operating systems, to be able to create and maintain an operating system that is not tied to specific hardware there has to be a standard. the complexity of the integrated underlying hardware sometimes needs adjustment about how should resources be exposed to the operating system so it can function correctly.

Most of machines offer configuration utilities called BIOS or UEFI. In these setup utilities we can change hardware settings. if a hardware feature is not working as expected, it is essential to address the issue.

#### Device Inspection in linux
there are two ways to identify hardware resources, one with commands, and one with special filesystems.

`lspci`: Show all devices connected through PCI bus

`lsusb`: Lists usb devices currently connected to the machine

the output of this command will consist of all PCI and USB devices identified by operating system, however those devices may not be fully operational because they also need software components called drivers or kernel modules.
#
- `lspci -s 04:02.1 -v`
shows more info about a specific device by providing its hexadecimal address to option `-s`.

- `lspci -s 04:02.1 -k` 
shows specified hardware kernel module which is in use.
#
- `lsusb -v -d 1781:0c9f`
shows detail about USB device by providing ID for `-d`.

- `lsusb -t`
shows current usb device mapping as hierarchical tree.
#
#### kmod library
it is common to have a large set of loaded linux kernel modules, therefore we use a set of tools to do common tasks like insert, remove, list, check properties .... the `lsmod` command for example, lists all current loaded modules in the kernel.

+ note: some modules need other modules to work properly.

command `modeprobe` can be used to both load and unload kernel modules that are not in use for example:

```bash
 modprobe -r snd-hda-intel # unloading a driver
```

#### command `modinfo <modulename>`:
some times the behavior of a module should be adjusted, therefore we use parameters;
using module name alongside `modinfo` shows description and available parameters for the given module, while using a `-p` with it only shows available parameters. Customized parameters for a module can be made persistent by including them in `/etc/modprobe.conf` or in individual files with `.conf` extension in `/etc/modprobe.d` directory.


- option `-p` will make command `modinfo` to show all available parameters.

- file `/etc/modprobe.d/blacklist.conf` is used to put modules that are no longer needed into blacklist to prevent them to be loaded, for example: `blacklist <modulename>`, however the best practice is to create a separate `.conf` file for it.

#### Information files and Device files
commands `lspci`, `lsusb` & `lsmod` are gateways to see information about hardware stored by the operating system, which are being saved in special files in directories `/proc` & `/sys`; these directories are called pseudo file systems mount points to filesystems on ram space by kernel to store runtime configuration and info on running processes.

- /proc contains information about running processes and hardware resources. 

some important files for inspecting hardware are:
##### `/proc/cpuinfo`: Information abour cpu.
##### `/proc/interrupts`: A list of numbers of interrupts per io device for each cpu.
##### `/proc/ioports`: List current input/output port regions in use.
##### `/proc/dma`: List registered Direct memory access channels in use.

files in `/sys` are similar to those in `/proc`, but sys specifically stores device info and kernel data whilst `/proc` also contains various kernel data structures and including running processes and config. 

another directory related to particularly storage devices is `/dev`, in which every file is associated with a device.

removable devices are handled with `udev` subsystems, kernel catches the event and passes it to udev, which then detects the device and creates its file in `/dev` using predefined rules.

udev also is responsible for detection of hardware preinstalled 'Cold plug detection' and devices connecting while system is in use 'Hot plug detection'.
udev relies on Sysfs, pseudo file system hardware information mounted in `/sys`.

as device is connected udev searches for matching rules in `/etc/udev/rules.d/` which can also be added.

### Storage Devices
In linux storage devices are called block devices and each of those block devices are treated as files in `/dev/`. from kernel 2.4 onward, most of the storage devices are identified as if they were SCSI and are prefixed by `sd`, and the third letter will be chosen based on whether the drive is master or slave like `sda` and `sdb`, and partitions are listed numerically like `sda1`, `sda2`.
