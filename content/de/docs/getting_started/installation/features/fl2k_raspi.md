---
title: "fl2k_raspi"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein fl2k_raspi"
---

## fl2k-Dongle anschließen

Wenn die SD-Karte im Raspberry Pi steckt, schließen Sie die Peripherie an. **Stecken Sie den OSMO fl2k-Dongle an einen USB-3.0-Port (blau) des Raspberry Pi.** Eine eigene Treiberinstallation ist nicht nötig, die benötigte Software (osmo-fl2k) ist im vorbereiteten Image bereits enthalten.

Hinweis: Die Betriebsart COHI-Player+Stream ist mit dem fl2k-Dongle nur auf dem Raspberry Pi 5 möglich (Details siehe [Dokumentation → Software](/de/docs/documentation/software/#cohi-player)).

**ACHTUNG**: Nur Adapter mit dem Fresco Logic FL2000 Chip sind geeignet, bitte die (auch nicht mehr ganz aktuellen) Hinweise auf der [Osmocom-Wiki](https://osmocom.org/projects/osmo-fl2k/wiki) zu beachten, da dieser Chip nicht mehr hergestellt wird, und daher zunehmend Adapter mit anderen Chips verkauft werden. Bitte dies bei der Beschaffung des Adapters also zu beachten, sonst ist das Ergebnis negativ!
