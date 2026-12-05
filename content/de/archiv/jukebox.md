---
title: COHI Jukebox
linkTitle: Jukebox
type: "archiv"
menu: { main: { weight: 12 } }
---

<img align="left" width="25%" vspace="10" hspace="30" src="https://www.radiomuseum.org/forumdata/users/24/Radio_hoeren_1924.jpg" /> 
COHIRadia hat sich von der Grundidee her der Konservierung historischer Breitbandsignale im Bereich des öffentlichen Rundfunks verpflichtet. Ein prinzipielles Problem dabei ist allerdings, dass es gerade aus der Frühzeit des Rundfunks bis herauf in die 80er Jahre praktisch keine Aufzeichnungen gibt.

Nun wäre es aber wünschenswert, gerade auf z.B. Radiogeräten der 20 - 50er Jahre Signale wiedergeben zu können, die zumindest von den Inhalten her zu diesen Geräten 'passen'. Die Rubrik **COHI Jukebox** versucht sich diesem Thema zu nähern, indem sie synthetische AM-Bänder im Bereich der Lang- und Mittelwelle zur Verfügung stellt, die auf einer Vielzahl von üblichen Trägerfrequenzen Inhalte und Musik der damaligen Zeit aufmoduliert haben. Um dies zu ermöglichen wurde von Claus Peter Gallenmiller und Hermann Scharfetter ein gemeinsames Pilotprojekt gestartet, in dem zunächst eine Software zur Generierung solcher AM-Bandsignale entwickelt und erste Probedaten generiert wurden. 

## Echoes of Bygone Radio Broadcasts
Eröffnet wird der Reigen der Recordings durch eine Aufnahme **Echoes of Bygone Radio Broadcasts: from 20's to 50's, Vol.1**, die sehr eindrucksvoll vermittelt, wie Radio damals tatsächlich geklungen haben könnte.

Auf den unterschiedlichen 'Sendern' findet sich einerseits ein reichhaltiges Musikprogramm aus der Schellack Sammlung von Claus Peter Gallenmiller und andererseits eine Auswahl von Ausschnitten aus Archivaufnahmen historischer Radiosendungen.

