# 101.1 Determine and configure hardware settings - Introduction

Hardware should be supported by operating systems, to be able to create and maintain an operating system that is not tied to specific hardware there has to be a standard. the complexity of the integrated underlying hardware sometimes needs adjustment about how should resources be exposed to the operating system so it can function correctly.

#### device activation
Most of machines offer configuration utilities called BIOS or UEFI. In these setup utilities we can change hardware settings. if a hardware feature is not working as expected, it is essential to address the issue.

#### Device Inspection in linux
there are two ways to identify hardware resources, one with commands, and one with special filesystems.

##### commands for inspection 
`lspci`: Show all devices connected through PCI bus

`lsusb`: Lists usb devices currently connected to the machine

the output of this command will consist of all PCI and USB devices identified by operating system, however those devices may not be fully operational because they also need software components called drivers or kernel modules.
#
##### lspci -s 04:02.1 -v 
shows more info about a specific device given by its hexadecimal address to option `-s`

##### lspci -s 04:02.1 -k 
shows specified hardware kernel module which is in use.
#
##### lsusb -v -d 1781:0c9f
shows detail about USB device specified by `-d` and its ID.

##### lsusb -t
shows current usb device mapping as hierarchical tree.
#
#### `kmod` library
it is common to have a large set of loaded linux kernel modules, therefore we use a set of tools to do common tasks like insert, remove, list, check properties .... the `lsmod` command for example, lists all current loaded modules.

note: some modules need other modules to work properly.

command `modeprobe` can be used to both load and unload kernel modules for example:

```bash
 modprobe -r snd-hda-intel # unloading a driver
```

#### command `modinfo -p nouveau`:
some times the behavior of a module should be adjusted, therefore we use parameters.
using module name it self alongside command shows description and available parameters for the given module. Customized parameters for a module can be made persistent by including them in `etc/modprobe.conf` or in individual files with `.conf` extension in `etc/modprobe.d` directory.


option `-p` will make command `modinfo` to show all available parameters.

file `/etc/modprobe.d/blacklist.conf` is used to put modules that are no longer needed into blacklist by their name to prevent them to be loaded, however the best practice is to create a separate `.conf` file for it.
