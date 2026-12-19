---
title: "fl2k_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein fl2k_windows"
---

## Connecting the fl2k dongle (Windows)

**Plug the OSMO fl2k dongle into a USB 3.0 port now, before installing the software.** Under Windows the dongle needs a libusb driver. It is set up with the tool [Zadig](https://zadig.akeo.ie/), which the setup tool offers and starts when an fl2k driver is installed (see step 2). Zadig only finds devices that are plugged in, however. If the dongle is not connected during the installation, you have to start Zadig again later (COHIWizard offers this as soon as it cannot open the dongle).

**Please do not install the driver supplied with the adapter, it does not work with COHIWizard.**

**ATTENTION**: Only adapters with the Fresco Logic FL2000 chip are suitable. Please observe the (not entirely up-to-date) notes on the [Osmocom Wiki](https://osmocom.org/projects/osmo-fl2k/wiki), since this chip is no longer manufactured and adapters with other chips are increasingly being sold. Please keep this in mind when buying the adapter, otherwise the result will be negative!
