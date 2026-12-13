# boot-to

Pick a disk to boot from next, one time only, and reboot into it.

The normal boot order never changes. The boot after next goes back to the usual default.

## Usage

| Command | What it does |
|---|---|
| `boot-to` | Choose a disk, confirm, reboot |
| `boot-to -n` | Choose a disk, but don't reboot now |
| `boot-to -l` | Only list the bootable disks |
| `boot-to -c` | Cancel the chosen next boot |

It asks for your sudo password if needed, also for `-l`.

With `-n`, the choice stays pending until the next reboot, whenever that is.
`boot-to -l` marks it with `[chosen for next boot]`; the running system is marked `[running now]`.

## What it lists

- Partitions that already have a UEFI boot entry.
- FAT partitions without an entry that contain `\EFI\BOOT\BOOTX64.EFI`, if they
  are EFI system partitions or on a USB disk. Unmounted ones are briefly mounted
  read-only to check.

## How it works

It sets the UEFI variable `BootNext` with `efibootmgr -n`. The firmware uses it
for one boot and clears it. `BootOrder` is not touched.

If the chosen disk has no firmware entry, boot-to creates one outside the boot
order. That entry stays afterwards. To remove it:

    efibootmgr                    # find its number, e.g. Boot0005
    sudo efibootmgr -b 0005 -B    # delete it

## Requirements

- A system booted in UEFI mode
- `python3`, `efibootmgr`, `whiptail`, `lsblk`, `sudo`, systemd

## Files

- Script: `~/.local/bin/boot-to`
