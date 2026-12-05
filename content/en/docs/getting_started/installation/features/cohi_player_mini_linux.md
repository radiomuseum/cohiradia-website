---
title: "Cohi-Player_LINUX"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohi_player_mini_linux"
---

## Installing the COHI-Player on Linux (installer)

The installer `cohi_player_setup.py` sets up the COHI-Player on Debian or Ubuntu based Linux PCs with a desktop. Open a terminal and enter:

```bash
wget https://raw.githubusercontent.com/CPG-Archive/COHI-Player-Universal/master/installer/cohi_player_setup.py
python3 cohi_player_setup.py
```

* Start the installer as a normal user, **not with `sudo`**; it asks for administrator rights itself when they are needed. Press Enter to accept the defaults.
* In the window *COHI-Player Setup*, block *COHI-Player*, choose the installation directory (default `~/COHIRADIA`) and the kind of Python installation (on a PC an own virtual environment is preset). Keep *Desktop icons* and *C++ tools* ticked. Tick the option *osmo-fl2k driver* only if you use the fl2k dongle.
* In the block *Optional extensions* you can download sample files and also install the AMWaveSynthPropagationSimulator.
* After clicking *Install* the icons **COHI-Player**, **Config COHI** and **COHI Update** are on the desktop and in the start menu. At the end the installer offers to start *Config COHI* for the basic settings.

**Updates:** double-click the icon **COHI Update** (or `python3 ~/COHIRADIA/cohi_player_setup.py --update`). Tick the option *C++ tools* again after every update.

A manual installation without the installer is described in the section "Manual installation" of the [README file](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md). Performance on a PC depends heavily on the installed CPU.

**For special questions concerning the COHI-Player please contact Claus Peter Gallenmiller [email](mailto:cpg-radio@gmx.de).**
