---
title: Software
linkTitle: Software
date: 2026-01-01
weight: 1
description: >
  Übersicht über die für Cohiradia bereitgestellte Software.
---

## Allgemeines

Für COHIRADIA stehen zwei gleichwertige, offiziell bereitgestellte Programme zur Verfügung, die sich in ihrem Einsatzzweck ergänzen:

* **[COHIWizard](#cohiwizard):** die umfangreiche Software für PC (Windows und Linux) und Raspberry Pi 5. Neben der Wiedergabe der Breitbandaufnahmen bietet sie zahlreiche Werkzeuge, etwa zum Betrachten, Kommentieren, Umrechnen und Synthetisieren von Aufnahmen. Ab Version 2.3 kann sie außerdem Webradio-Streams und lokale Audiodateien in Echtzeit als AM-Träger ausgeben bzw. in IQ-Aufzeichnungen hineinmischen. Sie unterstützt die Signalwandler STEMLAB, OSMO fl2k und ADALM2000 sowie unter Linux auch smiSDR und parlioSDR.
* **[COHI-Player](#cohi-player):** die schlanke, ohne manuelle Bedienung auskommende Abspielsoftware, besonders für Stand-Alone-Systeme mit dem Raspberry Pi 4/5 (aber auch für PCs). Sie spielt IQ-Aufzeichnungen nach dem Einschalten automatisch ab und kann zusätzlich Webradio-Streams als AM-Träger ausgeben bzw. in IQ-Aufzeichnungen hineinmischen. Sie unterstützt die Signalwandler STEMLAB und OSMO fl2k sowie smiSDR und parlioSDR.

Beide Programme verwenden dasselbe erweiterte M3U-Format für Senderlisten. Eine im COHIWizard erstellte Senderliste kann also auch im COHI-Player abgespielt werden.

Welche Kombination aus Computer, Signalwandler und Software für Sie passt, zeigt die [Installationsanleitung](/de/docs/getting_started/installation/).

<a id="cohiwizard"></a>

## COHIWizard

Der COHIWizard ermöglicht das Abspielen der im Archiv gehosteten Breitbandaufnahmen auf analogen Radios, stellt aber darüber hinaus auch etliche nützliche Werkzeuge zur Verfügung. Aktuell (Version 2.3) sind diese:
* Player mit drei Betriebsarten: nur IQ-Aufzeichnung, IQ-Aufzeichnung mit zusätzlichen Audio-Trägern (Lautstärkeverhältnis über den Regler *Mixer*) und nur Audio-Träger aus einer Senderliste (Webradio-Streams oder lokale Audiodateien)
* Download von IQ-Aufzeichnungen und Senderlisten (M3U) aus dem COHIRADIA-Archiv direkt im Programm
* Viewer für die Inspektion der Spektren
* Annotator zur Kommentierung eigener Aufnahmen
* Resampling von Aufnahmen auf vom STEMLAB125-14 unterstützte Samplingraten
* Wav-Header-Editor zum Nacheditieren oder Erstellen der wav-Header
* Synthesizer für das Erstellen eigener AM-Bänder (Modulation beliebig vieler Träger mit Audioinhalten beliebiger Wahl)
* Station Editor zum Erstellen und Bearbeiten von Senderlisten im erweiterten M3U-Format

Die Oberfläche gibt es in drei Varianten (Skins): Skin 5 für PC-Bildschirme sowie Skin 2 und 3 für 7"-Displays, z. B. am Raspberry Pi.

Die aktuelle, empfohlene Version ist **COHIWizard 2.3**. Sie liegt auf GitHub im Branch [cohiwizard_v2.3](https://github.com/hermy-sf/COHIWizard/tree/cohiwizard_v2.3); der Branch `main` enthält vorläufig noch die Vorgängerversion 2.2. Ab Version 2.3 läuft der COHIWizard immer aus dem offenen Python-Quellcode in einer eigenen virtuellen Python-Umgebung. Installation, Updates und die Auswahl der Module und Gerätetreiber übernimmt das Setup-Tool `cohi_setup.py`, das auch die von den Treibern benötigte externe Software (ffmpeg, osmo-fl2k, Zadig, libm2k) mitinstalliert. Die Zip-Datei mit der exe-Datei, die bis Version 2.2 verwendet wurde, wird nicht mehr benötigt.

Die Schritt-für-Schritt-Anleitungen finden Sie in der [Installationsanleitung](/de/docs/getting_started/installation/), alle Details in der [README-Datei](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/README.md) und im [Benutzerhandbuch v2.3](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (englisch; möglicherweise wird das pdf in Ihrem Browser nicht angezeigt, ein Download ist aber dennoch möglich).

Für [Berichte](https://www.radiomuseum.org/forum/software_fuer_cohiradia_details_und_problemloesungen.html) und Bugreports zu Version 2.3 bin ich dankbar, denn sie helfen dabei, Probleme rasch zu beseitigen.

<a id="windows"></a>

### Windows-10/11
Für Windows gibt es einen Installer, der **keine Administratorrechte** benötigt und ein eigenes Python mitbringt. Die erste Installation der Python-Pakete kann 10–30 Minuten dauern.

[<img src="https://cohiradia.radiomuseum.org/download/software/Button_Download.PNG" width="200" height="70" />](https://cohiradia.radiomuseum.org/download/software/COHI_installer_v1.1/Output/COHIWizard_Setup_2.3.exe)

Alternativ kann ein bereits installiertes Python verwendet werden: Dazu startet man [`cohi_setup.bat`](https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.bat).

<a id="linux"></a>

### LINUX
Unter Linux (getestet mit Debian 12 und 13 auf x86_64-PCs) wird das Setup-Tool mit dem System-Python gestartet:

```bash
wget https://raw.githubusercontent.com/hermy-sf/COHIWizard/cohiwizard_v2.3/sources/cohi_setup.py
python3 cohi_setup.py
```

Auf dem **Raspberry Pi 5** (getestet mit Debian 13 Trixie) funktioniert die Installation genauso; dort sollte in der Konfiguration Skin 2 oder 3 eingestellt werden. Der Raspberry Pi 4 ist für den COHIWizard nicht geeignet.

<a id="experimentelleV"></a>

### Experimentelle Versionen

Neue Funktionen entstehen jeweils in eigenen Entwicklungsbranches im [GitHub-Repository](https://github.com/hermy-sf/COHIWizard). Solche Versionen enthalten die neuesten Werkzeuge, können aber unerwartetes Verhalten zeigen und werden daher nicht offiziell empfohlen. Den GitHub-Branch wählen Sie im Fenster des Setup-Tools aus.

### Vorgängerversionen

Wer bereits Vorgängerversionen des aktuellen COHIWizard kennt und ggf. installiert hat, findet im [Software Archiv](alte-versionen.html) alte Versionen bis hin zum RFCorder, der die erste einfache Abspielsoftware darstellt, die für COHIRADIA entstanden ist. Dort liegt auch die letzte Zip-Datei der Version 2.2. Alle diese Vorgängerversionen müssen aber als veraltet angesehen werden und werden auch nicht mehr gewartet.

### Hardware-Unterstützung

Der Player-Teil des COHIWizard ist mit einem Gerätetreiber-System ausgestattet. Damit ist es möglich, unterschiedliche für COHIRADIA geeignete Hardwareprodukte für die Generierung der analogen Antennensignale zu verwenden. Ab Version 2.3 gibt es zwei Treiberfamilien, die im Setup-Tool ausgewählt werden:

* **Universal-Treiber (empfohlen):** `stemlab_universal`, `fl2k_universal`, `ADALM2000_universal` sowie `smisdr_iq_universal` und `smisdr_raw_universal` für smiSDR/parlioSDR. Sie unterstützen alle drei Betriebsarten des Players (IQ-Aufzeichnung, IQ-Aufzeichnung mit Audio-Trägern, nur Audio-Träger). Die rechenintensiven Teile (Upsampling, Synthese der Audio-Träger, Mischen) laufen in C++-Bibliotheken statt in einer ffmpeg-Pipeline.
* **Referenztreiber:** `stemlab_125_14`, `fl2k_stream` und `ADALM2000`. Das sind die Treiber der Version 2.2. Sie spielen nur IQ-Aufzeichnungen ab und bleiben zum Vergleich und als Rückfallebene erhalten.

Für smiSDR und parlioSDR gibt es außerdem die Treiber `smisdr_iq` und `smisdr_raw` (nur IQ-Wiedergabe). Aufnehmen ist nur mit den STEMLAB-Treibern in der Betriebsart „nur IQ-Aufzeichnung“ möglich.

1. **STEMLAB125-14:** Dies ist das Gerät, für das der COHIWizard ursprünglich geschrieben wurde. Wiedergabe und Recording laufen über eine TCP-Verbindung (LAN-Schnittstelle). Mit 14 Bit Auflösung und 125MSamples/s bietet diese Lösung sehr hohe Daten- und Signalqualität für beliebige AM-Bänder bis max. 60 MHz und ist von allen Geräten bisher am besten getestet. Das günstigere STEMLAB 125-10 kann ebenfalls verwendet werden.

1. **OSMO fl2k:** Dabei handelt es sich um einen [USB zu VGA-Adapter](https://osmocom.org/projects/osmo-fl2k/wiki), der von verschiedenen Usergruppen als schneller 8-Bit DAC verwendet wird. Mit seinen nur 8 Bit Auflösung ist dieses sehr kostengünstige Gerät natürlich kein vollwertiger Ersatz für das STEMLAB, aber es genügt für viele Wiedergabe-Standardanwendungen durchaus, wie [Beispiele](https://youtu.be/4jC2XtWUFI8) zeigen. Der Universal-Treiber `fl2k_universal` verwendet ein effizientes Polyphasenfilter und spielt MW-, LW- und nicht zu hochfrequente KW-Aufzeichnungen auf aktuellen PCs zuverlässig ab (höhere KW-Bänder, z. B. 22 m, funktionieren nicht mehr gut); die im [Testbericht](/de/docs/documentation/testberichte/osmo_fl2k_frequenzabdeckung/) beschriebenen Einschränkungen betreffen den Referenztreiber `fl2k_stream`. **ACHTUNG**: Nur Adapter mit dem Fresco Logic FL2000 Chip sind geeignet, bitte die (auch nicht mehr ganz aktuellen) Hinweise auf der [Osmocom-Wiki](https://osmocom.org/projects/osmo-fl2k/wiki) zu beachten, da dieser Chip nicht mehr hergestellt wird, und daher zunehmend Adapter mit anderen Chips verkauft werden. Bitte dies bei der Beschaffung des Adapters also zu beachten, sonst ist das Ergebnis negativ !

1. **ADALM2000:** Dieser Treiber erlaubt die Wiedergabe von IQ-Files mit oberen Bandgrenzfrequenzen bis zu 2.5 MHz auf dem [ADALM2000](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm2000.html). Dies ist ein im Vergleich zum STEMLAB125-14 kostengünstiges, USB-betriebenes Modul mit 2 ADC- und 2 DAC-Kanälen zu je 12 Bit Auflösung sowie einem GPIO-Port. Es kann als Oszilloskop, Funktionsgenerator oder Logikanalysator betrieben werden, erlaubt aber auch die Wiedergabe von COHIRADIA-IQ-Files. Durch die Verwendung von USB2.0 ist die obere Grenzfrequenz mit etwa 2500 kHz limitiert. Dies genügt für LW und MW, erlaubt die Wiedergabe von KW-Aufzeichnungen aber nur mit einem Trick: Durch Einstellen eines geeigneten Wertes im Feld 'LO-Offset' (z.B. -4000kHz für das 49m-Band) kann das Signal ins Mittelwellenband des Radios heruntergemischt und abgehört werden. Erste Tests ergaben für MW und LW brauchbare Wiedergabe mit besserer Dynamik als das fl2k. Da der ADALM2000 am DAC-Ausgang keine guten Anti-Aliasing-Filter besitzt, wird ein externer Tiefpass mit einer Grenzfrequenz von etwa 1,7 – 1,8 MHz dringend empfohlen (Details im [Testbericht](/de/docs/documentation/testberichte/adalm2000/)).

1. **smiSDR / parlioSDR:** Kostengünstige Signalwandler von [radiolab81](https://github.com/radiolab81) (Raspberry Pi 4 bzw. ESP32-P4 mit DAC, Anschluss über das Netzwerk), siehe [Community-Projekte](/de/docs/documentation/projekte/). Die Treiber gibt es in zwei Varianten: `smisdr_iq` überträgt IQ-Daten, die Hochmischung erfolgt im FPGA bzw. im Software-DUC des ESP32-P4; `smisdr_raw` überträgt fertige HF-Samples, die Hochmischung erfolgt auf dem PC. Ein Spitzenbegrenzer schützt die DAC-Stufe vor Übersteuerung. Diese Treiber bietet das Setup-Tool derzeit nur unter Linux an; vom COHIRADIA-Team wurden die Geräte selbst noch nicht getestet.

Sowohl (2) als auch (3) punkten zwar durch deutlich geringere Kosten als ein STEMLAB, die Umrechnung der komplexen Basisbanddaten in das Zielband erfolgt aber auf dem PC, da sie nicht wie das STEMLAB über ein FPGA verfügen. Die C++-Bibliotheken der Universal-Treiber halten die nötige Rechenleistung gering, an die Signalqualität des STEMLAB reichen ADALM2000 und fl2k aber nicht heran.

<a id="cohi-player"></a>

## COHI-Player

Der COHI-Player von Claus Peter Gallenmiller ist eine schlanke Abspielsoftware, die einen Raspberry Pi oder PC in eine kleine „Sendestation“ für historische Radios verwandelt. Er kommt ohne manuelle Bedienung aus: Nach dem Start spielt er automatisch alle Breitband-IQ-Aufzeichnungen ab, die auf einem USB-Stick oder in einem internen Verzeichnis gespeichert sind. Damit eignet er sich besonders für Sammlungen, Ausstellungen und Museen. Als Signalwandler werden das STEMLAB (Red Pitaya), der OSMO fl2k-Dongle sowie die Community-Projekte [smiSDR](https://github.com/radiolab81/smisdr) und [parlioSDR](https://github.com/radiolab81/parlioSDR) von radiolab81 unterstützt (siehe [Community-Projekte](/de/docs/documentation/projekte/)).

### Betriebsarten

* **COHI-Player:** Wiedergabe von Breitband-IQ-Aufzeichnungen (wav-Dateien), z. B. historischer Aufnahmen des kompletten Mittelwellenbands aus dem COHIRADIA-Archiv.
* **COHI-Stream:** Aktuelle **Webradio-Streams** (MP3/AAC/M3U) werden gleichzeitig als AM-Träger auf frei wählbaren Frequenzen ausgegeben – jeder Sender mit eigener Trägerfrequenz und Audiobandbreite. Über M3U-Playlists lassen sich auch lokale Audiodateien als Quelle verwenden. Eine Beispielliste mit 31 Webradio-Sendern (viele davon mit Musik der 1920er- bis 1960er-Jahre) ist enthalten, die Senderliste kann direkt im Programm bearbeitet werden. Neben CSV-Listen werden erweiterte M3U-Listen unterstützt, die Sender und Playlists in einer Datei enthalten.
* **COHI-Player+Stream:** Kombination aus beidem – Webradio-Streams (bzw. lokale Audiodateien über M3U-Playlists) werden als zusätzliche Träger in eine statische IQ-Aufzeichnung **hineingemischt**.

Für Webradio-Streams ist eine Internetverbindung nötig; um Aussetzer im Ton zu vermeiden, wird eine kabelgebundene LAN-Verbindung dringend empfohlen.

### Plattformen und Leistungsfähigkeit

Unter Linux bzw. Raspberry Pi OS stehen alle drei Betriebsarten zur Verfügung. Unter Windows ist nur die Betriebsart COHI-Player (Wiedergabe von IQ-Aufzeichnungen mit STEMLAB, fl2k oder smiSDR/parlioSDR) möglich, da die für die Streams nötigen C++-Tools nicht für Windows bereitgestellt werden.

Auf dem Raspberry Pi gelten laut Bedienungsanleitung etwa folgende Grenzen (Richtwerte, abhängig von Datenrate und Stabilität der Streams):

| Betriebsart | Raspberry Pi 4 | Raspberry Pi 5 |
|---|---|---|
| COHI-Player mit STEMLAB | ✔ | ✔ |
| COHI-Player mit fl2k (Upconverter `cpp`) | ✔ | ✔ |
| COHI-Player mit fl2k (Upconverter `ffmpeg` oder `native`) | nicht möglich | ✔ |
| COHI-Stream mit STEMLAB | < 25 Streams | > 50 Streams |
| COHI-Stream mit fl2k | < 14 Streams | > 40 Streams |
| COHI-Player+Stream mit STEMLAB | IQ-Aufzeichnung + < 25 Streams | IQ-Aufzeichnung + > 50 Streams |
| COHI-Player+Stream mit fl2k | nicht möglich | IQ-Aufzeichnung + > 40 Streams |

Auf PCs hängt die Leistungsfähigkeit stark von der eingebauten CPU ab.

### Wichtige Hinweise

* Der COHI-Player findet nur Aufzeichnungen, deren Dateiname auf **`_0.wav`** endet (z. B. `MW_Berlin_1936_0.wav`). Unterverzeichnisse werden mit durchsucht, Folgedateien (`_1.wav`, `_2.wav`, …) werden automatisch angeschlossen.
* Der Ausgang liefert ein echtes HF-Signal im Mittelwellenbereich. Verbinden Sie ihn mit dem Radio nur über Kabel und ein [Koppelgerät](/de/docs/getting_started/koppelgeraet/) mit Trenntransformator, und beachten Sie die in Ihrem Land geltenden Vorschriften.

### Quellcode, Bedienungsanleitung und Installation

Der Quellcode ist auf GitHub im Repository [COHI-Player-Universal](https://github.com/CPG-Archive/COHI-Player-Universal) frei verfügbar. Die vollständige Bedienungs- und Konfigurationsanleitung findet sich in der [README-Datei](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md). Für den Raspberry Pi 4 und 5 stehen vorkonfigurierte Images zur Verfügung. Auf einem vorhandenen Raspberry Pi OS oder einem Debian/Ubuntu-basierten Linux-PC installiert der Installer `cohi_player_setup.py` den COHI-Player samt Desktop-Icons (**COHI-Player**, **Config COHI**, **COHI Update**); Updates erfolgen über das Icon **COHI Update**. Optional kann der Installer Beispieldateien laden und den AMWaveSynthPropagationSimulator mitinstallieren. Die Schritt-für-Schritt-Anleitungen finden Sie in der [Installationsanleitung](/de/docs/getting_started/installation/).

### Versionsgeschichte

Der COHI-Player wurde von Claus Peter Gallenmiller (CPG) geschrieben und wird seit Version 1.1 gemeinsam mit [radiolab81](https://github.com/radiolab81) (RL81) weiterentwickelt (siehe [Community-Projekte](/de/docs/documentation/projekte/)). Die wichtigsten Schritte laut [README](https://github.com/CPG-Archive/COHI-Player-Universal/blob/master/README.md):

| Version | Datum | Neu |
|---|---|---|
| 1.0.0 | | erste Version (CPG) |
| 1.1.0 | 10.11.2026 | Ausgabe auf smiSDR und parlioSDR mit DAC-Breiten von 8 bis 14 bit (RL81) |
| 1.1.1 | 11.11.2026 | Fernsteuerung der Feldstärke jedes Senders und Gewittersimulation (Sferics) über das AMWaveSynth-Protokoll, Kopplung an den AMWaveSynthPropagationSimulator (RL81) |
| 1.2.0 | 12.11.2026 | diese Erweiterungen in die Hauptlinie übernommen; neu: erweiterte M3U-Senderlisten und Pegelanpassung des Live-Anteils |
| 1.2.1 | 16.11.2026 | Echtzeit-Taktung der Live-Ausgabe, behebt Stottern bei COHI-Stream mit smiSDR/parlioSDR (RL81) |
| 1.2.2 | 20.11.2026 | Installer für Linux und Beispieldateien im M3U-Format (CPG) |
| 1.2.3 | 22.11.2026 | I/Q-Basisband-Streaming für smiSDR mit FPGA-Digital-Upconverter (RL81) |
| 1.2.4 | 23.11.2026 | Echtzeit-Taktung auch im reinen COHI-Player-Modus für ruckelfreie Wiedergabe mit smiSDR/parlioSDR (RL81) |
| 1.2.5 | 26.11.2026 | Installer: optionale Beispieldateien, optionale Installation des AMWaveSynthPropagationSimulator, Update-Prüfung und Selbst-Update, deutsche/englische Oberfläche (CPG) |

<!-- comment -->