---
title: Broadband Playback Basics
linkTitle: Broadband Playback Basics
date: 2026-01-01
weight: 4
description: >
  A basic description of the methods used for broadband reception and playback via appropriate SDRs.
---

## Recording and Playback of 'Natural' Broadband Spectra

**If you prefer a video on the topic, just watch this one:**


{{< video_ext_v2 url="https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_TimeMachine_English_YT.mp4" width="50%" align="left" showframe_time="1375" playstart="1375" playstop="1518" caption="Video on Recording Technology">}}



**If you prefer text, please continue reading here:**

Basically, a variety of stations are present simultaneously in the electromagnetic spectrum. In the medium wave band, with a 9 kHz channel spacing, this can be almost 130 stations. Each station is assigned a carrier frequency. In contrast to audio signals, where only one sound source is recorded on one (mono) or two (stereo) channels, many audio signals are present simultaneously in a band, being modulated onto their respective carrier frequencies. This is schematically shown in Fig. 1: Each station that can be set on the radio dial (top left) corresponds to a peak in the entire MW spectrum, here between 500 and 1700 kHz (bottom). The broadcast receiver selects exactly the 'peak' that corresponds to the set station (top right) and demodulates the signal. Thus, only one channel is audible, although of course all are still present at the antenna input simultaneously.


<img 
  src="breitbandaufzeichnung_1_en.png"
  style="max-width: 100%; height: auto;"
/>


*Fig. 1: Stations and their signals in the entire MW spectrum* 

If you want to offer the radio an adequate antenna signal that once existed in the past, you must have recorded the entire spectrum in its full width at that time in the past. This means a bandwidth of at least 1200 kHz instead of 2x 20 kHz for audio. Such broadband recordings can nowadays be made with special signal converters, so-called software-defined radios (SDR).

The entire recording pipeline is shown in Fig. 2: First, the AM signals are received via low-noise broadband antennas, optionally broadband preamplifiers ("systems"), digitized with SDRs, and stored on hard drives ("recording"). After that, the recordings are evaluated for quality and resampled if necessary. If they are considered suitable for the archive, the individual stations in the band are identified and annotated if possible. They are then uploaded to the COHIRADIA server. From there, any interested person can download them.


<img src="breitbandaufzeichnung_pipeline_1_en.png" style="max-width: 80%; height: auto;"/>

*Figure 2: Recording and processing of broadband antenna signals for the archive* 

To play back these signals, suitable software is required in addition to playback-capable signal converters that send the signals to them. Such software is continuously programmed, tested, and developed by members of the COHIRADIA team. Fig. 3 shows the software development pipeline schematically. Alternative projects also exist outside of COHIRADIA, e.g. by radiolab81 (COHIRADIA Streamer, AMWaveSynth), see [Community Projects](/en/docs/documentation/projekte/).

<img src="breitbandaufzeichnung_pipeline_2_en.png" style="max-width: 80%; height: auto;"/>



*Figure 3: Providing software for playback on analog radios.*

## Artificial Generation of Broadband Spectra (Synthesis in the Sense of the Jukebox)

As already described in the previous chapter, the electromagnetic signal transmitted by an AM transmitter consists of a sinusoidal carrier oscillation at the nominal transmission frequency f<sub>T</sub> and the useful signal, which is imposed on this carrier oscillation as an amplitude variation (see Fig. 4 A). If you want to artificially generate such a signal, you basically have two options:

1. Modulation of an analog signal generator with an audio signal
2. Digital synthesis on a computer from digital audio sources (e.g., wav, mp3, or similar) followed by digital-to-analog conversion (DAC).
   
If you want to generate a complete spectrum with many coexisting stations, you must combine individual signals. In case 1 (analog), you must add together several individual signals generated according to (1) with different carrier frequencies, see Fig. 4 B. In case 2 (digital), the signals of the individual transmitters are calculated from the respective audio files and then added. These sum signals are stored and provided in the same data format as directly recorded antenna signals (see Fig. 4 C). During playback, D/A conversion via the signal converter follows again.

<img src="spektrumsgenerierung_en.png" style="max-width: 90%; height: auto;"/>

*Figure 4: A: Principle of amplitude modulation. B: Generation of a spectrum by connecting analog modulators together. C: Generation of a spectrum by digital synthesis.* 



<!-- comment -->

## Spectra with Internet Radio Streams and Local Audio Files

The digital synthesis shown in Fig. 4 C is not limited to historical sound recordings. Both local audio files and internet radio streams can serve as audio sources for the individual carriers. In principle, there are two ways of processing:

