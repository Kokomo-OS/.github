# Kokomo OS

Kokomo is a KDE Plasma desktop edition of OpenIndiana, with its own theme,
graphical installer and Clark’s Package Store for IPS packages.

## Try the live desktop

[Download live USB image](https://valparaiso-os.tech/downloads/Kokomo-Plasma-live-20261206-rc5-amd64.img) · [USB checksum](https://valparaiso-os.tech/downloads/Kokomo-Plasma-live-20261206-rc5-amd64.img.sha256)

[Live ISO for DVD or VM](https://valparaiso-os.tech/downloads/Kokomo-Plasma-live-20261206-rc5-amd64.iso) · [ISO checksum](https://valparaiso-os.tech/downloads/Kokomo-Plasma-live-20261206-rc5-amd64.iso.sha256)

The desktop includes Kokomo wallpapers, a Roman-numeral clock, calendar and
system monitor. Konsole uses zsh and colorful Kokomo Fastfetch. KWallet provides
credential storage, alongside Dolphin, Kate, KCalc and Firefox.

**Wi-Fi compatibility:** Not all Wi-Fi adapters have working drivers. When
installing on a physical computer, you may need a wired Ethernet connection for
network access. The desktop installation itself can run offline from the image.

## Create a live USB

1. Download the `.img` file and its checksum. Verify the SHA-256 value with
   `sha256sum` on Linux, `digest -a sha256` on OpenIndiana, or `Get-FileHash` in PowerShell.
2. Use an **8 GB or larger USB drive**. In balenaEtcher select the `.img` file,
   check the target drive's model and size, then flash it. **This erases that drive.**
3. Wait for validation and safely eject it. Boot your computer from USB in
   **UEFI mode with Secure Boot disabled**. Accept default English if asked.
4. The Kokomo desktop opens. Keep the USB connected. Files in the live session
   disappear after shutdown; save anything you want to keep to another drive.
5. To install, open the application menu and search **Install Kokomo**.
   Installation requires one blank disk of at least 64 GB and erases that disk.

[Full instructions](https://valparaiso-os.tech/docs/#kokomo-qa)
· [Feedback and bug reports](https://github.com/Kokomo-OS/feedback)

## Screenshots

Live USB desktop:

![Kokomo live desktop](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/live-2026-12-06/desktop.png)

Application captures below use the included RC6 desktop runtime.

### Clark’s Package Store

![Clark’s Package Store](https://raw.githubusercontent.com/Kokomo-OS/.github/main/profile/screenshots/rc6/clarks-search.png)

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

## Source and documentation

- [Kokomo source repository](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma)
- [Current graphical installer instructions](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/install-kokomo.md)
- [Build recipes](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/build-and-install.md)
