---
title: "adalm2000_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein adalm2000_windows"
---

## Connecting the ADALM2000

The library libm2k needed by the ADALM2000 is installed automatically by the setup tool as soon as an ADALM2000 driver is selected (Windows: the libm2k DLLs and optionally the USB drivers of Analog Devices). Only if this fails, please install libm2k manually from the [release page on GitHub](https://github.com/analogdevicesinc/libm2k/releases). Then connect the ADALM2000 to the PC via USB.

**Important: external low-pass filter.** The ADALM2000 has no good anti-aliasing filters at its DAC output. The resulting alias frequencies lie above the band played back but may cause noise in the radio. Therefore insert a low-pass filter with a cut-off frequency of about 1.7 – 1.8 MHz (end of the medium wave band) between the output of the ADALM2000 and the coupling device; good experience exists with a passive Butterworth filter of 4th order.

Measurements and experience can be found in the [test reports on the ADALM2000](/en/docs/documentation/testberichte/adalm2000/).
