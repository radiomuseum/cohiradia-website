---
title: Raspberry Pi (at least V4, 4GB) + OSMO fl2k Dongle
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Selection for < 300€, max. SNR with 29 equally strong carriers 40dB, bandwidth limited to LW, MW and 49m SW
---

**Alternative options at this performance level:**

currently none

**Advantages:**

* mid-range price
* uncomplicated setup
* most compact solution
* standalone
* automatic playback after boot-up when using the COHI-Player
* with the COHI-Player, playback of internet radio streams is also possible, even mixed into IQ recordings

**Disadvantages:**

* only 8 bit resolution, therefore SNR limited, but sufficient for most LW and MW bands as well as SW 49m
* data rate limited by USB port, for details see ['here']({{< relref "/docs/documentation/Testberichte/OSMO_fl2k_Frequenzabdeckung/_index.md" >}})
* Raspberry Pi 4: COHI-Player and COHI-Stream only (fewer than 14 streams); COHI-Player+Stream and COHIWizard require a Raspberry Pi 5.
* higher computing power required on the Raspberry Pi than with FPGA-based systems
* only USB/VGA dongles with Fresco chipset supported, availability limited due to end of production, future uncertain.

**Software support:**

COHIWizard (Raspberry Pi 5 only; from version 2.3 also with internet radio streams and station lists), [COHI-Player](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) (incl. internet radio streams and station lists)

**Please note:**

* When mixing internet radio streams or audio files into an IQ recording, place the carriers exactly on the 9 kHz raster of the recording, otherwise whistling tones occur.
* A wired LAN connection is recommended for internet radio streams.
* The COHI-Player only plays recordings whose file name ends with `_0.wav`.

**Audio sample for test listening:**

Band scan through a synthetic spectrum with 29 carriers, recorded by C.P. Gallenmiller with a Telefunken 8001W from 1939.

<audio controls>
  <source src="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/documentation/test_data/Bandscans/Bandscan AM2 FL2K + COHIWizard_c.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>


**Technical evaluation**:
For reports see ['SNR Measurements']({{< relref "/docs/documentation/Testberichte/snr_messungen/_index.md" >}}) and ['OSMO fl2k Frequency Coverage']({{< relref "/docs/documentation/Testberichte/OSMO_fl2k_Frequenzabdeckung/_index.md" >}})
