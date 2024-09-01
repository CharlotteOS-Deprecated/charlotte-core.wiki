This guide will get you a working Charlotte OS iso to use, first follow the [Developer Documentation](https://github.com/charlotte-os/charlotte-core/wiki/Developer-Documentation) so you can build the ISO then follow the rest of this guide.

## Using an emulator
[Use an emulator](https://github.com/charlotte-os/charlotte-core/wiki/Developer-Documentation#running-in-qemu) follow that guide if you want to run it in an emulator, if you want to run on real hardware continue reading.

## Using Windows

First download [Rufus](https://rufus.ie/) and open it, copy the ISO from your WSL environment and flash it to your boot media with rufus once selecting the ISO. Then google your motherboard or laptop and how to boot from said boot media and do it, then you have booted into Charlotte OS.

## Using linux
This is far more easy to do, since you are now on linux, we have two methods to do.

### Using balenaEtcher
Now since you are on linux this should be far more easy. First download and open [balenaEtcher](https://etcher.balena.io/) then select your ISO for Charlotte OS, and select your boot media to flash to and flash it, find out how to get into your boot menu (depends on your device/motherboard) and you should be done.

### Using dd
This is a far more risky method since you can wipe your main disk by accident, so first since you are on linux you likely already have dd installed so first make sure that your boot media is wiped and ready with a empty filesystem then run this command.
```
lsblk
```
This command will give you a list of /dev/ devices, once you do this, you need to select the one that you want to flash too (BE VERY CAREFUL IF YOU MESS UP THIS STEP YOU CAN BREAK YOUR PC AND BE FORCED TO REINSTALL YOUR OS!)

Now that you have the decive and its block that you want to flash too, then to flash simply run this and replace the placeholder device (make sure to run as root or use sudo)
the if is the input file
and of is the output file in this case what you found when you ran lsblk

This is the command for the release version
```
sudo dd if=charlotte_core-x86_64-debug.iso of=[REPLACE THIS WITH WHAT YOU FOUND WITH LSBLK]
```

And for the debug version run this
```
sudo dd if=charlotte_core-x86_64-debug.iso of=[REPLACE THIS WITH WHAT YOU FOUND WITH LSBLK]
```