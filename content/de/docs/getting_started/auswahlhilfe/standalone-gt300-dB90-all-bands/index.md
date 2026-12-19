---
title: Raspberry Pi (mindestens V4, 4GB) + STEMLAB125-14
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Auswahl für > 600€, max. SNR bei 29 gleich starken Trägern min 90dB, Einsatz bis 60MHz (alle AM-Bänder)
---

**alternative Möglichkeiten bei dieser Perfomance:**

wenn noch verfügbar ist auch das deutlich billigere STEMLAB 125-10 geeignet (SNR etwas geringer, aber noch sehr gut), Produktion leider eingestellt.

**Vorteile:**

* unkompliziertes Setup
* kompakt
* standalone, 
* automatische Wiedergabe nach dem Hochfahren bei Verwendung des COHI-Player
* mit dem COHI-Player auch Wiedergabe von Webradio-Streams möglich, auch hineingemischt in IQ-Aufzeichnungen
* exzellente SNR-Werte
* bis 60 MHz einsetzbar, also LW, MW und alle KW-Bänder
* Signalaufzeichnung ist mit hoher Qualität möglich
* STEMLAB auch für andere Zwecke im Laborbetrieb einsetzbar (einfache Applikationen für Oszilloskop/Signalgenerator/Logikanalysator etc.)


**Nachteile:**

* Kosten > 600 Euro
* der COHIWizard erfordert einen Raspberry Pi 5

**Software-Unterstützung:**

COHIWizard (nur Raspberry Pi 5; ab Version 2.3 auch mit Webradio-Streams und Senderlisten), [COHI-Player](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) (inkl. Webradio-Streams und Senderlisten)

**Bitte beachten:**

* Beim Hineinmischen von Webradio-Streams oder Audiodateien in eine IQ-Aufzeichnung die Träger genau auf das 9-kHz-Raster der Aufzeichnung legen, sonst entstehen Pfeiftöne.
* Für Webradio-Streams wird eine kabelgebundene LAN-Verbindung empfohlen.
* Der COHI-Player spielt nur Aufzeichnungen, deren Dateiname auf `_0.wav` endet.

**Audio-Beispiel zum Testhören:**

Bandscan durch ein synthetisches Spektrum mit 29 Trägern, das C.P. Gallenmiller mit einem Telefunken 8001W aus dem Jahr 1939 aufgenommen hat.

<audio controls>
  <source src="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/documentation/test_data/Bandscans/Bandscan AM2 STEMLab_c.mp3" type="audio/mpeg">
  Ihr Browser unterstützt das Audio-Element nicht.
</audio>

**Technische Evaluierung**
Berichte siehe [SNR-Messungen](/de/docs/documentation/testberichte/snr_messungen/)
