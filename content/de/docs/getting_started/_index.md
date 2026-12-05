---
title: Getting Started
weight: 1
sidebar_root_for: self
menu:
  main:
    weight: 15
---
Ermöglicht wird COHIRADIA durch die Aufzeichnung und Wiedergabe digitalisierter Hochfrequenzsignale mittels Software-defined Radios (SDRs). Die Verwendung eines einheitlichen Datenformats garantiert dabei die Austauschbarkeit zwischen verschiedenen Plattformen.

Für die Wiedergabe benötigt man grundsätzlich folgende Elemente:

* einen Steuercomputer (kann auch ein kleiner Single board Computer wie ein Raspberry Pi sein)
* einen Signalwandler ([Beispiel](https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_deutsch_v2AbspannJazz.mp4#t=1352,1420)) 
* ein Koppelgerät ([Beispiel](https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_deutsch_v2AbspannJazz.mp4#t=1420,1480)) 
* geeignete Software ([Beispiel](https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_deutsch_v2AbspannJazz.mp4#t=1490,1562)) 
* ein Archiv mit digitalisierten Breitband-AM-Signalen

Für jedes dieser Elemente gibt es mehrere mögliche Realisierungsmöglichkeiten, je nach Anforderung und Budget. Wir weisen an dieser Stelle explizit darauf hin, dass über COHIRADIA keine Produkte verkauft werden, sondern dass die Plattform lediglich Informationen und Anleitungen sowie open-source-Software bereitstellt. Letztere wird vom COHIRADIA-Team selbst geschrieben, es gibt aber auch Alternativen von anderen SDR-affinen Gruppen (siehe Links am Ende dieses Kapitels). Für einen Teil der Hardware (insbesondere Computer und Signalwandler) werden kommerzielle Produkte eingesetzt. Ein anderer Teil der Hardware (z.B. die Koppelgeräte) kann von handwerklich/elektronisch geschickten Anwendern und Anwenderinnen selbst gefertigt werden. Abbildung 1 gibt einen schematischen Überblick unter Einbeziehung einiger aktuell getesteter Komponenten. 

**Entscheidungshilfe:** Um schnell zu einer Entscheidung für ein zu Ihnen passendes System zu kommen, benutzen Sie bitte die 'Auswahlhilfe' in der Navigationsleiste. Genauere Beschreibungen der Elemente finden Sie unter 'Koppelgerät', 'Signalwandler' und 'Computer'


{{% imgproc blockbild-buildingblocks_de_v1 Fit "1200x1000 webp" %}}
*Abbildung 1:* Schematischer Überblick über die benötigten Elemente mit exemplarischer Abbildung aktuell eingesetzter komponenten. Das Datenarchiv ist nicht dargestellt, es befindet sich in der Regel auf einem lokalen Speichermedium am Steuercomputer.
{{% /imgproc %}}

Wenn gewünscht, so ist eine breitbandige Aufzeichnung von AM-Signalen direkt von einer Antenne relativ einfach mit etlichen kommerziellen SDRs möglich. Die Wiedergabe erfordert allerdings SDRs mit Transmit-Ausgang oder geeignete schnelle Digital-Analogwandler mit entsprechender Firmware-Unterstützung. 

### Interessante alternative Software- und Hardware-Projekte

Neben der offiziellen COHIRADIA-Software ([COHIWizard](/de/docs/documentation/software/#cohiwizard), [COHI-Player](/de/docs/documentation/software/#cohi-player)) gibt es Projekte aus der Community, vor allem von [radiolab81](https://github.com/radiolab81), mit dem COHIRADIA eng zusammenarbeitet. Einige davon sind inzwischen direkt in den COHI-Player und den COHIWizard eingeflossen, etwa die Ausgabe auf die kostengünstigen Signalwandler smiSDR und parlioSDR, die Fernsteuerung der Senderfeldstärke und die Kopplung an einen Ausbreitungssimulator. Eine Übersicht finden Sie unter [Community-Projekte](/de/docs/documentation/projekte/).

