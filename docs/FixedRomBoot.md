# Fixed ROM Boot Experiment

This branch adds an educational boot path for studying the firmware-to-bootloader
handoff without walking BIOS boot devices.

When `CONFIG_FIXED_ROM_BOOT` is enabled, INT 19h no longer iterates floppy,
hard disk, CD-ROM, CBFS, or BEV boot entries.  Instead, SeaBIOS copies 512 bytes
from a fixed physical ROM address to `0x7c00`, then jumps directly to
`0000:7c00`.

## Configuration

Enable:

```text
CONFIG_FIXED_ROM_BOOT=y
CONFIG_FIXED_ROM_BOOT_ADDR=0x000d0000
CONFIG_FIXED_ROM_BOOT_MINIMAL_POST=y
```

`CONFIG_FIXED_ROM_BOOT_ADDR` is the physical address containing the 512-byte
payload.  The default is `0x000d0000`; avoid `0x000c0000` on normal QEMU PC
machines because it is commonly used by the VGA option ROM.

`CONFIG_FIXED_ROM_BOOT_MINIMAL_POST` skips SeaBIOS device initialization,
option ROM dispatch, and the interactive boot menu.  This assumes the payload is
already visible at `CONFIG_FIXED_ROM_BOOT_ADDR`.

## Build

On Ubuntu 24.04, SeaBIOS may need `python` to resolve to Python 3.  Build with:

```bash
make defconfig
make olddefconfig
make PYTHON=python3 -j$(nproc)
```

The output BIOS is:

```text
out/bios.bin
```

## Runtime Behavior

The fixed path prints:

```text
Booting fixed ROM payload from 000d0000 to 0000:7c00...
Booting from 0000:7c00
```

Then the copied 512-byte payload owns the CPU, just like a normal boot sector
would after BIOS disk boot.
