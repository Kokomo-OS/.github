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

Desktop acceptance confirmed Clark’s dedicated storefront icon, Konsole with
zsh/Fastfetch, KWallet service use, password unlock, KCalc, Kate, Dolphin and
Firefox. A real Thunderbird installation passed after repairing the account’s
rights-profile order (source commit `a723e5f`). **That repair is not in RC6.**

This remains a preview. Store Home/offline status, the stale panel clock,
missing Milou, lock keyboard shortcuts and theme/widget integration still need
work. Start → Session → Lock and password unlock work; KWallet Manager is absent.
PIN login, TPM2, Secure Boot, physical hardware and accessibility are not qualified.
See the [acceptance report and genuine screenshot gallery](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/qa/desktop-acceptance-2026-12-05.md) (repository access required).

## Build recipes and evidence

- [Kokomo source repository](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma)
- [Current graphical installer instructions](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/install-kokomo.md)
- [Fresh build and VM checks](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/qa/fresh-build-2026-12-05.md)

The build repository is currently private; those source links require access.
The ISO, checksum and installation page above are public.
