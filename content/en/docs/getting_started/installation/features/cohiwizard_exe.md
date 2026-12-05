---
title: "cohiwizard_exe"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_exe"
---

## Installing COHIWizard on Windows 10/11 (installer)

1. Download the installer **COHIWizard_Setup_2.3.exe** and start it:

   [<img src="https://cohiradia.radiomuseum.org/download/software/Button_Download.PNG" width="200" height="70" />](https://cohiradia.radiomuseum.org/download/software/COHI_installer_v1.1/Output/COHIWizard_Setup_2.3.exe)

2. The installer needs **no administrator rights**. It installs for the current user, by default into `%USERPROFILE%\COHIWizard`, a private Python 3.10 (nothing is registered in Windows) and the setup tool, which it then starts.
3. In a console window the setup tool creates a virtual Python environment and installs the required Python packages. **This can take 10–30 minutes**, please be patient.
4. In the window *COHIWizard setup* select the modules (tabs) and the device drivers and click *Install / apply changes*. The universal drivers (`stemlab_universal`, `fl2k_universal`, `ADALM2000_universal`) are recommended. External software needed by the selected drivers (ffmpeg, osmo-fl2k and Zadig for the fl2k dongle, libm2k for the ADALM2000) is installed by the setup tool after a confirmation.
5. Start COHIWizard from the setup window or later from the start menu (*COHIWizard*; for troubleshooting *COHIWizard (with console for error messages)*).

**Updates, additional modules or drivers:** Start *COHIWizard Setup* from the start menu, or in the running COHIWizard use the menu *Setup → Install / remove modules and drivers ...*. Only new or changed files are downloaded, your settings are kept.

The [user manual v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) describes all steps in detail.

Older versions up to 2.2 (zip file with exe) can be found in the [software archive](/en/docs/documentation/software/alte-versionen/).
