# Kokomo OS

Kokomo is an experimental KDE Plasma desktop edition of OpenIndiana. It aims to
bring OpenIndiana's illumos kernel and IPS package management together with a
Kokomo-branded Plasma desktop, Konsole, and Clark’s Package Store.

## Project status

Kokomo is in active development. The source and build repository is currently
private, so the linked source and technical documents require organization
access. The current downloadable QA image is an older build and does not include
every current branding and package-store change. A new local test ISO reaches the text installer in BIOS, but its UEFI boot
stalls at the OpenIndiana version banner; it has not passed a fresh installation
and desktop acceptance run. See the [release checklist](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/DEFINITION_OF_DONE.md)
before testing an image.

## Source and documentation

- [Kokomo source and build recipes](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma)
- [Simple installation guide](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/install-kokomo.md)
- [Build guide](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/build-and-install.md)
- [Latest QA record](https://github.com/Kokomo-OS/Kokomo-illumos-kde-plasma/blob/main/docs/qa/last-test-2026-12-04.md)

Kokomo is not a production or Secure Boot release. PIN login and TPM2-backed
login are not included. Hardware support and the complete install workflow are
still being tested. Do not rely on an older QA ISO as proof that current source
changes are present.
