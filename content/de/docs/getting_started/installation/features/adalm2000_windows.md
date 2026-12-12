---
title: "adalm2000_windows"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein adalm2000_windows"
---

## ADALM2000 anschließen

Die vom ADALM2000 benötigte Bibliothek libm2k installiert das Setup-Tool automatisch, sobald ein ADALM2000-Treiber ausgewählt ist (Windows: die libm2k-DLLs und auf Wunsch die USB-Treiber von Analog Devices). Nur wenn das fehlschlägt, installieren Sie libm2k bitte manuell von der [Release-Seite auf GitHub](https://github.com/analogdevicesinc/libm2k/releases). Schließen Sie den ADALM2000 danach per USB an den PC an.

**Wichtig: externer Tiefpass.** Der ADALM2000 hat am DAC-Ausgang keine guten Anti-Aliasing-Filter. Die entstehenden Spiegelfrequenzen liegen zwar oberhalb des abgespielten Bandes, können im Radio aber Störgeräusche verursachen. Schalten Sie daher einen Tiefpass mit einer Grenzfrequenz von etwa 1,7 – 1,8 MHz (Ende des Mittelwellenbandes) zwischen den Ausgang des ADALM2000 und das Koppelgerät; gute Erfahrungen gibt es mit einem passiven Butterworth-Filter 4. Ordnung.

Messungen und Erfahrungen finden Sie in den [Test-Reports zum ADALM2000](/de/docs/documentation/testberichte/adalm2000/).
