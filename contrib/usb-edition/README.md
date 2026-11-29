# Proxmox USB Edition: optional journal setting

This optional systemd journal drop-in changes the synchronization interval for non-critical journal messages to one hour. It does **not** keep the journal exclusively in RAM or guarantee hourly-only writes. Critical messages may sync immediately. Other logging services, containers, VMs, databases and Proxmox services write independently. Logs may be lost after a power failure; use a remote log destination if retaining them matters.

To enable on an existing host, create `/etc/systemd/journald.conf.d/`, copy `90-usb-edition.conf` into it, and restart `systemd-journald`. To undo, remove that file and restart the service. Check existing journal and syslog configuration first. This setting does not accelerate installer package extraction and is installed automatically by the performance preview ISO but not the earlier ISO. No physical performance or endurance measurements have been made.

`SyncIntervalSec` documentation: https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html
