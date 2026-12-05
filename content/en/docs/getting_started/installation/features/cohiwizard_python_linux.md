---
title: "cohiwizard_python_linux"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_python_linux"
---

## Installing COHIWizard on Linux

The installation has been tested with Debian 12 and 13 on x86_64 PCs. The system Python 3.10 – 3.13 is required.

1. Open a terminal, download the setup tool and start it:

```bash
wget https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.py
python3 cohi_setup.py
```

2. The setup tool asks for the installation directory (default `~/COHIWizard`), creates a virtual Python environment, installs the Python packages and opens the window *COHIWizard setup*.
3. Select the modules and device drivers (recommended: universal drivers) and click *Install / apply changes*. Missing system packages (python3-venv, ffmpeg, osmo-fl2k, udev rules for the fl2k dongle and the ADALM2000) are installed with apt after a confirmation; administrator rights are requested via sudo or pkexec.
4. Start COHIWizard from the menu entry *COHIWizard* or with `COHIWizard.sh` in the installation directory.

**Updates, additional modules or drivers:** start `COHIWizard_setup.sh` in the installation directory, or use the menu *Setup → Install / remove modules and drivers ...* in COHIWizard. Without a graphical desktop the setup tool can also be used on the command line (`python3 cohi_setup.py --help`).

For details see the [user manual v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf).
