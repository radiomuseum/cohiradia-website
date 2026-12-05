---
title: "cohiwizard_python_raspi"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_python_raspi"
---

## Installing COHIWizard on the Raspberry Pi 5

The prepared Raspberry Pi image contains the operating system and the COHI-Player, **but COHIWizard is not pre-installed**. After the first boot it is installed with the setup tool directly on the Raspberry Pi (tested on the Raspberry Pi 5 with Debian 13 Trixie). The Raspberry Pi 4 is not suitable for COHIWizard.

1. Connect the Raspberry Pi to the internet (LAN recommended) and open a terminal.
2. Download the setup tool and start it:

```bash
wget https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.py
python3 cohi_setup.py
```

3. In the window *COHIWizard setup* select the modules and device drivers (recommended: universal drivers) and click *Install / apply changes*. You can leave out modules you do not need; this saves resources. On the Raspberry Pi the setup tool compiles the C++ libraries of the universal drivers itself (g++ and make are installed for this after a confirmation). This takes longer than on a PC.
4. **Set the appearance (skin):** The default appearance skin 5 is meant for PC screens. On the Raspberry Pi please use skin 2 or 3. On the 7" display COHIWizard selects skin 2 automatically. With a larger monitor enter `skinindex: 2` or `skinindex: 3` in the file `config_wizard.yaml` (in the subdirectory `sources` of the installation directory); if skin 3 instead of skin 2 is wanted on the 7" display, additionally set `autoskin: false`.

The COHI-Player remains installed on the image and can be used as an alternative. For details on COHIWizard see the [user manual v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf).
