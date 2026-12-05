---
title: "fl2k_zadig_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein fl2k_zadig_windows"
---

### Treiber für den fl2k-Dongle mit Zadig einrichten

Während der Installation eines fl2k-Treibers bietet das Setup-Tool an, Zadig herunterzuladen und zu starten. Gehen Sie in Zadig so vor:

1. *Options → List All Devices* wählen.
2. In der Geräteliste den Dongle mit der USB-ID **1D5C 2000** auswählen.
3. Als Treiber **libusb-win32** einstellen und auf *Install Driver* (bzw. *Replace Driver*) klicken.

Das COHIRADIA-Team verwendet den Treiber libusb-win32. Der COHIWizard erkennt auch die Treiber WinUSB und libusbK; damit liegen aber noch keine eigenen Erfahrungen vor.

Falls der Dongle bei der Installation noch nicht angesteckt war oder Sie Zadig übersprungen haben: Der COHIWizard bietet Zadig erneut an, sobald er den Dongle nicht öffnen kann.
