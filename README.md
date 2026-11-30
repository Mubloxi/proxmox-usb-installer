# Proxmox USB Edition (Experimental)

## Latest console and header update

The installed console banner now prefixes the standard Proxmox login message, retaining its management URL. An isolated UEFI virtual machine completed installation and displayed that banner and URL. The installer startup console also contains the banner, although its visibility throughout boot has not been verified. The web header update preserves the actual Proxmox version and appends “USB Edition”; it is a local cosmetic change and may be overwritten by a package upgrade. Cluster operation has not been tested. The version-specific ISO build uses the installer source from the 9.2-1 image; this repository also tracks newer upstream source, so these files are not byte-identical.

On a physical USB installation, PVE 9.2.2 had a measured startup of about four minutes; a separate SATA-backed server measured about 1 minute 53 seconds. These different machines are not a controlled comparison and do not demonstrate an improvement. The USB system has ext4 `noatime` and journald `SyncIntervalSec=1h`, which does not keep all logs in memory.

An independently modified Proxmox VE 9.2-1 installer intended to show a separate installation target that has an ISO9660 signature. This project is not affiliated with or endorsed by Proxmox.

## Download and use

Download the ISO from the repository's Releases page. Write it to a USB drive using Rufus in DD mode, then boot it and choose a **separate** target drive. Installation erases the selected target; verify its identity and size carefully.

Latest preview ISO: `proxmox-ve-9.2-usb-edition-latest.iso`  
SHA-256: `635ed25bee5f4e69d26017301f6a578f56551b6b1ac931a99996e45f3b4e2f77`

## What changed

Upstream already allows USB drives generally. Its disk enumeration excludes drives reporting ISO9660 to protect installer media. This version identifies the disk backing the mounted `/cdrom` when it is a physical disk or direct partition, excludes that disk, and allows other ISO9660 disks to be listed. If it cannot resolve the media disk, including layered and virtual devices, it retains the upstream ISO9660 filter. The change does not address a USB device that Linux itself cannot detect. Media exclusion has not been validated across all boot configurations; independently verify the target.

The code is in `Proxmox/Sys/Block.pm`; additional detail is in `USB-TARGET-INVESTIGATION.md`. This repository contains the installer source snapshot based on upstream commit `5fddc5d025db2562bcfac42d4c1b508936ccfac8`, with the experimental change. The source disk module matched the one extracted from the official 9.2-1 ISO. The ISO was remastered from that official ISO after its SHA-256 was verified. Its HFS+ hybrid layout was omitted during remastering.

## Verification status

The patched file was extracted from the rebuilt ISO and compared with the source. BIOS and UEFI boot entries were inspected, and simulated tests checked physical disk, partition, unknown and loop-device identification. A user booted the image and attempted a physical USB installation, but the installation failed as described below. No successful installation has been verified. This is experimental software: keep backups, verify the target drive, and do not rely on it to protect every boot-media configuration.

Upstream: https://github.com/proxmox/pve-installer  
Licensing and attribution: see `debian/copyright` and the notices in the source files.

## Reported hardware test

A user attempted installation and reported failure: the selected target appeared as `/dev/sda` but went offline during writes; `/dev/sda3` reported I/O errors and LVM initialization failed. USB descriptor errors `-110` and `-71` appeared around the failure. The photographs do not establish that the USB device reporting those descriptor errors was the target or identify the underlying cause. Installation onto USB is therefore **not verified**. The attempt may have erased or repartitioned the target. Troubleshoot the drive, connection, port and controller before retrying; do not use this image on a disk containing needed data.

## Physical installation update

A user reports that a different USB stick completed installation in about four hours and booted to the Proxmox web UI. The earlier Philips-stick attempts failed with USB disconnect/write errors. Installation time and durability have not been benchmarked, and results may vary by hardware.

## Proxmox USB Edition

