---
title: "Cohi-Player_LINUX"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohi_player_mini_linux"
---

## COHI-Player unter Linux installieren (Installer)

Der Installer `cohi_player_setup.py` richtet den COHI-Player auf Debian- bzw. Ubuntu-basierten Linux-PCs mit Desktop ein. Öffnen Sie ein Terminal und geben Sie ein:

```bash
wget https://raw.githubusercontent.com/CPG-Archive/COHI-Player-Universal/master/installer/cohi_player_setup.py
python3 cohi_player_setup.py
```

* Starten Sie den Installer als normaler Benutzer, **nicht mit `sudo`**; er fragt selbst nach Administratorrechten, wenn sie benötigt werden. Mit der Eingabetaste übernehmen Sie die Vorgaben.
* Im Fenster *COHI-Player Setup* wählen Sie im Block *COHI-Player* das Installationsverzeichnis (Standard `~/COHIRADIA`) und die Art der Python-Installation (auf dem PC ist eine eigene virtuelle Umgebung voreingestellt). Lassen Sie *Desktop-Icons* und *C++-Tools* angehakt. Die Option *osmo-fl2k-Treiber* kreuzen Sie nur an, wenn Sie den fl2k-Dongle verwenden.
* Im Block *Optionale Erweiterungen* können Sie Beispieldateien herunterladen und den AMWaveSynthPropagationSimulator mitinstallieren.
* Nach dem Klick auf *Installieren* liegen die Icons **COHI-Player**, **Config COHI** und **COHI Update** auf dem Desktop und im Startmenü. Zum Schluss bietet der Installer an, *Config COHI* für die Grundeinstellungen zu starten.

**Updates:** Doppelklick auf das Icon **COHI Update** (oder `python3 ~/COHIRADIA/cohi_player_setup.py --update`). Kreuzen Sie nach jedem Update die Option *C++-Tools* wieder an.

Eine manuelle Installation ohne Installer ist in der [README-Datei](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) im Abschnitt „Manual installation“ beschrieben. Die Leistungsfähigkeit auf einem PC hängt stark von der eingebauten CPU ab.

**Bei speziellen Fragen zum COHI-Player wenden Sie sich bitte an Claus Peter Gallenmiller: [E-Mail](mailto:cpg-radio@gmx.de).**
