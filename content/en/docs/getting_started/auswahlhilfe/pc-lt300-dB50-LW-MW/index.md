---
title: PC (not included in price) + ADALM 2000
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Selection for < 300€ (excluding PC), max. SNR with 29 equally strong carriers approx. 50dB, suitable for LW, MW and SW 49m at favorable sampling rates
---

Note: This variant has been tested least so far, therefore little experience available.

**Alternative options at this performance level:**

currently none

**Advantages:**

* mid-range price, < 300€
* good SNR values
* the driver library libm2k is installed automatically by the setup tool of COHIWizard
* ADALM 2000 can also be used for other purposes in laboratory operation (simple applications for oscilloscope/signal generator/logic analyzer etc.)

**Disadvantages:**

* external low-pass filter with a cut-off frequency of approx. 1.7 – 1.8 MHz required, as the ADALM2000 has no good anti-aliasing filters (usually self-made)
* not very compact due to the PC
* data rate limited by USB2.0, therefore stuttering may occur at unfavorable sampling rates, only suitable for LW and MW

**Software support:**

COHIWizard (from version 2.3 also with internet radio streams and station lists); the COHI-Player does not support the ADALM2000.

**Please note:**

* When mixing internet radio streams or audio files into an IQ recording, place the carriers exactly on the 9 kHz raster of the recording, otherwise whistling tones occur.
* A wired LAN connection is recommended for internet radio streams.

For technical evaluation see ['Test Reports on the ADALM2000']({{< relref "/docs/documentation/Testberichte/ADALM2000/_index.md" >}}).