1. **Offline synthesis (local audio files):** A complete spectrum is calculated in advance from any audio files (e.g., wav or mp3) and stored as an IQ file – just like a recorded antenna signal. Each audio file is modulated onto its own carrier at a freely selectable frequency. This option is offered by the synthesizer of the [COHIWizard](/en/docs/documentation/software/#cohiwizard). The resulting file can then be played back as often as desired with any COHIRADIA playback software, but needs a lot of storage space.

2. **Real-time synthesis (internet radio streams and local audio files):** Here the audio data are continuously read or received and decoded, modulated onto their respective carriers in real time, added and passed directly to the signal converter without an intermediate file. For live content from the internet this is the only possible way, as a calculation in advance is not possible. In this way current radio programmes – for example stations with music from the heyday of the valve radio – can be heard on a historical receiver as if they were broadcast on medium wave. Real-time synthesis is offered by [COHIWizard](/en/docs/documentation/software/#cohiwizard) from version 2.3 (universal drivers, Windows and Linux, mode *audio modulator only*) and by the [COHI-Player](/en/docs/documentation/software/#cohi-player) (mode COHI-Stream, Linux and Raspberry Pi).

Both approaches can also be combined with a static IQ recording: additional carriers modulated by internet radio streams or local audio files are **mixed into** a running recording – be it a natural spectrum recorded from the antenna or an offline synthesized one (COHIWizard: *IQ band and audio modulator*, COHI-Player: COHI-Player+Stream). This creates, for example, a historical medium wave band in which current programmes or your own audio content can be heard on some free frequencies.

### Station lists

Which audio source is transmitted on which carrier frequency is defined by a **station list**. For each station it contains the name, the carrier frequency, the audio bandwidth and one or more sources (stream addresses, audio files on the internet or local files); several titles of a station are played one after the other in an endless loop. COHIWizard and the COHI-Player use the same file format for this (extended m3u files). The synthesizer of COHIWizard can also compute an IQ file from such a list. The easiest way to create the lists is the tab *Station Editor* of COHIWizard. Ready-made lists and tips can be found on the [Jukebox](/en/archiv/jukebox/#station-lists) page.

### Technical boundary conditions

* **Choice of frequency:** The additional carriers should be placed on frequencies that are free in the recording and have sufficient spacing from each other (in the medium wave range typically a 9 kHz channel raster) so that the sidebands do not overlap. It is also important to place the mixed-in carriers exactly on the 9 kHz raster of the wave plan on which the IQ recording is based. If a mixed-in carrier lies outside this raster, audible **whistling interference** arises from beating with the carrier of the adjacent raster frequency. The pitch of the whistle typically corresponds to the difference between the frequency of the mixed-in carrier and the adjacent raster frequency in the IQ spectrum – a carrier at 1000 kHz next to a station on the raster frequency 999 kHz thus produces, for example, a 1 kHz whistle. In addition, all carriers including their bandwidth must lie within the frequency range of the recording.
* **Audio bandwidth:** The audio bandwidth of each carrier is limited (e.g., to 4.5 kHz), which corresponds to the bandwidth of AM transmitters of the time and avoids interference with adjacent channels.
* **Level and overload:** The peak values of the individual carriers add up. The more stations run at the same time, the lower the level of each individual carrier must therefore be, so that the sum signal does not overload the signal converter. Overload is audible as distortion and intermodulation (additional whistles). This is also why the achievable SNR per carrier decreases with the number of carriers (term −10·log₁₀(M) in the [SNR definition](/en/docs/getting_started/auswahlhilfe/snr_definition/)). When mixing into a recording, the level ratio of the additional carriers to the recording is set in COHIWizard with the slider *Mixer*; the COHI-Player has a level parameter in its configuration and the modulation depth in the station list for this. With smiSDR and FPGA upconverter, the COHI-Player slowly lowers the level automatically when an overload is imminent instead of clipping the signal.
* **Computing power:** Since modulation takes place in real time, the number of simultaneous carriers is limited by the computing power. With the COHI-Player on the Raspberry Pi 4 it is fewer than 25 streams with the STEMLAB and fewer than 14 with the fl2k dongle; the Raspberry Pi 5 manages more than 50 and 40 respectively. With the fl2k dongle, which unlike the STEMLAB has no signal processing of its own (FPGA), the limits are thus tighter (see [Platforms and performance](/en/docs/documentation/software/#cohi-player)). On PCs, performance depends heavily on the CPU.
* **Network:** Uninterrupted playback of internet radio streams requires a stable internet connection, preferably via LAN cable.

### Dynamic propagation

A real medium wave band is not static: during the day only the nearby stations are heard via ground wave, at dusk and at night the band opens and many distant stations come in via sky wave; thunderstorms make themselves noticeable as crackling. The COHI-Player can reproduce this: in the modes COHI-Stream and COHI-Player+Stream the field strength of each additional carrier can be controlled via the network during playback. The values are supplied by the [AMWaveSynthPropagationSimulator](https://github.com/radiolab81/AMWaveSynthPropagationSimulator) by radiolab81. It knows the locations and powers of the transmitters and the location of the receiver and calculates the field strength with ground and sky wave for date and time; it can also place thunderstorm cells on the map, which become audible on all stations as lightning noise (sferics). A plugin even turns the receiver into a rotatable loop antenna whose directivity emphasizes or suppresses individual stations. More on this under [Community Projects](/en/docs/documentation/projekte/) and in the [README of the COHI-Player](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) (section 2.5).
