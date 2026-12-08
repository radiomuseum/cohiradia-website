---
title: Raspberry Pi (mindestens V4, 4GB) + OSMO fl2k-Dongle
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Auswahl für < 300€, max. SNR bei 29 gleich starken Trägern 40dB, Bandbreite begrenzt auf LW, MW und 49m SW
---

**alternative Möglichkeiten bei dieser Perfomance:**

aktuell keine

**Vorteile:**

* mittlere Preislage
* unkompliziertes Setup
* kompakteste Lösung
* standalone
* automatische Wiedergabe nach dem Hochfahren bei Verwendung des COHI-Player
* mit dem COHI-Player auch Wiedergabe von Webradio-Streams möglich, auch hineingemischt in IQ-Aufzeichnungen

**Nachteile:**

* nur 8 bit Auflösung, daher SNR begrenzt, aber ausreichend für die meisten LW und MW-Bänder sowie KW 49m
* Datenrate durch USB-Port begrenzt, nähere Details siehe ['hier']({{< relref "/docs/documentation/Testberichte/OSMO_fl2k_Frequenzabdeckung/_index.md" >}})
* Raspberry Pi 4: nur COHI-Player und COHI-Stream (weniger als 14 Streams); COHI-Player+Stream und der COHIWizard erfordern einen Raspberry Pi 5.
* höhere Rechenleistung auf dem Raspberry Pi gefordert als bei FPGA-gestützten Systemen
* nur USB/VGA-Dongles mit Fresco-Chipset unterstützt, Verfügbarkeit wegen Auslaufens der Herstellung begrenzt, Zukunft ungewiss.

**Software-Unterstützung:**

COHIWizard (nur Raspberry Pi 5; ab Version 2.3 auch mit Webradio-Streams und Senderlisten), [COHI-Player](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) (inkl. Webradio-Streams und Senderlisten)

**Bitte beachten:**

* Beim Hineinmischen von Webradio-Streams oder Audiodateien in eine IQ-Aufzeichnung die Träger genau auf das 9-kHz-Raster der Aufzeichnung legen, sonst entstehen Pfeiftöne.
* Für Webradio-Streams wird eine kabelgebundene LAN-Verbindung empfohlen.
* Der COHI-Player spielt nur Aufzeichnungen, deren Dateiname auf `_0.wav` endet.

**Audio-Beispiel zum Testhören:**

Bandscan durch ein synthetisches Spektrum mit 29 Trägern, das C.P. Gallenmiller mit einem Telefunken 8001W aus dem Jahr 1939 aufgenommen hat.

<audio controls>
  <source src="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/documentation/test_data/Bandscans/Bandscan AM2 FL2K + COHIWizard_c.mp3" type="audio/mpeg">
  Ihr Browser unterstützt das Audio-Element nicht.
</audio>


**Technische Evaluierung**:
Berichte siehe ['SNR-Messungen']({{< relref "/docs/documentation/Testberichte/snr_messungen/_index.md" >}}) und ['OSMO-fl2k-Frequenzabdeckung']({{< relref "/docs/documentation/Testberichte/OSMO_fl2k_Frequenzabdeckung/_index.md" >}})
