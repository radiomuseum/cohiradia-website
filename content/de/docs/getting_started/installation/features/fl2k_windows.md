---
title: "fl2k_windows"
nav_exclude: true
_build:
  list: never
  render: always
---

## fl2k-Dongle anschließen (Windows)

**Stecken Sie den OSMO fl2k-Dongle schon jetzt, vor der Installation der Software, an einen USB-3.0-Port.** Unter Windows benötigt der Dongle den Treiber **WinUSB**. Ihn richtet das Hilfsprogramm [Zadig](https://zadig.akeo.ie/) ein, das das Setup-Tool bei der Installation eines fl2k-Treibers anbietet und startet. Zadig findet aber nur Geräte, die angesteckt sind. Ist der Dongle bei der Installation noch nicht angeschlossen, müssen Sie Zadig später nochmals starten (der COHIWizard bietet das an, sobald er den Dongle nicht öffnen kann).

**Bitte nicht den mitgelieferten Treiber des Adapters installieren, dieser funktioniert mit dem COHIWizard nicht.**

Wenn Zadig während der Software-Installation startet: Wählen Sie *Options → List All Devices*, dann das Gerät mit der USB-ID **1D5C 2000**, als Treiber *WinUSB*, und klicken Sie auf *Install Driver* (bzw. *Replace Driver*).

**ACHTUNG**: Nur Adapter mit dem Fresco Logic FL2000 Chip sind geeignet, bitte die (auch nicht mehr ganz aktuellen) Hinweise auf der [Osmocom-Wiki](https://osmocom.org/projects/osmo-fl2k/wiki) zu beachten, da dieser Chip nicht mehr hergestellt wird, und daher zunehmend Adapter mit anderen Chips verkauft werden. Bitte dies bei der Beschaffung des Adapters also zu beachten, sonst ist das Ergebnis negativ!
