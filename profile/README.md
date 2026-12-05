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

RC6 includes the Kokomo desktop and widgets, Clark’s Package Store, Konsole
with zsh and Fastfetch, KWallet’s service, and the applications shown below.
Package installation through Clark’s needs a permissions repair that is not
included in RC6. See the [installation notes and known issues](https://valparaiso-os.tech/docs/#kokomo-qa).

## Screenshots

Actual screenshots of features included in RC6.

### Clark’s Package Store

![Clark’s Package Store](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/clarks-search.png)

### Kokomo desktop and widgets

![Kokomo desktop and widgets](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/desktop.png)

### Konsole with zsh and Fastfetch

![Konsole with zsh and Fastfetch](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/konsole-fastfetch.png)

### Desktop controls

**Kokomo Start menu**

![Kokomo Start menu](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/start-menu.png)

**Login screen**

![Login screen](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/greeter.png)

**Lock screen**

![Lock screen](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/lock-screen.png)

### Wallet and applications

**KWallet service**

![KWallet service](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/wallet-password.png)

**KCalc**

![KCalc](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/kcalc-56.png)

**Kate**

![Kate](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/kate-saved.png)

**Dolphin**

![Dolphin](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/dolphin-after-unlock.png)

**Firefox**

![Firefox](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/firefox-https.png)

**Thunderbird**

![Thunderbird](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/thunderbird-first-run.png)

Kokomo logos and icons — Created By Tom Blanchard · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Build recipes and evidence

- [Kokomo source repository](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma)
- [Current graphical installer instructions](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/install-kokomo.md)
- [Fresh build and VM checks](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/desktop/kokomo-graphical-installer/docs/qa/fresh-build-2026-12-05.md)

The build repository is currently private; those source links require access.
The screenshots, ISO, checksum and installation page above are public.
