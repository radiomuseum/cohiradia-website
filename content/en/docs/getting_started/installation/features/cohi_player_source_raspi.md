---
title: "cohi_player_source_raspi"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohi_player_source_raspi"
---

### Alternative: installation or update with the installer

Instead of using the prepared image, you can also install the COHI-Player with the installer on an existing Raspberry Pi OS (Trixie, with desktop). Open a terminal and enter:

```bash
wget https://raw.githubusercontent.com/CPG-Archive/COHI-Player-Universal/master/installer/cohi_player_setup.py
python3 cohi_player_setup.py
```

Do **not** start the installer with `sudo`. On the Raspberry Pi the system-wide installation of the Python packages and the compilation of the C++ tools are already preset; tick the option *osmo-fl2k driver* only for the fl2k dongle. All options are explained in the section "Installation" of the [README file](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md).

**Updating the COHI-Player software:** double-click the icon **COHI Update**. If it is still missing on your image, start the installer as above. Tick the option *C++ tools* again after every update, because the C++ tools must always be compiled on the Raspberry Pi itself.

**For special questions concerning the software for Raspberry Pi please contact Claus Peter Gallenmiller [email](mailto:cpg-radio@gmx.de).**
