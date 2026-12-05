# Kokomo OS

Kokomo is an experimental KDE Plasma desktop edition of OpenIndiana, with its
own theme, graphical installer and Clark’s Package Store for IPS packages.

## Try the graphical preview

[Download Kokomo RC6](https://valparaiso-os.tech/downloads/Kokomo-Plasma-graphical-20261205-rc6-amd64.iso)
· [SHA-256 checksum](https://valparaiso-os.tech/downloads/Kokomo-Plasma-graphical-20261205-rc6-amd64.iso.sha256)
· [Simple installation steps and known issues](https://valparaiso-os.tech/docs/#kokomo-qa)

The December 5, 2026 image includes the supplied Kokomo boot artwork and a
graphical offline installer. Fresh BIOS and UEFI installations completed and
booted from their installed disks. The standard Kokomo download link serves
this same updated image. Use a disposable VM with a blank disk and Secure Boot off.

![Actual RC6 BIOS boot screen](https://valparaiso-os.tech/downloads/Kokomo-graphical-20261205-rc6-boot-bios.png)

This is a preview, not a completed release. Clark’s can incorrectly report
offline, its Thunderbird installation flow remains unverified, the system
monitor may touch the calendar, and KWallet and password lock/unlock need
acceptance testing. PIN login, TPM2, Secure Boot, physical hardware and
accessibility are not qualified.

## Build recipes and evidence

- [Kokomo source repository](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma)
- [Current graphical installer instructions](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/install-kokomo.md)
- [Fresh build and VM checks](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/qa/fresh-build-2026-12-05.md)

The build repository is currently private; those source links require access.
The ISO, checksum and installation page above are public.