Independent experimental project by [Mubloxi](https://github.com/Mubloxi). Discord: `mubloxi`.

Donations (verify the network and address before sending):

- Bitcoin: `bc1q56znh3ptafknppu9q0zqg02kfry4lmwwf5t83y`
- Solana: address pending confirmation.
- XRP: `rw9wLrxHnaQi91MJCAx4B5BbnqFaCCXXvn` (check whether the destination requires a tag)
- USDT on BNB Smart Chain (BEP20): `0x7FCBF41CF35259b466a7516Ec0ED32adAC9fF40f`

## Write reduction investigation

The performance preview ISO does not implement an hourly RAM log buffer; its package-unpacking change has not been benchmarked. Simply setting journald `SyncIntervalSec=1h` does not keep all writes in RAM, and other services and containers can write independently. A RAM-backed journal loses unsaved logs on power loss; an hourly export needs careful testing of rotation, reboot recovery, disk-full behavior, and duplicate or missing records. Container and VM disks contain user data and must not be treated as disposable cache. Benchmark the installer's phases on actual USB hardware before choosing a speed optimization.

An optional one-hour journal sync configuration is available in `contrib/usb-edition/`; it does not buffer all writes in RAM; the performance preview installs this setting automatically.

## Installer performance changes in source

The current source enables `dpkg --force-unsafe-io` during package unpacking and configuration for all installer targets. This can reduce synchronization overhead, but power loss or a crash during installation can corrupt files or leave packages in an inconsistent state. A newly installed system also receives `SyncIntervalSec=1h` for systemd-journald: this is not an hourly RAM buffer and does not stop other services, guests or journal writes. Existing installations are not changed. The performance changes are in the performance preview ISO. They have not been benchmarked or boot-tested; the earlier ISO does not include them.

## Root filesystem write reduction (source)

New PVE installations using ext4 get `noatime` on the root filesystem to avoid access-time updates on reads. Some applications rely on access times; this changes those semantics. It does not prevent other disk writes. This change is included in the branded preview ISO; the previous performance preview ISO does not include it. On a user's existing host, `/tmp` was already RAM-backed; no smaller tmpfs was added.

## Branding in the next image

The installer displays **Proxmox USB**, and new installations attempt to label the web browser tab, login dialog, and header as Proxmox USB / USB Edition. The modification is cosmetic and independent of Proxmox; package upgrades can overwrite the labels. New ext4 PVE roots use `noatime`. The earlier performance preview ISO does not contain these changes.

The branding-correction preview changes the ISO boot-menu labels and `PRODUCTLONG` metadata to “Proxmox VE 9.2 USB Edition.” Its 9.2-specific boot-menu inputs are under `contrib/usb-edition/`; preserve `PRODUCT`, `ISONAME`, release values, boot parameters and boot metadata when rebuilding. The menu text change is cosmetic and the preview remains untested on hardware.

The graphical installer also displays a visible `Proxmox VE 9.2 USB Edition` label below its original Proxmox banner. The original boot menu and graphical banner omissions were reported by a user; the corrected ISO contains both source changes. The original Proxmox branding is still present and upstream project identity is retained.

## VM boot verification

On server-1, the `v9.2-usb-graphical-fix-1` ISO was booted in a disposable BIOS VM with a disconnected virtual NIC and a blank virtual disk. The boot menu showed USB Edition, the graphical installer displayed its edition label, and the terminal installer showed its USB title. Both installer modes reached the license screen. The original Proxmox banner and boot background remain visible. Nested hardware virtualization was unavailable in the test VM and produced an installer warning. No installation was performed, and UEFI boot, installed web branding, physical USB installation and performance remain unverified for this build.

## More visible branding preview

The graphical installer has a large USB Edition strip beneath the original Proxmox banner; the boot theme and terminal installer also show the edition name. The installed web interface is configured to use stronger labels; those changes can be overwritten by package updates.

The ISO was verified by checksum and booted in a BIOS VM on server-1. The boot menu and both installer interfaces were visually checked. The VM showed a nested-virtualization warning; no installation was performed. The UEFI boot menu and graphical installer were also checked in the VM with Secure Boot disabled. Secure Boot, the installed web interface, physical USB installation and speed are not verified for this new build. The original upstream Proxmox logo and license notices remain.
