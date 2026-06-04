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
CONFIG_FIXED_ROM_BOOTINFO=y
CONFIG_FIXED_ROM_BOOTINFO_ADDR=0x00008000
CONFIG_FIXED_ROM_PLATFORM_PROFILE_ADDR=0x00091000
CONFIG_FIXED_ROM_BOOT_COMPONENT_POST=y
```

`CONFIG_FIXED_ROM_BOOT_ADDR` is the physical address containing the 512-byte
payload.  The default is `0x000d0000`; avoid `0x000c0000` on normal QEMU PC
machines because it is commonly used by the VGA option ROM.

`CONFIG_FIXED_ROM_BOOTINFO` publishes a small table before the jump to
`0000:7c00`.  The default address is `0x8000`.

The current BootInfo layout is:

```c
struct fixed_rom_bootinfo {
    uint32_t magic;                 /* "BWI1" */
    uint16_t version;               /* 1 */
    uint16_t size;                  /* sizeof(struct fixed_rom_bootinfo) */
    uint32_t flags;                 /* enabled POST component bitmap */
    uint32_t payload_src;           /* fixed payload source address */
    uint32_t payload_dst;           /* usually 0x7c00 */
    uint32_t payload_size;          /* usually 512 */
    uint32_t platform_profile_addr; /* reserved frozen profile address */
    uint32_t platform_profile_size; /* 0 until profile blobs are added */
    uint32_t reserved[8];
};
```

`CONFIG_FIXED_ROM_PLATFORM_PROFILE_ADDR` reserves a stable address for a future
frozen platform profile blob.  The BootInfo table records that address so later
boot stages have one place to look once the profile grows beyond the compact
BootInfo header.

`CONFIG_FIXED_ROM_BOOT` is the master switch.  When it is disabled, SeaBIOS uses
its normal boot path.

`CONFIG_FIXED_ROM_BOOT_COMPONENT_POST` enters a teaching-oriented POST path
immediately after SeaBIOS interface initialization.  Individual stages can then
be enabled as needed:

```text
CONFIG_FIXED_ROM_BOOT_INIT_PLATFORM       base platform hardware
CONFIG_FIXED_ROM_BOOT_INIT_USB            USB
CONFIG_FIXED_ROM_BOOT_INIT_PS2            PS/2 keyboard and mouse controller
CONFIG_FIXED_ROM_BOOT_INIT_BLOCK          BIOS disk/block devices
CONFIG_FIXED_ROM_BOOT_INIT_LPT            parallel port
CONFIG_FIXED_ROM_BOOT_INIT_SERIAL         serial port
CONFIG_FIXED_ROM_BOOT_INIT_CBFS_PAYLOAD   CBFS payload
CONFIG_FIXED_ROM_BOOT_INIT_VGA            VGA console
CONFIG_FIXED_ROM_BOOT_RUN_OPTIONROMS      option ROM dispatch
CONFIG_FIXED_ROM_BOOT_RUN_BOOTMENU        interactive boot menu
CONFIG_FIXED_ROM_BOOT_FINALIZE_DEVICES    normal SeaBIOS boot finalization
```

With every component switch disabled, the POST path skips platform hardware
setup, PCI probing, device initialization, option ROM dispatch, boot device
preparation, and the interactive boot menu.  This assumes the payload is already
visible at `CONFIG_FIXED_ROM_BOOT_ADDR`.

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
fixed-rom-boot: componentized POST path
enter handle_19:
Publish fixed ROM BootInfo at 00008000 flags=00000001
Copy fixed ROM payload from 00090000 to 0000:7c00
Booting from 0000:7c00
```

Then the copied 512-byte payload owns the CPU, just like a normal boot sector
would after BIOS disk boot.
