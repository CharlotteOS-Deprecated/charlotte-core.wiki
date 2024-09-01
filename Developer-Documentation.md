## Adding Your Changes to the OS

If you want to contribute to the OS, fork the project, make your changes, and then push a pull request (PR) after verifying that everything is up-to-date and functioning properly.

## Building the OS from Source

To obtain the latest build of the OS, you need to build it from the source. Use the following commands:

For a release build (e.g., beta testing), use:
```
make build-x86_64-release
```

For a debug build, use:
```
make build-x86_64-debug
```

## Running in QEMU

To run the OS on real hardware, flash the ISO to a boot medium supported by your computer, and boot from it using your boot menu.

To run the debug version in QEMU, use:
```
make run-x86_64-debug
```

To run the release version in QEMU, use:
```
make run-x86_64-release
```

## Debugging

To debug Charlotte OS, first create a debug build. Then, start the virtual machine (VM) using:
```
make run-x86_64-debugprobe
```

Once the VM is running, start debugging with GDB by executing:
```
gdb charlotte_core/target/x86_64-unknown-none/debug/charlotte_core
```

In GDB, connect to the target by running:
```
target remote localhost:1234
c
```

You can then begin debugging with GDB.
