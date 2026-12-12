---
title: "cohi_player_config"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohi_player_config"
---

## Konfiguration des COHI-Players

Die drei Grundeinstellungen – **Ausgabe-Hardware** (STEMLAB, fl2k, smiSDR/parlioSDR), **Betriebsart** (COHI-Player, COHI-Stream oder COHI-Player+Stream) und **Displaygröße** – lassen sich am einfachsten mit dem grafischen Konfigurationswerkzeug einstellen. Es ist touch-tauglich und auch auf dem 3,5"-Display bedienbar. Nach einer Installation mit dem Installer starten Sie es über das Icon **Config COHI**. Sonst starten Sie es im Programmverzeichnis des COHI-Players (nach einer Installation mit dem Installer `~/COHIRADIA/COHI-Player`; mit virtueller Umgebung dann `~/COHIRADIA/venv/bin/python` statt `python3`):

```bash
python3 cohi_config_gui.py
```

Alternativ gibt es eine Terminal-Version mit nummerierten Menüs, in der zusätzlich die Sprache (Deutsch/Englisch) gewählt werden kann:

```bash
python3 cohi_config_setup.py
```

Alle weiteren Einstellungen (z. B. die Verzeichnisse mit den wav-Aufzeichnungen, die Sprache oder das Herunterfahren des Computers beim Beenden) stehen in der Datei `config_sdr.yaml` im Programmverzeichnis und sind dort kommentiert. Änderungen werden nach einem Neustart des Programms wirksam. Die Senderliste für die Webradio-Streams kann direkt im Programm geladen, bearbeitet und gespeichert werden; neben CSV-Listen werden auch erweiterte M3U-Listen mit Sendern und Playlists unterstützt.

Ein STEMLAB wird im lokalen Netzwerk automatisch gefunden; alternativ kann seine IP-Adresse in `config_sdr.yaml` eingetragen werden.

Details zu allen Einstellungen, zur Bedienung und zur Fehlersuche finden Sie in der [Bedienungsanleitung (README)](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md).
