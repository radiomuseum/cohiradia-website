---
title: "bom_fl2k"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein bom_fl2k"
---

<br/>

#### Signal converter: OSMO fl2k dongle

| Part | Specification | Note |
|---|---|---|
| fl2k dongle | USB 3.0 to VGA adapter with **Fresco Logic FL2000** chip | used by the COHIRADIA team: [Reichelt](https://www.reichelt.de/de/de/shop/produkt/adapterkabel_usb_3_0_stecker_vga_buchse_schwarz-287335) or [Amazon](https://www.amazon.de/dp/B00XPUS4FK); check the chip before buying |
| RF output | male VGA plug, solder a BNC or SMA socket to **pin 1** (red channel, see [Osmocom Wiki](https://osmocom.org/projects/osmo-fl2k/wiki)), ground e.g. to pin 6 | self-made; alternatively a cut VGA cable. There is no standard part for this yet |
{.bom-table}
