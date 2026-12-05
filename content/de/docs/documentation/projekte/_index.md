---
title: Community Projekte
linkTitle: Community Projekte
weight: 2
description: >
  Aktivitäten anderer Communities und komplementäre Projekte.
---
---

## Interessante alternative Archive

Neben COHIRADIA sind noch folgende Archive bekannt, die ebenfalls interessantes Breitbandmaterial beinhalten:

* [My DX Travel Logs](https://www.donmooredxer.com)  
  Viele lateinamerikanische Aufzeichnungen und ein paar LW-Aufnahmen auf denen auch europäische Sender auftauchen. 
* [The Radio Spectrum Archive](https://spectrumarchive.org)  
  Aufzeichnungen aus USA, z.T digitalisierte Analog-Aufnahmen mit Videorecordern bis zurück nach 1986
* [Perseus WAV Files by Günter Lorenz](http://pira.fmlist.org/perseus/)  
   Europäisches Archiv mit eher kurzen Sequenzen ab 2009

## Zusammenarbeit mit radiolab81

Seit November 2026 arbeitet COHIRADIA mit [radiolab81](https://github.com/radiolab81) zusammen. Ergebnisse dieser Zusammenarbeit sind direkt in den [COHI-Player](/de/docs/documentation/software/#cohi-player) eingeflossen (Versionsangaben laut README des COHI-Players):

* **1.1.0 / 1.2.0:** Ausgabe auf smiSDR und parlioSDR mit DAC-Breiten von 8 bis 14 bit
* **1.1.1 / 1.2.0:** Fernsteuerung der Feldstärke jedes Senders und Gewittersimulation (Sferics) über das Protokoll des AMWaveSynth, Kopplung an den AMWaveSynthPropagationSimulator
* **1.2.1 / 1.2.4:** Echtzeit-Taktung der Ausgabe für ruckelfreie Wiedergabe mit smiSDR und parlioSDR
* **1.2.3:** I/Q-Basisband-Streaming für smiSDR mit FPGA-Digital-Upconverter
* **1.2.5:** Der Installer des COHI-Players kann den AMWaveSynthPropagationSimulator auf Wunsch mitinstallieren.

Der AMWaveSynth selbst ist dabei nicht Teil des COHI-Players: Übernommen wurde sein Steuerprotokoll. Der AMWaveSynthPropagationSimulator ist ein eigenständiges Programm, das auf demselben oder einem anderen Rechner laufen kann und seine Werte über das Netzwerk an den COHI-Player schickt.

Auch in den [COHIWizard](/de/docs/documentation/software/#cohiwizard) ist Code von radiolab81 eingeflossen: Seit November 2026 enthält die Version 2.3 Treiber für smiSDR und parlioSDR (`smisdr_iq`, `smisdr_raw` und die Universal-Treiber `smisdr_iq_universal` und `smisdr_raw_universal`), mit denen auch Webradio-Streams und Audiodateien zugemischt werden können. Das Setup-Tool bietet diese Treiber derzeit nur unter Linux an.

## Software-Projekte von radiolab81

Die folgenden Programme richten sich an Nutzerinnen und Nutzer, die unter Linux arbeiten und etwas IT-Erfahrung mitbringen:

* **[AMWaveSynthPropagationSimulator](https://github.com/radiolab81/AMWaveSynthPropagationSimulator):** berechnet aus Senderdaten (z. B. aus einem alten WRTH) für einen frei wählbaren Empfangsort die Boden- und Raumwellenausbreitung nach vereinfachten Modellen (ITU-R P.368 / P.1147), abhängig von Jahres- und Tageszeit. Damit steuert er die Feldstärke der Sender im AMWaveSynth bzw. im COHI-Player, sodass Dämmerung, Tag- und Nachtempfang hörbar werden.
* **[AMWaveSynth](https://github.com/radiolab81/AMWaveSynth):** erzeugt viele gleichzeitig laufende AM-Sender für Lang- und Mittelwelle. Die Audiosignale kommen über das Netzwerk (UDP), das HF-Signal wird z. B. mit dem fl2k ausgegeben. Ableger sind [HDRadio_AMWaveSynth](https://github.com/radiolab81/HDRadio_AMWaveSynth) und [FPGA_AMWaveSynth](https://github.com/radiolab81/FPGA_AMWaveSynth).
* **[COHIRADIA-Streamer](https://github.com/radiolab81/COHIRADIAStreamer):** Desktop-Programm (liquid-dsp/Qt) zum Abspielen von COHIRADIA-IQ-Aufzeichnungen auf smiSDR, fl2k und anderen netzwerkfähigen SDRs von radiolab81.

## Hardware-Projekte von radiolab81

Beide Projekte sind kostengünstige Alternativen zum fl2k-Dongle, dessen Chip nicht mehr hergestellt wird. Sie werden vom COHI-Player und vom COHIWizard (derzeit nur unter Linux) unterstützt, befinden sich aber noch in aktiver Entwicklung und erfordern Bastelgeschick. Vom COHIRADIA-Team selbst wurden sie noch nicht getestet; das ist geplant.

* **[smiSDR](https://github.com/radiolab81/smisdr):** macht einen Raspberry Pi 4 über dessen Secondary Memory Interface (SMI) zum Signalwandler, der seine Daten per Ethernet erhält. Unterstützt werden DACs mit 8 bis 14 bit und Abtastraten bis 25 MS/s, optional mit FPGA-Erweiterungen (z. B. Digital-Upconverter).
* **[parlioSDR](https://github.com/radiolab81/parlioSDR):** dasselbe Prinzip mit einem Mikrocontroller ESP32-P4 (Parallel-IO-Schnittstelle PARLIO), Daten ebenfalls per Ethernet; derzeit sind Abtastraten von 5 bis 12,5 MS/s vorgesehen.

## GNU-Radio-Lösungen (Rückblick)

Bevor der fl2k-Dongle in die COHIRADIA-Software integriert wurde, wurde er im [Radio-Bastler-Forum](https://www.radio-bastler.de/forum/index.php?thread/27410-cohiradia-player-unter-gnu-radio/) zusammen mit GNU Radio zur Wiedergabe von COHIRADIA-Aufzeichnungen eingesetzt. Zu dieser Lösung wurden die letzten Beiträge im Januar 2025 veröffentlicht; es ist also unklar, ob diese Linie weiterverfolgt wird. Einen Vergleich der Signalqualität mit dem COHIWizard enthält der Testbericht [SNR-Messungen](/de/docs/documentation/testberichte/snr_messungen/).

## Anwendungsbeispiele

Die folgenden beiden Videos zeigen die Wiedergabe mit dem fl2k-System an zwei alten Empfängern durch Gerald Gauert, der u. a. die Ausstellung [100 Jahre Rundfunk](https://www.youtube.com/watch?v=qlJWguweo4U) im Museumshof Chörau betreut:

* [Beispielvideo Anwendung fl2k A](https://youtu.be/RRBtvOd3pog)
* [Beispielvideo Anwendung fl2k B](https://youtu.be/4jC2XtWUFI8)

<!-- comment -->