Das zweite File namens **Europa 1** ist strenggenommen noch nicht fertig aber der Beginn einer Sammlung von tatsächlich ausgestrahlten Rundfunksendungen auf zum damaligen Zeitpunkt zugeordneten Frequenzen der jeweiligen Rundfunkanstalten. Die Sendungen datieren aus 1960 bis 1983 und stammen z.T. aus privaten Bandaufzeichnungen, z.T. aber auch aus öffentlichen Archiven wie [archive.org](https://archive.org/). Besonderer Dank geht an A. Knedlik, der etliche Files aus seinem fantastischen Archiv (siehe digiandi.de) bereitgestellt hat. Eine laufende Erweiterung um weitere wichtige europäische Stationen ist in Arbeit.

Die Aufnahmen haben dasselbe wav-IQ-Format wie alle bisherigen COHIRADIA Aufzeichnungen und kann mit denselben Softwareprodukten wiedergegeben werden, die auf den Hard/Softwareseiten von COHIRADIA beschrieben sind.

Wer selbst AM-Bänder nach eigenem Geschmack zusammenstellen möchte, kann dafür den Synthesizer des [COHIWizard](/de/docs/documentation/software/#cohiwizard) verwenden oder – ganz ohne IQ-Datei – eine Senderliste in Echtzeit abspielen (siehe [unten](#senderlisten)).

Wenn die Idee der COHI Jukebox gefällt, freuen wir uns natürlich über entsprechendes Feedback. **Kontakt:** Claus Peter Gallenmiller [email](mailto:cpg-radio@gmx.de).

Die folgenden beiden Videos zeigen die Wiedergabe unserer ersten Aufnahme auf zwei alten Empfängern durch Gerald Gauert:

* [Beispielvideo A](https://youtu.be/RRBtvOd3pog)
* [Beispielvideo B](https://youtu.be/4jC2XtWUFI8)

## Synthetische Aufzeichnungen

{{% archive-table synthetic="true" id="jukebox" %}}

<a id="senderlisten"></a>

## Jukebox in Echtzeit: Senderlisten mit Webradios und Audiodateien

Ein Nachteil der oben genannten IQ-wav-Dateien ist, dass sie mit dem Synthesizer aufwändig berechnet werden müssen und sehr viel Speicherplatz benötigen. Mit dem **COHIWizard ab Version 2.3** (Universal-Treiber) und dem **COHI-Player ab Version 1.2** geht die Synthese jetzt auch in Echtzeit: Eine **Senderliste** legt fest, welche Audioquelle auf welcher Trägerfrequenz gesendet wird. Die Programme modulieren die Quellen während der Wiedergabe auf ihre Träger und geben das Summensignal direkt an den Signalwandler aus. Eine IQ-Datei entsteht dabei nicht.

Als Audioquellen eignen sich

* Webradio-Streams (Live-Programme),
* Audiodateien auf einem Webserver, z. B. Archivaufnahmen auf archive.org,
* lokale Audiodateien (alle Formate, die ffmpeg lesen kann).

Mehrere Titel pro Sender werden nacheinander in einer Endlosschleife gespielt, mit einer einstellbaren Pause dazwischen. So kann jede Nutzerin und jeder Nutzer eigene Programme zusammenstellen.

Die Senderlisten lassen sich auf drei Arten verwenden:

| | COHIWizard (Player, Feld *MODE*) | COHI-Player (Betriebsart) |
|---|---|---|
| nur IQ-Aufzeichnung | *IQ band only* | COHI-Player |
| IQ-Aufzeichnung plus Sender der Liste | *IQ band and audio modulator* (Regler *Mixer* ±30 dB) | COHI-Player+Stream |
| nur Sender der Liste | *audio modulator only* | COHI-Stream |

<br/>

Solche Senderlisten (erweiterte m3u-Dateien) können Sie mit dem Reiter **Station Editor** des COHIWizard selbst erstellen: Dateien lassen sich aus dem Dateimanager in die Liste ziehen, Webadressen werden einfach eingefügt, der Editor markiert fehlerhafte Zeilen (z. B. doppelte Frequenzen oder nicht gefundene Dateien) rot, und *Load into Player* lädt die Liste direkt in den Player. Die fertigen Listen spielt auch der COHI-Player ab. Details finden Sie im [Benutzerhandbuch des COHIWizard](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (Abschnitt 1.12).

**Tipps:**

* Beim Zumischen in eine IQ-Aufzeichnung müssen alle Träger samt Bandbreite innerhalb des Bandes der Aufzeichnung liegen. Außerdem sollten sie genau im Frequenzraster der Aufzeichnung (in Europa 9 kHz) auf freien Kanälen liegen. Sonst entstehen Pfeiftöne: Ein künstlicher Träger auf 764 kHz neben einem aufgezeichneten Sender auf 765 kHz erzeugt einen Pfeifton von 1 kHz.
* Webradio-Streams brauchen eine stabile Internetverbindung, am besten per LAN-Kabel.
* Mit dem **AMWaveSynthPropagationSimulator** von radiolab81 kann der COHI-Player die Feldstärke jedes Senders nach Tageszeit und Empfangsort steuern (Dämmerung, Raumwelle, Gewitter), siehe [Community-Projekte](/de/docs/documentation/projekte/).
* Aus derselben m3u-Liste kann der Synthesizer des COHIWizard weiterhin eine IQ-Datei berechnen (Import einer m3u-Liste, Handbuch Abschnitt 1.11.5). Live-Streams werden dabei übersprungen, weil sie keine feste Länge haben.

### Senderlisten zum Herunterladen

Aktuell werden folgende Listen von COHIRADIA bereitgestellt. Der COHIWizard bietet genau diese Listen auch direkt im Programm an (*Download m3u ...* im Player bzw. Menü *File → Download station lists (m3u) from COHIRADIA ...*).

* **[Luzerner Wellenplan 1](https://cohiradia.radiomuseum.org/download/data/juke/m3u/Luzerner%20Wellenplan%201.m3u)**

  26 Webradio-Streams auf Mittelwellen-Frequenzen von 556 bis 1557 kHz in Anlehnung an den Luzerner Wellenplan von 1934, u. a. SRF 1, SWR1, ORF Radio Wien, UK 1940s Radio Station, 1920s Radio Network, WDR 3, RTÉ Gold, Radio Dismuke, France Musique La Jazz, Deutschlandfunk Kultur.

  *Verwendung:* nur Sender der Liste (COHI-Stream bzw. *audio modulator only*).

* **[Webradios und Archiv Saar](https://cohiradia.radiomuseum.org/download/data/juke/m3u/sample_list_webradios_plus_archive_URLS_Saar.m3u)**

  Vier Webradios (Radio Caroline Flashback, UK 1940s Radio Station, ORF Radio Wien, MDR Kultur) und ein Sender mit Archivbeiträgen „50 Jahre Saarländischer Rundfunk“ von archive.org (u. a. Hanns Dieter Hüsch, Funkhaus Berlin, Albert Einstein, ...).

  *Verwendung:* Band 1125 kHz ± 625 kHz, passt daher auch zum Zumischen in Mittelwellen-Aufzeichnungen.

Eigene Listen nehmen wir gerne auf. **Kontakt:** siehe [Über COHIRADIA](/de/about/#kontakt).

**Beispiel für eine streambare Audiodatei aus archive.org:** die letzte englischsprachige Kurzwellensendung von Radio Netherlands, „Farewell and Thank You“, ausgestrahlt am 29.06.2012 auf 6165 kHz und aufgenommen mit einem National NC-183D von 1956 (Länge etwa 59 Minuten, Lizenz CC BY-NC-SA 3.0, [Eintrag auf archive.org](https://archive.org/details/RadioNetherlandsFinalEnglishLanguageBroadcast)). Um sie als Sender in eine eigene Senderliste aufzunehmen, fügen Sie im Station Editor mit *Add URL ...* die direkte Dateiadresse ein:

`https://archive.org/download/RadioNetherlandsFinalEnglishLanguageBroadcast/rnw_29-june-2012_0500utc_6165khz.ogg`

### Tipps für Archiv-URLs

* **Direkte Datei-URLs verwenden**, nicht die Übersichtsseite eines Eintrags. Bei archive.org lautet die Adresse `https://archive.org/download/<Identifier>/<Dateiname>`. Leer- und Sonderzeichen müssen URL-kodiert sein (Leerzeichen als `%20`, `/` innerhalb eines Dateinamens als `%2F`).
* **Gemeinsamer Pfad:** Liegen viele Titel im selben Archiveintrag, kann der gemeinsame Anfang der Adresse im Station Editor bei den globalen Parametern als Präfix eingetragen werden; das verkürzt die Liste.
* **Formate:** mp3 und ogg funktionieren, ebenso alle anderen Formate, die ffmpeg lesen kann. Bei archive.org bevorzugt die Originaldatei nehmen; archive.org erzeugt zusätzlich abgeleitete Kopien.
* **Prüfen:** Beim Start der Wiedergabe listet der COHIWizard alle Sender auf, die nicht gespielt werden können; die übrigen laufen weiter. Beim Import in den Synthesizer werden nicht erreichbare Adressen (z. B. *403 Forbidden*) gemeldet und ausgelassen.
* **Webradio-Adressen ändern sich:** Bleibt ein Sender stumm, die Stream-Adresse prüfen. Verzeichnisse wie [radio-browser.info](https://www.radio-browser.info/) helfen, aktuelle Adressen zu finden.
* **Datenrate:** Jeder Sender ist ein eigener Download. Bei vielen gleichzeitigen Streams oder Archivtiteln kann die Internetverbindung oder der Archivserver zum Engpass werden.
* **Lebensdauer:** Archiveinträge können entfernt oder umbenannt werden. Bei dauerhaften Installationen (z. B. in Museen) die Listen regelmäßig prüfen.

### Hinweise zum Urheberrecht

Die Senderlisten enthalten nur **Verweise** (Adressen) auf Audioquellen, keine Audiodaten. COHIRADIA stellt die verlinkten Inhalte nicht bereit und hat keine Rechte daran. Die folgenden Hinweise sind keine Rechtsberatung.

* Webradio-Programme und Archivaufnahmen sind in aller Regel urheberrechtlich geschützt. Dass ein Inhalt frei im Internet zugänglich ist, bedeutet nicht, dass er beliebig genutzt werden darf.
* Beim Abspielen einer Senderliste wird nichts dauerhaft gespeichert; man hört die Quelle wie im Browser, nur über das alte Radio. Wer dagegen mit dem Synthesizer eine **IQ-Datei** aus geschützten Titeln erzeugt, erstellt eine Kopie. Eine solche Datei darf nicht ohne Erlaubnis weitergegeben oder veröffentlicht werden.
* Eine **öffentliche Wiedergabe** (Museum, Ausstellung, Vorführung, Vereinsabend) ist in vielen Ländern lizenzpflichtig, auch bei Streams (z. B. über GEMA, AKM oder SUISA). Bitte klären Sie das vor solchen Einsätzen.
* **archive.org:** Die Rechte sind bei jedem Eintrag angegeben (Lizenzfeld oder Beschreibung) und sehr unterschiedlich. Beispiel: Von den beiden Mitschnitten der Abschiedssendungen von Radio Netherlands am 29.06.2012 steht der eine unter der Lizenz [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) (nicht kommerziell), der andere trägt den Vermerk „© Radio Netherlands Worldwide (now RNW Media)“. Manche Einträge, etwa die Beiträge „50 Jahre Saarländischer Rundfunk“, enthalten gar keine Lizenzangabe.
* Die Senderlisten auf dieser Seite wurden nach bestem Wissen zusammengestellt. Wenn Sie Rechteinhaber sind und einen Verweis entfernt haben möchten, schreiben Sie uns bitte (siehe [Kontakt](/de/about/#kontakt)).
