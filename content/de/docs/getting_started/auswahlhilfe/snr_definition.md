---
title: SNR-Definition
linkTitle: SNR-Definition
date: 2026-02-19
weight: 1
description: >
---

Die Definition der Grund-SNR eines Digitizers entspricht der im [Report 2023](https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_Report2023_dt.pdf). Sie beträgt theoretisch bei N bit Auflösung ohne Oversampling und Filterung: 

```SNR_q = 6.02*N + 1.76 dB.``` 

Rechnet man die typischen Oversampling-Werte bei Abspielen eines MW-Bandes (BW = 1250 kHz) und die maximal bei Vollaussteuerung zulässige Signalleistung mit ein, so erhält man unter idealen Bedingungen: 

   ```SNR_eff = 6.02*N + 1.76 + 10*np.log10(OS) - 10*np.log10(M)```

wobei OS der Oversampling-Faktor und M die Anzahl der Trägerfrequenzen im Spektrum sind.

Wie im [Report 2023](https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_Report2023_dt.pdf) diskutiert, ist diese Definition der SNR nicht universell. An sich wird sie ja als Verhältnis aus Nutzsignalleistung und Rauschleistung im Nutzfrequenzband definiert. Das Nutzsignal ist aber eigentlich das in den Seitenbändern enthaltene Audiosignal. Somit müsste man anstelle der Trägeramplitude die über das AM-Seitenband (bei MW 4.5 kHz breit) integrierte Signalleistung durch die im gleichen Band vorhandene Rauschleistung dividieren. Die Seitenbandleistung hängt aber von mehreren Details der Modulation
(Modulationsgrad, spektrale Formung der Seitenbänder, Audiospektrum…) ab und ist daher nicht so eindeutig zu bestimmen. Wenn man diese Definition anwendet, ist die berechnete SNR typischerweise um 25 - 30 dB geringer als wenn man auf den Trägerpeak bezieht. Aufgrund der genannten Komplikationen wird für die Charakterisierung der Signalwandler die oben beschriebene einfachere Definition verwendet.

Beispielhafte Auswertungen finden sich im [Testbericht](/de/docs/documentation/testberichte/snr_messungen/).

## Einordnung der SNR-Kategorien in der Auswahlhilfe

Die Kategorie „50–85 dB“ umfasst Wandler mit 12 bis 14 bit und niedriger Abtastrate (ADALM2000 sowie künftig z. B. smiSDR oder parlioSDR). Die Obergrenze von 85 dB ist die theoretische Quantisierungs-SNR eines 14-bit-DAC (```SNR_q = 6.02*14 + 1.76 dB```). Nach der obigen Definition (Oversampling-Gewinn, 29 Träger) ergeben sich für 14 bit bei 5–12,5 MS/s etwa 75–78 dB. In der Praxis begrenzt außerdem die digitale Signalkette im Rechner die erreichbare SNR auf etwa 65–70 dB, unabhängig von der DAC-Breite (siehe [COHI-Player-README, Abschnitt 5.5](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md)).
