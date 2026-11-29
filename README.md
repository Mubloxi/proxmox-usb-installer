# Proxmox VE USB Target Installer (Experimental)

An independently modified Proxmox VE 9.2-1 installer intended to show a separate installation target that has an ISO9660 signature. This project is not affiliated with or endorsed by Proxmox.

## Download and use

Download the ISO from the repository's Releases page. Write it to a USB drive using Rufus in DD mode, then boot it and choose a **separate** target drive. Installation erases the selected target; verify its identity and size carefully.

ISO: `proxmox-ve-9.2-usb-target-experimental.iso`  
SHA-256: `99a8f729275a10f671447ecff4c9853180146e3670c01272c3a8bb65e7469c82`

## What changed

Upstream already allows USB drives generally. Its disk enumeration excludes drives reporting ISO9660 to protect installer media. This version identifies the disk backing the mounted `/cdrom` when it is a physical disk or direct partition, excludes that disk, and allows other ISO9660 disks to be listed. If it cannot resolve the media disk, including layered and virtual devices, it retains the upstream ISO9660 filter. The change does not address a USB device that Linux itself cannot detect. Media exclusion has not been validated across all boot configurations; independently verify the target.

The code is in `Proxmox/Sys/Block.pm`; additional detail is in `USB-TARGET-INVESTIGATION.md`. This repository contains the installer source snapshot based on upstream commit `5fddc5d025db2562bcfac42d4c1b508936ccfac8`, with the experimental change. The source disk module matched the one extracted from the official 9.2-1 ISO. The ISO was remastered from that official ISO after its SHA-256 was verified. Its HFS+ hybrid layout was omitted during remastering.

## Verification status

The patched file was extracted from the rebuilt ISO and compared with the source. BIOS and UEFI boot entries were inspected, and simulated tests checked physical disk, partition, unknown and loop-device identification. A user booted the image and attempted a physical USB installation, but the installation failed as described below. No successful installation has been verified. This is experimental software: keep backups, verify the target drive, and do not rely on it to protect every boot-media configuration.

Upstream: https://github.com/proxmox/pve-installer  
Licensing and attribution: see `debian/copyright` and the notices in the source files.

## Reported hardware test

A user attempted installation and reported failure: the selected target appeared as `/dev/sda` but went offline during writes; `/dev/sda3` reported I/O errors and LVM initialization failed. USB descriptor errors `-110` and `-71` appeared around the failure. The photographs do not establish that the USB device reporting those descriptor errors was the target or identify the underlying cause. Installation onto USB is therefore **not verified**. The attempt may have erased or repartitioned the target. Troubleshoot the drive, connection, port and controller before retrying; do not use this image on a disk containing needed data.
