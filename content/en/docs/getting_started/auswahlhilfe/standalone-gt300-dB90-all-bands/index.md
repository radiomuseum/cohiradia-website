---
title: Raspberry Pi (at least V4, 4GB) + STEMLAB125-14
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Selection for > 600€, max. SNR with 29 equally strong carriers min 90dB, usable up to 60MHz (all AM bands)
---

**Alternative options at this performance level:**

if still available, the significantly cheaper STEMLAB 125-10 is also suitable (SNR slightly lower, but still very good), production unfortunately discontinued.

**Advantages:**

* uncomplicated setup
* compact
* standalone
* automatic playback after boot-up when using the COHI-Player
* with the COHI-Player, playback of internet radio streams is also possible, even mixed into IQ recordings
* excellent SNR values
* usable up to 60 MHz, i.e. LW, MW and all shortwave bands
* signal recording possible with high quality
* STEMLAB can also be used for other purposes in laboratory operation (simple applications for oscilloscope/signal generator/logic analyzer etc.)


**Disadvantages:**

* cost > 600 Euro
* COHIWizard requires a Raspberry Pi 5

**Software support:**

COHIWizard (Raspberry Pi 5 only; from version 2.3 also with internet radio streams and station lists), [COHI-Player](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) (incl. internet radio streams and station lists)

**Please note:**

* When mixing internet radio streams or audio files into an IQ recording, place the carriers exactly on the 9 kHz raster of the recording, otherwise whistling tones occur.
* A wired LAN connection is recommended for internet radio streams.
* The COHI-Player only plays recordings whose file name ends with `_0.wav`.

**Audio sample for test listening:**

Band scan through a synthetic spectrum with 29 carriers, recorded by C.P. Gallenmiller with a Telefunken 8001W from 1939.

<audio controls>
  <source src="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/documentation/test_data/Bandscans/Bandscan AM2 STEMLab_c.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>

**Technical evaluation**
For reports see [SNR Measurements](/en/docs/documentation/testberichte/snr_messungen/)
