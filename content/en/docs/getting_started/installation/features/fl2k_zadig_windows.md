---
title: "fl2k_zadig_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein fl2k_zadig_windows"
---

### Setting up the driver for the fl2k dongle with Zadig

During the installation of an fl2k driver the setup tool offers to download and start Zadig. Proceed in Zadig as follows:

1. Select *Options → List All Devices*.
2. Select the dongle with the USB ID **1D5C 2000** in the device list.
3. Choose the driver **libusb-win32** and click *Install Driver* (or *Replace Driver*).

The COHIRADIA team uses the libusb-win32 driver. COHIWizard also recognizes the drivers WinUSB and libusbK, but there is no own experience with them yet.

If the dongle was not plugged in during the installation or you skipped Zadig: COHIWizard offers Zadig again as soon as it cannot open the dongle.
