---
title: "cohiwizard_python_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_python_windows"
---

## COHIWizard für Windows 10/11 mit vorhandenem Python installieren

Diese Variante ist eine Alternative zum Installer, wenn Sie ein bereits installiertes Python verwenden möchten.

1. Laden Sie [`cohi_setup.bat`](https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.bat) herunter und starten Sie die Datei mit einem Doppelklick.
2. Sie sucht ein installiertes Python 3.10 – 3.13 (wird keines gefunden, installiert sie Python 3.10.11 für den aktuellen Benutzer), lädt das aktuelle Setup-Tool `cohi_setup.py` von GitHub und startet es.
3. Das Setup-Tool richtet eine virtuelle Python-Umgebung ein und installiert die Python-Pakete. Das kann einige Zeit dauern.
4. Im Fenster *COHIWizard setup* wählen Sie die Module und Gerätetreiber aus (empfohlen: Universal-Treiber) und klicken auf *Install / apply changes*. Externe Software für die gewählten Treiber (ffmpeg, osmo-fl2k und Zadig, libm2k) wird nach einer Rückfrage mitinstalliert.

**Updates, zusätzliche Module oder Treiber:** Im COHIWizard das Menü *Setup → Install / remove modules and drivers ...* verwenden (empfohlen), oder `COHIWizard_setup.bat` im Installationsverzeichnis starten.

Details finden Sie im [Benutzerhandbuch v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (englisch).
