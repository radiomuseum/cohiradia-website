---
title: "cohiwizard_python_raspi"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_python_raspi"
---

## COHIWizard auf dem Raspberry Pi 5 installieren

Das vorbereitete Raspberry-Pi-Image enthält das Betriebssystem und den COHI-Player, **der COHIWizard ist darauf jedoch nicht vorinstalliert**. Er wird nach dem ersten Hochfahren mit dem Setup-Tool direkt auf dem Raspberry Pi installiert (getestet auf dem Raspberry Pi 5 mit Debian 13 Trixie). Der Raspberry Pi 4 ist für den COHIWizard nicht geeignet.

1. Verbinden Sie den Raspberry Pi mit dem Internet (LAN empfohlen) und öffnen Sie ein Terminal.
2. Laden Sie das Setup-Tool herunter und starten Sie es:

```bash
wget https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.py
python3 cohi_setup.py
```

3. Wählen Sie im Fenster *COHIWizard setup* die Module und Gerätetreiber aus (empfohlen: Universal-Treiber) und klicken Sie auf *Install / apply changes*. Module, die Sie nicht benötigen, können Sie weglassen; das spart Ressourcen. Auf dem Raspberry Pi übersetzt das Setup-Tool die C++-Bibliotheken der Universal-Treiber selbst (g++ und make werden dazu nach Rückfrage installiert). Das dauert länger als auf einem PC.
4. **Oberfläche (Skin) einstellen:** Die Standardoberfläche Skin 5 ist für PC-Bildschirme gedacht. Auf dem Raspberry Pi verwenden Sie bitte Skin 2 oder 3. Am 7"-Display wählt der COHIWizard Skin 2 automatisch. Bei einem größeren Monitor tragen Sie in der Datei `config_wizard.yaml` (im Unterverzeichnis `sources` des Installationsverzeichnisses) `skinindex: 2` bzw. `skinindex: 3` ein; soll am 7"-Display Skin 3 statt Skin 2 erscheinen, setzen Sie zusätzlich `autoskin: false`.

Der COHI-Player bleibt auf dem Image weiterhin installiert und kann alternativ genutzt werden. Details zum COHIWizard finden Sie im [Benutzerhandbuch v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (englisch).
