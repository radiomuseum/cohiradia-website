---
title: Tatsächlich < 100€, PC (nicht im Preis enthalten) + OSMO fl2k-Dongle
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Auswahl für < 100€ (exklusive PC), max. SNR bei 29 gleich starken Trägern 40dB, Bandbreite begrenzt auf LW, MW und 49m SW
---

**Diese Option ist tatsächlich für < 100€ (excl. PC) erwerbbar:**

**Vorteile:**

* low cost
* unkompliziertes Setup
* relativ kompakt (je nach PC)

**Nachteile:**

* nur 8 bit Auflösung, daher SNR begrenzt, aber ausreichend für die meisten LW und MW-Bänder sowie (meist) KW 49m
* Datenrate durch USB-Port begrenzt. Mit dem Universal-Treiber des COHIWizard ab Version 2.3 sind auf aktuellen PCs auch nicht zu hochfrequente KW-Bänder möglich; die Einschränkungen im ['Testbericht']({{< relref "/docs/documentation/Testberichte/OSMO_fl2k_Frequenzabdeckung/_index.md" >}}) beziehen sich auf den älteren Treiber `fl2k_stream`.
* höhere Rechenleistung auf dem PC gefordert als bei FPGA-gestützten Systemen
* nur USB/VGA-Dongles mit Fresco-Chipset unterstützt, Verfügbarkeit wegen Auslaufens der Herstellung begrenzt, Zukunft ungewiss.

**Software-Unterstützung:**

COHIWizard (ab Version 2.3 auch mit Webradio-Streams und Senderlisten), [COHI-Player](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md) (inkl. Webradio-Streams und Senderlisten)

**Bitte beachten:**

* Beim Hineinmischen von Webradio-Streams oder Audiodateien in eine IQ-Aufzeichnung die Träger genau auf das 9-kHz-Raster der Aufzeichnung legen, sonst entstehen Pfeiftöne.
* Für Webradio-Streams wird eine kabelgebundene LAN-Verbindung empfohlen.
* Der COHI-Player spielt nur Aufzeichnungen, deren Dateiname auf `_0.wav` endet.
* Unter Windows gibt der COHI-Player nur IQ-Aufzeichnungen wieder; Webradio-Streams unter Windows bietet der COHIWizard.

Technische Evaluierung siehe ['SNR-Messungen']({{< relref "/docs/documentation/Testberichte/snr_messungen/_index.md" >}}) und ['OSMO-fl2k-Frequenzabdeckung']({{< relref "/docs/documentation/Testberichte/OSMO_fl2k_Frequenzabdeckung/_index.md" >}})
