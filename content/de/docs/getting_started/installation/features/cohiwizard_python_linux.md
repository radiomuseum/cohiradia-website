---
title: "cohiwizard_python_linux"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_python_linux"
---

## COHIWizard unter Linux installieren

Getestet wurde die Installation mit Debian 12 und 13 auf x86_64-PCs. Benötigt wird das System-Python 3.10 – 3.13.

1. Öffnen Sie ein Terminal, laden Sie das Setup-Tool herunter und starten Sie es:

```bash
wget https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.py
python3 cohi_setup.py
```

2. Das Setup-Tool fragt nach dem Installationsverzeichnis (Standard `~/COHIWizard`), richtet eine virtuelle Python-Umgebung ein, installiert die Python-Pakete und öffnet das Fenster *COHIWizard setup*.
3. Wählen Sie die Module und Gerätetreiber aus (empfohlen: Universal-Treiber) und klicken Sie auf *Install / apply changes*. Fehlende Systempakete (python3-venv, ffmpeg, osmo-fl2k, udev-Regeln für den fl2k-Dongle und den ADALM2000) installiert das Setup-Tool nach einer Rückfrage mit apt; die Administratorrechte werden dabei über sudo bzw. pkexec abgefragt.
4. Gestartet wird der COHIWizard über den Menüeintrag *COHIWizard* oder mit `COHIWizard.sh` im Installationsverzeichnis.

**Updates, zusätzliche Module oder Treiber:** `COHIWizard_setup.sh` im Installationsverzeichnis starten oder im COHIWizard das Menü *Setup → Install / remove modules and drivers ...* verwenden. Ohne grafische Oberfläche lässt sich das Setup-Tool auch auf der Kommandozeile bedienen (`python3 cohi_setup.py --help`).

Details finden Sie im [Benutzerhandbuch v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (englisch).
