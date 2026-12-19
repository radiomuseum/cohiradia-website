---
title: "cohiwizard_python_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_python_windows"
---

## Installing COHIWizard on Windows 10/11 with an existing Python

This is an alternative to the installer if you want to use a Python that is already installed.

1. Download [`cohi_setup.bat`](https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.bat) and start it with a double click.
2. It looks for an installed Python 3.10 – 3.13 (if none is found, it installs Python 3.10.11 for the current user), fetches the current setup tool `cohi_setup.py` from GitHub and starts it.
3. The setup tool creates a virtual Python environment and installs the Python packages. This can take a while.
4. In the window *COHIWizard setup* select the modules and device drivers (recommended: universal drivers) and click *Install / apply changes*. External software for the selected drivers (ffmpeg, osmo-fl2k and Zadig, libm2k) is installed after a confirmation.

**Updates, additional modules or drivers:** Use the menu *Setup → Install / remove modules and drivers ...* in COHIWizard (recommended) or start `COHIWizard_setup.bat` in the installation directory.

For details see the [user manual v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf).
