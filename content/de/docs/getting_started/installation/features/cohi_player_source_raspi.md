---
title: "cohi_player_source_raspi"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohi_player_source_raspi"
---

### Alternative: Installation oder Update mit dem Installer

Statt das vorbereitete Image zu verwenden, können Sie den COHI-Player auch mit dem Installer auf einem bereits vorhandenen Raspberry Pi OS (Trixie, mit Desktop) installieren. Öffnen Sie dazu ein Terminal und geben Sie ein:

```bash
wget https://raw.githubusercontent.com/CPG-Archive/COHI-Player-Universal/master/installer/cohi_player_setup.py
python3 cohi_player_setup.py
```

Starten Sie den Installer **nicht mit `sudo`**. Auf dem Raspberry Pi sind die systemweite Installation der Python-Pakete und das Kompilieren der C++-Tools bereits voreingestellt; die Option *osmo-fl2k-Treiber* kreuzen Sie nur für den fl2k-Dongle an. Die Bedeutung aller Optionen ist in der [README-Datei](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) im Abschnitt „Installation“ beschrieben.

**Update der COHI-Player-Software:** Doppelklick auf das Icon **COHI Update**. Falls es auf Ihrem Image noch fehlt, starten Sie den Installer wie oben. Kreuzen Sie nach jedem Update die Option *C++-Tools* wieder an, denn die C++-Tools müssen immer auf dem Raspberry Pi selbst kompiliert werden.

**Bei speziellen Fragen zur Software für den Raspberry Pi wenden Sie sich bitte an Claus Peter Gallenmiller: [E-Mail](mailto:cpg-radio@gmx.de).**
