# Experimental USB target change

This branch changes disk enumeration so that a separate disk with an ISO9660 signature can be offered as an installation target. Upstream already permits USB and removable disks generally; this change does not make a device visible to Linux if a driver or hardware issue prevents detection.

The installer checks the mounted `/cdrom` device against sysfs. When it resolves uniquely to a physical disk or a direct partition, that entire disk is excluded, and other ISO9660 disks may be selected. If identification fails, including for virtual or layered devices, the original ISO9660 exclusion remains. Existing CD-ROM, size, block-device and installation checks remain in place. This mechanism has not been validated on all boot configurations and should not be treated as a comprehensive safeguard against selecting installation media; verify target device identities before proceeding.

Based on upstream `5fddc5d025db2562bcfac42d4c1b508936ccfac8`; the disk module matches the one extracted from the official Proxmox VE 9.2-1 ISO. Upstream commit `2f4aa276e9c70a89da0996a0b855c1743426fd2f` introduced the broad ISO9660 filter to hide installer media.

The modified ISO was rebuilt locally from the official 9.2-1 ISO. The original SHA-256 was verified against the Proxmox download site, the patched module was extracted and compared, and the rebuilt image was checked for BIOS and UEFI boot entries. Simulated tests exercised direct disk, direct partition, unknown and loop-device source resolution. The rebuilt image has not been booted or tested on physical hardware. The HFS+ hybrid layout was omitted during remastering; BIOS and UEFI boot entries remain. Installing erases the selected target disks.

## Subsequent user test

A user booted the image and attempted installation to a separate USB drive. The installation failed when `/dev/sda` went offline during writes and `/dev/sda3` reported I/O errors; USB descriptor errors were also visible. The photographs do not establish which device generated those USB errors or the cause. No successful installation has been verified.
