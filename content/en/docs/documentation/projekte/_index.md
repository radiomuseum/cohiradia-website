---
title: Community Projects
linkTitle: Community Projects
weight: 2
description: >
  Activities of other communities and complementary projects.
---
---

## Interesting Alternative Archives

In addition to COHIRADIA, the following archives are known to also contain interesting broadband material:

* [My DX Travel Logs](https://www.donmooredxer.com)  
  Many Latin American recordings and a few LW recordings where European stations also appear. 
* [The Radio Spectrum Archive](https://spectrumarchive.org)  
  Recordings from the USA, partly digitized analog recordings with video recorders dating back to 1986
* [Perseus WAV Files by Günter Lorenz](http://pira.fmlist.org/perseus/)  
   European archive with rather short sequences from 2009

## Cooperation with radiolab81

Since November 2026 COHIRADIA has been working with [radiolab81](https://github.com/radiolab81). Results of this cooperation have gone directly into the [COHI-Player](/en/docs/documentation/software/#cohi-player) (versions according to the README of the COHI-Player):

* **1.1.0 / 1.2.0:** output to smiSDR and parlioSDR with DAC widths of 8 to 14 bit
* **1.1.1 / 1.2.0:** remote control of the field strength of every station and thunderstorm simulation (sferics) via the protocol of AMWaveSynth, coupling to the AMWaveSynthPropagationSimulator
* **1.2.1 / 1.2.4:** real-time pacing of the output for smooth playback with smiSDR and parlioSDR
* **1.2.3:** I/Q baseband streaming for smiSDR with FPGA digital upconverter
* **1.2.5:** the installer of the COHI-Player can optionally also install the AMWaveSynthPropagationSimulator.

AMWaveSynth itself is not part of the COHI-Player: its control protocol was adopted. The AMWaveSynthPropagationSimulator is a separate program that can run on the same or another computer and sends its values to the COHI-Player via the network.

Code by radiolab81 has also gone into [COHIWizard](/en/docs/documentation/software/#cohiwizard): since November 2026, version 2.3 contains drivers for smiSDR and parlioSDR (`smisdr_iq`, `smisdr_raw` and the universal drivers `smisdr_iq_universal` and `smisdr_raw_universal`), with which internet radio streams and audio files can also be mixed in. The setup tool currently offers these drivers under Linux only.

## Software projects by radiolab81

The following programs are aimed at users who work on Linux and have some IT experience:

* **[AMWaveSynthPropagationSimulator](https://github.com/radiolab81/AMWaveSynthPropagationSimulator):** computes ground and sky wave propagation for a freely chosen reception location from transmitter data (e.g. from an old WRTH) using simplified models (ITU-R P.368 / P.1147), depending on season and time of day. With this it controls the field strength of the stations in AMWaveSynth or in the COHI-Player, so that dusk, day and night reception become audible.
* **[AMWaveSynth](https://github.com/radiolab81/AMWaveSynth):** generates many AM stations running simultaneously for long and medium wave. The audio signals arrive via the network (UDP), the RF signal is output e.g. with the fl2k. Offshoots are [HDRadio_AMWaveSynth](https://github.com/radiolab81/HDRadio_AMWaveSynth) and [FPGA_AMWaveSynth](https://github.com/radiolab81/FPGA_AMWaveSynth).
* **[COHIRADIA Streamer](https://github.com/radiolab81/COHIRADIAStreamer):** desktop program (liquid-dsp/Qt) for playing COHIRADIA IQ recordings on smiSDR, fl2k and other network-capable SDRs by radiolab81.

## Hardware projects by radiolab81

Both projects are low-cost alternatives to the fl2k dongle, whose chip is no longer manufactured. They are supported by the COHI-Player and by COHIWizard (currently under Linux only), but are still under active development and require DIY skills. They have not yet been tested by the COHIRADIA team itself; this is planned.

* **[smiSDR](https://github.com/radiolab81/smisdr):** turns a Raspberry Pi 4 into a signal converter via its Secondary Memory Interface (SMI), receiving its data via Ethernet. DACs with 8 to 14 bit and sampling rates up to 25 MS/s are supported, optionally with FPGA extensions (e.g. digital upconverter).
* **[parlioSDR](https://github.com/radiolab81/parlioSDR):** the same principle with an ESP32-P4 microcontroller (parallel IO interface PARLIO), data also via Ethernet; sampling rates of 5 to 12.5 MS/s are currently provided.

## GNU Radio solutions (retrospective)

Before the fl2k dongle was integrated into the COHIRADIA software, it was used together with GNU Radio in the [Radio-Bastler forum](https://www.radio-bastler.de/forum/index.php?thread/27410-cohiradia-player-unter-gnu-radio/) to play back COHIRADIA recordings. The last posts on this solution were published in January 2025, so it is unclear whether this line is being pursued further. A comparison of the signal quality with COHIWizard can be found in the test report [SNR measurements](/en/docs/documentation/testberichte/snr_messungen/).

## Application examples

The following two videos show playback with the fl2k system on two old receivers by Gerald Gauert, who, among other things, supervises the exhibition [100 Years of Broadcasting](https://www.youtube.com/watch?v=qlJWguweo4U) at the Museumshof Chörau:

* [Example Video fl2k Application A](https://youtu.be/RRBtvOd3pog)
* [Example Video fl2k Application B](https://youtu.be/4jC2XtWUFI8)

<!-- comment -->