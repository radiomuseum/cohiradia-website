---
title: "cohiwizard_exe"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein cohiwizard_exe"
---

## COHIWizard für Windows 10/11 installieren (Installer)

1. Laden Sie den Installer **COHIWizard_Setup_2.3.exe** herunter und starten Sie ihn:

   [<img src="https://cohiradia.radiomuseum.org/download/software/Button_Download.PNG" width="200" height="70" />](https://cohiradia.radiomuseum.org/download/software/COHI_installer_v1.1/Output/COHIWizard_Setup_2.3.exe)

2. Der Installer benötigt **keine Administratorrechte**. Er installiert für den aktuellen Benutzer, standardmäßig nach `%USERPROFILE%\COHIWizard`, ein eigenes Python 3.10 (in Windows wird nichts registriert) und das Setup-Tool, das er anschließend startet.
3. In einem Konsolenfenster richtet das Setup-Tool eine virtuelle Python-Umgebung ein und installiert die benötigten Python-Pakete. **Das kann 10–30 Minuten dauern**, bitte haben Sie Geduld.
4. Im Fenster *COHIWizard setup* wählen Sie die Module (Tabs) und die Gerätetreiber aus und klicken auf *Install / apply changes*. Empfohlen sind die Universal-Treiber (`stemlab_universal`, `fl2k_universal`, `ADALM2000_universal`). Externe Software, die die gewählten Treiber benötigen (ffmpeg, osmo-fl2k und Zadig für den fl2k-Dongle, libm2k für den ADALM2000), installiert das Setup-Tool nach einer Rückfrage mit.
5. Starten Sie den COHIWizard aus dem Setup-Fenster oder später über das Startmenü (*COHIWizard*; zur Fehlersuche *COHIWizard (with console for error messages)*).

**Updates, zusätzliche Module oder Treiber:** Starten Sie im Startmenü *COHIWizard Setup* oder im laufenden COHIWizard das Menü *Setup → Install / remove modules and drivers ...*. Es werden nur neue oder geänderte Dateien geladen, Ihre Einstellungen bleiben erhalten.

Das [Benutzerhandbuch v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (englisch) beschreibt alle Schritte im Detail.

Ältere Versionen bis 2.2 (Zip-Datei mit exe) finden Sie im [Software-Archiv](/de/docs/documentation/software/alte-versionen/).
