---
title: PC (nicht im Preis enthalten) + ADALM 2000
date: 2026-02-04
weight: 10
_build:
  list: never
  render: always
description: >
    Auswahl für < 300€ (exklusive PC), max. SNR bei 29 gleich starken Trägern ca 50dB, Einsatz für LW, MW und KW 49m bei günstigen Samplingraten
---

Hinweis: Diese Variante wurde bisher noch am wenigsten getestet, daher noch wenig Erfahrung.

**alternative Möglichkeiten bei dieser Performance:**

aktuell keine

**Vorteile:**

* Mittlere Preisklasse, < 300€
* gute SNR-Werte
* die Treiberbibliothek libm2k installiert das Setup-Tool des COHIWizard automatisch
* ADALM 2000 auch für andere Zwecke im Laborbetrieb einsetzbar (einfache Applikationen für Oszilloskop/Signalgenerator/Logikanalysator etc.)

**Nachteile:**

* externer Tiefpass mit einer Grenzfrequenz von ca. 1,7 – 1,8 MHz nötig, da der ADALM2000 keine guten Anti-Aliasing-Filter besitzt (meist Selbstbau)
* durch den PC nicht sehr kompakt
* Datenrate durch USB2.0 begrenzt, daher kann es bei ungünstigen Samplingraten zu Stottern kommen, gut nur für LW und MW geeignet

**Software-Unterstützung:**

COHIWizard (ab Version 2.3 auch mit Webradio-Streams und Senderlisten); der COHI-Player unterstützt den ADALM2000 nicht.

**Bitte beachten:**

* Beim Hineinmischen von Webradio-Streams oder Audiodateien in eine IQ-Aufzeichnung die Träger genau auf das 9-kHz-Raster der Aufzeichnung legen, sonst entstehen Pfeiftöne.
* Für Webradio-Streams wird eine kabelgebundene LAN-Verbindung empfohlen.

Technische Evaluierung siehe ['Test-Reports zum ADALM2000']({{< relref "/docs/documentation/Testberichte/ADALM2000/_index.md" >}}).

