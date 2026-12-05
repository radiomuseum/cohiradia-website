---
title: Software
linkTitle: Software
date: 2026-01-01
weight: 1
description: >
  Description of all software tools provided by Cohiradia.
---

## General

Two equivalent, officially provided programs are available for COHIRADIA, complementing each other in their purpose:

* **[COHIWizard](#cohiwizard):** the comprehensive software for PC (Windows and Linux) and Raspberry Pi 5. Besides playback of the broadband recordings, it offers numerous tools, e.g. for viewing, annotating, resampling and synthesizing recordings. From version 2.3 on it can also output internet radio streams and local audio files in real time as AM carriers or mix them into IQ recordings. It supports the STEMLAB, OSMO fl2k and ADALM2000 signal converters and, under Linux, also smiSDR and parlioSDR.
* **[COHI-Player](#cohi-player):** the lean playback software that needs no manual interaction, particularly for stand-alone systems with the Raspberry Pi 4/5 (but also for PCs). It automatically plays IQ recordings after switch-on and can additionally output internet radio streams as AM carriers or mix them into IQ recordings. It supports the STEMLAB and OSMO fl2k signal converters as well as smiSDR and parlioSDR.

Both programs use the same extended M3U format for station lists, so a station list created in COHIWizard can also be played in the COHI-Player.

The [installation guide](/en/docs/getting_started/installation/) shows which combination of computer, signal converter and software suits you.

<a id="cohiwizard"></a>

## COHIWizard

COHIWizard enables playback of the broadband recordings hosted in the archive on analog radios, but also provides a number of useful tools. Currently (version 2.3) these are:
* player with three operating modes: IQ recording only, IQ recording with additional audio carriers (level ratio set with the slider *Mixer*), and audio carriers from a station list only (internet radio streams or local audio files)
* download of IQ recordings and station lists (M3U) from the COHIRADIA archive directly in the program
* viewer for inspecting spectra
* annotator for annotating your own recordings
* resampling of recordings to sampling rates supported by the STEMLAB125-14
* wav header editor for editing or creating wav headers
* synthesizer for creating your own AM bands (modulation of any number of carriers with audio content of your choice)
* station editor for creating and editing station lists in the extended M3U format

The user interface comes in three variants (skins): skin 5 for PC screens, and skins 2 and 3 for 7" displays, e.g. on the Raspberry Pi.

The current, recommended version is **COHIWizard 2.3**. It is available on GitHub in the branch [cohiwizard_v2.3](https://github.com/hermy-sf/COHIWizard/tree/cohiwizard_v2.3); for the time being the branch `main` still contains the previous version 2.2. From version 2.3 on COHIWizard always runs from its open Python source code in a virtual Python environment of its own. Installation, updates and the selection of modules and device drivers are done by the setup tool `cohi_setup.py`, which also installs the external software needed by the drivers (ffmpeg, osmo-fl2k, Zadig, libm2k). The zip file with the exe used up to version 2.2 is no longer needed.

The step-by-step instructions can be found in the [installation guide](/en/docs/getting_started/installation/), all details in the [README file](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/README.md) and in the [user manual v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (the pdf may not be displayed in your browser, but downloading is still possible).

I am grateful for [reports](https://www.radiomuseum.org/forum/software_fuer_cohiradia_details_und_problemloesungen.html) and bug reports on version 2.3, as they help to fix problems quickly.

<a id="windows"></a>

### Windows 10/11
For Windows there is an installer which needs **no administrator rights** and brings its own Python. The first installation of the Python packages can take 10–30 minutes.

[<img src="https://cohiradia.radiomuseum.org/download/software/Button_Download.PNG" width="200" height="70" />](https://cohiradia.radiomuseum.org/download/software/COHI_installer_v1.1/Output/COHIWizard_Setup_2.3.exe)

Alternatively, an already installed Python can be used: start [`cohi_setup.bat`](https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.bat).

<a id="linux"></a>

### LINUX
Under Linux (tested with Debian 12 and 13 on x86_64 PCs) the setup tool is started with the system Python:

```bash
wget https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.py
python3 cohi_setup.py
```

On the **Raspberry Pi 5** (tested with Debian 13 Trixie) the installation works the same way; there skin 2 or 3 should be set in the configuration. The Raspberry Pi 4 is not suitable for COHIWizard.

<a id="experimentelleV"></a>

### Experimental Versions

New functions are developed in separate development branches in the [GitHub repository](https://github.com/hermy-sf/COHIWizard). Such versions contain the newest tools but may show unexpected behaviour and are therefore not officially recommended. The GitHub branch is selected in the window of the setup tool.

### Previous Versions

Users who already know and may have installed previous versions of COHIWizard can find old versions in the [software archive](alte-versionen.html), going back to the RFCorder, the first simple playback software developed for COHIRADIA. The last zip file of version 2.2 is also available there. All these previous versions must be considered outdated and are no longer maintained.

### Hardware Support

The player part of COHIWizard is equipped with a device driver system. This makes it possible to use different hardware products suitable for COHIRADIA to generate the analog antenna signals. From version 2.3 on there are two driver families, which are selected in the setup tool:

* **Universal drivers (recommended):** `stemlab_universal`, `fl2k_universal`, `ADALM2000_universal` as well as `smisdr_iq_universal` and `smisdr_raw_universal` for smiSDR/parlioSDR. They support all three operating modes of the player (IQ recording, IQ recording with audio carriers, audio carriers only). The computationally expensive parts (upsampling, synthesis of the audio carriers, mixing) run in C++ libraries instead of an ffmpeg pipeline.
* **Reference drivers:** `stemlab_125_14`, `fl2k_stream` and `ADALM2000`. These are the drivers of version 2.2. They only play IQ recordings and are kept for comparison and as a fallback.

For smiSDR and parlioSDR there are also the drivers `smisdr_iq` and `smisdr_raw` (IQ playback only). Recording is possible with the STEMLAB drivers only, in the mode "IQ recording only".

1. **STEMLAB125-14:** This is the device for which COHIWizard was originally written. Playback and recording run via a TCP connection (LAN interface). With 14-bit resolution and 125 MSamples/s, this solution offers very high data and signal quality for any AM bands up to max. 60 MHz and is the best tested of all devices so far. The cheaper STEMLAB 125-10 can be used as well.

1. **OSMO fl2k:** This is a [USB to VGA adapter](https://osmocom.org/projects/osmo-fl2k/wiki) used by various user groups as a fast 8-bit DAC. With only 8-bit resolution, this very inexpensive device is of course no full replacement for the STEMLAB, but it is quite sufficient for many standard playback applications, as [examples](https://youtu.be/4jC2XtWUFI8) show. The universal driver `fl2k_universal` uses an efficient polyphase filter and plays MW, LW and not too high-frequency SW recordings reliably on current PCs (higher SW bands, e.g. 22 m, no longer work well); the limitations described in the [test report](/en/docs/documentation/testberichte/osmo_fl2k_frequenzabdeckung/) concern the reference driver `fl2k_stream`. **ATTENTION**: Only adapters with the Fresco Logic FL2000 chip are suitable. Please observe the (not entirely up-to-date) notes on the [Osmocom Wiki](https://osmocom.org/projects/osmo-fl2k/wiki), since this chip is no longer manufactured and adapters with other chips are increasingly being sold. Please keep this in mind when buying the adapter, otherwise the result will be negative!

1. **ADALM2000:** This driver allows playback of IQ files with upper band limit frequencies up to 2.5 MHz on the [ADALM2000](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm2000.html). This is a USB-powered module, inexpensive compared to the STEMLAB125-14, with 2 ADC and 2 DAC channels of 12-bit resolution each and a GPIO port. It can be operated as an oscilloscope, function generator or logic analyzer, but also allows playback of COHIRADIA IQ files. Due to the use of USB 2.0 the upper limit frequency is about 2500 kHz. This is sufficient for LW and MW, but allows playback of SW recordings only with a trick: by setting a suitable value in the field 'LO offset' (e.g. -4000 kHz for the 49m band), the signal can be down-converted into the medium wave band of the radio. Initial tests showed usable playback for MW and LW with better dynamic range than the fl2k. Since the ADALM2000 has no good anti-aliasing filters at its DAC output, an external low-pass filter with a cut-off frequency of about 1.7 – 1.8 MHz is strongly recommended (details in the [test report](/en/docs/documentation/testberichte/adalm2000/)).

1. **smiSDR / parlioSDR:** low-cost signal converters by [radiolab81](https://github.com/radiolab81) (Raspberry Pi 4 or ESP32-P4 with DAC, connected via the network), see [community projects](/en/docs/documentation/projekte/). The drivers come in two variants: `smisdr_iq` transmits IQ data, the up-conversion takes place in the FPGA or in the software DUC of the ESP32-P4; `smisdr_raw` transmits finished RF samples, the up-conversion takes place on the PC. A peak limiter protects the DAC stage against overload. The setup tool currently offers these drivers under Linux only; the devices themselves have not yet been tested by the COHIRADIA team.

Both (2) and (3) score with significantly lower costs than a STEMLAB, but the conversion of the complex baseband data into the target band is done on the PC, as they do not have an FPGA like the STEMLAB. The C++ libraries of the universal drivers keep the required computing power low, but the ADALM2000 and the fl2k do not reach the signal quality of the STEMLAB.

<a id="cohi-player"></a>

## COHI-Player

The COHI-Player by Claus Peter Gallenmiller is a lean playback software that turns a Raspberry Pi or PC into a small "broadcast station" for vintage radios. It needs no manual interaction: after start-up it automatically plays all broadband IQ recordings stored on a USB stick or in an internal directory. This makes it particularly suitable for collections, exhibitions and museums. The STEMLAB (Red Pitaya), the OSMO fl2k dongle and the community projects [smiSDR](https://github.com/radiolab81/smisdr) and [parlioSDR](https://github.com/radiolab81/parlioSDR) by radiolab81 are supported as signal converters (see [community projects](/en/docs/documentation/projekte/)).

### Operating modes

* **COHI-Player:** playback of broadband IQ recordings (wav files), e.g. historical recordings of the complete medium wave band from the COHIRADIA archive.
* **COHI-Stream:** current **internet radio streams** (MP3/AAC/M3U) are output simultaneously as AM carriers on freely selectable frequencies – each station with its own carrier frequency and audio bandwidth. Local audio files can also be used as a source via M3U playlists. An example list with 31 internet radio stations (many of them with music of the 1920s–1960s) is included, and the station list can be edited directly in the program. Besides CSV lists, extended M3U lists containing stations and playlists in one file are supported.
* **COHI-Player+Stream:** a combination of both – internet radio streams (or local audio files via M3U playlists) are **mixed into** a static IQ recording as additional carriers.

Internet radio streams require an internet connection; a wired LAN connection is strongly recommended to avoid dropouts in the sound.

### Platforms and performance

All three operating modes are available under Linux and Raspberry Pi OS. Under Windows only the COHI-Player mode (playback of IQ recordings with STEMLAB, fl2k or smiSDR/parlioSDR) is possible, because the C++ tools required for the streams are not provided for Windows.

According to the user manual, the following approximate limits apply on the Raspberry Pi (estimates, depending on data rate and stability of the streams):

| Operating mode | Raspberry Pi 4 | Raspberry Pi 5 |
|---|---|---|
| COHI-Player with STEMLAB | ✔ | ✔ |
| COHI-Player with fl2k (upconverter `cpp`) | ✔ | ✔ |
| COHI-Player with fl2k (upconverter `ffmpeg` or `native`) | not possible | ✔ |
| COHI-Stream with STEMLAB | < 25 streams | > 50 streams |
| COHI-Stream with fl2k | < 14 streams | > 40 streams |
| COHI-Player+Stream with STEMLAB | IQ recording + < 25 streams | IQ recording + > 50 streams |
| COHI-Player+Stream with fl2k | not possible | IQ recording + > 40 streams |

On PCs, performance depends heavily on the installed CPU.

### Important notes

* The COHI-Player only finds recordings whose file name ends with **`_0.wav`** (e.g. `MW_Berlin_1936_0.wav`). Subdirectories are searched as well, and follow-up files (`_1.wav`, `_2.wav`, …) are played automatically.
* The output delivers a real RF signal in the medium wave band. Connect it to the radio only by cable via a [coupling device](/en/docs/getting_started/koppelgeraet/) with an insulating transformer, and observe the regulations in your country.

### Source code, user manual and installation

The source code is freely available on GitHub in the repository [COHI-Player-Universal](https://github.com/CPG-Archive/COHI-Player-Universal). The complete operating and configuration instructions can be found in the [README file](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md). Pre-configured images are available for the Raspberry Pi 4 and 5. On an existing Raspberry Pi OS or a Debian/Ubuntu based Linux PC, the installer `cohi_player_setup.py` installs the COHI-Player including desktop icons (**COHI-Player**, **Config COHI**, **COHI Update**); updates are done with the icon **COHI Update**. Optionally, the installer can download sample files and also install the AMWaveSynthPropagationSimulator. The step-by-step instructions can be found in the [installation guide](/en/docs/getting_started/installation/).

### Version history

The COHI-Player was written by Claus Peter Gallenmiller (CPG) and has been developed further together with [radiolab81](https://github.com/radiolab81) (RL81) since version 1.1 (see [community projects](/en/docs/documentation/projekte/)). The most important steps according to the [README](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md):

| Version | Date | New |
|---|---|---|
| 1.0.0 | | first version (CPG) |
| 1.1.0 | 10.11.2026 | output to smiSDR and parlioSDR with DAC widths of 8 to 14 bit (RL81) |
| 1.1.1 | 11.11.2026 | remote control of the field strength of every station and thunderstorm simulation (sferics) via the AMWaveSynth protocol, coupling to the AMWaveSynthPropagationSimulator (RL81) |
| 1.2.0 | 12.11.2026 | these extensions adopted into the main line; new: extended M3U station lists and level adjustment of the live part |
| 1.2.1 | 16.11.2026 | real-time pacing of the live output, fixes stuttering of COHI-Stream with smiSDR/parlioSDR (RL81) |
| 1.2.2 | 20.11.2026 | installer for Linux and sample files in M3U format (CPG) |
| 1.2.3 | 22.11.2026 | I/Q baseband streaming for smiSDR with FPGA digital upconverter (RL81) |
| 1.2.4 | 23.11.2026 | real-time pacing also in the pure COHI-Player mode for smooth playback with smiSDR/parlioSDR (RL81) |
| 1.2.5 | 26.11.2026 | installer: optional sample files, optional installation of the AMWaveSynthPropagationSimulator, update check and self-update, German/English user interface (CPG) |

<!-- comment -->