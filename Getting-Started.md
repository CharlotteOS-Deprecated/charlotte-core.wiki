# Getting Started

This guide will walk you through the initial setup and building Charlotte OS from source. Ensure you have the necessary tools and environment ready before proceeding.

## Prerequisites

To build Charlotte OS from source, you will need:

- **Rust Toolchain**: Installed via `rustup`. Visit [Rust's official site](https://www.rust-lang.org/tools/install) for installation instructions.
- **NASM**: The Netwide Assembler, a disassembler and assembler for the Intel x86 architecture. [NASM Download Page](https://www.nasm.us/).
- **QEMU**: A generic and open-source machine emulator and virtualizer. [QEMU Download Instructions](https://www.qemu.org/download/).

## Optional

- **KVM**: For Linux users, if you wish to use KVM to accelerate emulation, ensure that virtualization is enabled in your BIOS/UEFI settings.

## Building Charlotte OS

Once you have the prerequisites installed, you can build Charlotte OS by running the following command in your terminal:

```bash
make build-x86_64-release
```

This command will compile the OS for a 64-bit x86 architecture in release mode.

## Next Steps

After building Charlotte OS, you can proceed to run it in QEMU or on real hardware.