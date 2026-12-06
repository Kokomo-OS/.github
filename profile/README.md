# Kokomo OS

Kokomo is an experimental KDE Plasma desktop edition of OpenIndiana, with its
own theme, graphical installer and Clark’s Package Store for IPS packages.

## Try the graphical preview

[Download Kokomo RC6](https://valparaiso-os.tech/downloads/Kokomo-Plasma-graphical-20261205-rc6-amd64.iso)
· [SHA-256 checksum](https://valparaiso-os.tech/downloads/Kokomo-Plasma-graphical-20261205-rc6-amd64.iso.sha256)
· [Create a bootable USB](#create-a-bootable-usb)
· [Installation guide](https://valparaiso-os.tech/docs/#kokomo-qa)
· [Feedback and bug reports](https://github.com/Kokomo-OS/feedback)

RC6 includes a graphical offline installer and Kokomo boot artwork for BIOS
and UEFI.

![Actual RC6 BIOS boot screen](https://valparaiso-os.tech/downloads/Kokomo-graphical-20261205-rc6-boot-bios.png)

The desktop includes Kokomo wallpapers, a Roman-numeral clock, calendar and
system monitor. Clark’s Package Store browses OpenIndiana IPS packages.
Konsole includes zsh and the colorful Kokomo Fastfetch logo. KWallet provides
credential storage, alongside Dolphin, Kate, KCalc, Firefox and Thunderbird.

## Create a bootable USB

Use an **8 GB or larger USB drive**. **Flashing erases everything on the selected
USB drive.** Back it up first and check its model and capacity before continuing.

### 1. Convert the ISO to a USB image

Run this step on OpenIndiana (an OpenIndiana VM also works). Keep at least
12 GB free in your home directory. Download the RC6 ISO and its checksum using
the links above, and place both files in your Downloads folder.

Open a terminal and run:

```sh
cd ~/Downloads
ISO=Kokomo-Plasma-graphical-20261205-rc6-amd64.iso
/usr/bin/digest -a sha256 "$ISO"
cat "$ISO.sha256"
```

The two SHA-256 values must match. If they differ, download the ISO again
before continuing.

Install OpenIndiana’s USB image tool and convert the ISO:

```sh
sudo pkg install install/distribution-constructor
USB_WORK=$(mktemp -d "$HOME/kokomo-usb.XXXXXX")
sudo /usr/bin/usbgen "$PWD/$ISO" "$PWD/Kokomo-RC6-usb.img" "$USB_WORK"
```

Wait for the command to finish successfully. `Kokomo-RC6-usb.img` is the file
to flash. If you used a VM for conversion, copy that file back to your host
computer first.

### 2. Flash the USB image

1. Install [balenaEtcher](https://etcher.balena.io/) on Windows, macOS or Linux.
2. Insert the USB drive. In Etcher, choose **Flash from file** and select
   **Kokomo-RC6-usb.img**.
3. Choose **Select target**. Check the drive’s model and capacity, then click
   **Flash**. Wait for writing and validation to finish.
4. Safely eject the drive, then plug it into the x86-64 PC you want to boot.
5. Restart the PC, open its one-time boot menu and select the USB drive.
   The boot-menu key depends on your PC. Use UEFI mode with Secure Boot disabled.
6. Follow the Kokomo graphical installer. Check the destination disk carefully
   before confirming installation.

The conversion uses [OpenIndiana’s usbgen](https://github.com/OpenIndiana/slim_source/blob/oi/hipster/usr/src/cmd/install-tools/usbgen)
to create the USB partitions and BIOS/UEFI boot files. Select the converted
`.img` file in Etcher, rather than the original DVD ISO.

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

## Source and documentation

- [Kokomo source repository](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma)
- [Current graphical installer instructions](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/install-kokomo.md)
- [Build recipes](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/build-and-install.md)
