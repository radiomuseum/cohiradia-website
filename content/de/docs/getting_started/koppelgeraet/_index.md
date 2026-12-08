---
title: Koppelgerät
linkTitle: Koppelgerät
date: 2026-01-01
weight: 20
description: >
   Hf-Trenntrafo, ggf. Multikanal-Trafo, oder auch ein Kleinsender, entweder als Loop oder elektrisch.
---

## Allgemeines und Gefahrenhinweise

**ACHTUNG**: Der Antenneneingang vieler alter Röhrenempfänger ist häufig keineswegs berührungssicher im Sinne moderner Sicherheitsvorschriften für elektrische Geräte. 
Bei sogenannten Allstromgeräten liegt bekanntermaßen das Chassis an einem der Leiter des Netzsteckers und ist somit nach dem Anstecken ans Netz je nach Einsteckrichtung 
entweder mit dem Nullleiter oder dem Phasenleiter verbunden. Es kann demnach gegen Erde eine Spannung von 230V in Europa annehmen. Normalerweise sind zwar die Eingänge für 
Erde und Antenne durch Kondensatoren vom Chassis und damit damit galvanisch gekoppelten Teilen getrennt, aber die vergleichsweise hohen Kapazitäten können durchaus merkliche Ströme bei Netzfrequenz bewirken. So ergeben z.B. 10nF bei 230V und 50Hz etwa 0.72 mA Strom. Das ist bei Berührung deutlich fühlbar. An den unbelasteten Eingängen kann jedenfalls die Netzspannung anliegen. 

Bei Direktanschluss der Erdungsbuchse an den Schutzleiter-Kontakt einer Steckdose kann bei einigen Modellen sogar der Fehlerstromschutzschalter (RCD, früher 'FI-Schalter') ausgelöst werden, was auf deutlich größere Kapazitäten oder gar defekte Koppelelemente hinweist. Auch bei anderen Geräten kann es aufgrund parasitärer Kapazitäten zwischen Netz und Röhrenkreis zu durchaus hohen Wechselspannungen von bis deutlich über 100V gegen Erde kommen.  

Wie in [anderen Artikeln](https://www.radiomuseum.org/forum/radios_mit_gefaehrlicher_stromversorgung.html?language_id=1) des RM ausführlich behandelt, sollten solche Radios nicht leichtfertig ans Netz geschlossen werden, optimal wäre ein Schutz-Trenntrafo. Viele alte Kondensatoren in Geräten bis hinauf in die 1950er-Jahre weisen manchmal sogar simple Isolationsdefizite auf. Papier-Alu-Rollkondensatoren mit Teerabdichtung sind heutzutage z.B. alle auszutauschen, und selbst die nachfolgenden WIMA-"Malzbonbons" waren bereits in den 1980-ern am Ende ihres Lebens angelangt. Unterziehen Sie daher Ihren Röhrenempfänger im Zweifelsfall einer gründlichen Kontrolle und ggf. fachgerechten Restauration.

Aufgrund dieser Sachlage **wird ausdrücklich davon abgeraten, den Ausgang des Signalwandlers (STEMLAB, fl2k-Dongle, ...) direkt mit dem Antenneneingang zu verbinden**. Dabei kann nicht nur der Signalwandler beschädigt oder zerstört werden, sondern es ist auch für damit hantierende Personen gefährlich, entsprechende leitfähige Teile zu berühren. Abhilfe schafft ein Hf‐Trenntransformator mit geeignetem Übersetzungsverhältnis vom \(50\Omega\)‐Ausgang des STEMLAB auf das Radio. Üblicherweise funktioniert eine Impedanztransformation 1:9 bis 1:16 (Windungsverhältnis 1:3 bzw. 1:4) für typische Röhrengeräte.

Bei Radiogeräten, die entweder über Ferritantennen oder Rahmenantennen verfügen ist eine rein induktive Ankopplung über eine Sendespule und eine geeignete Treiberstufe bei niedriger Sendeleistung (Einhaltung der Bestimmungen für Störstrahlung !) möglich. Aufgrund der berührungslosen Signalübertragung ist diese Variante zumindest für die Sendeseite sicher. **Bitte beachten Sie aber, dass beim Betrieb eines solchen Kleinsenders die Vorschriften der jeweiligen nationalen Regulierungsbehörde für den Funkverkehr jedenfalls einzuhalten sind.** In Deutschland kann man sich z.B. auf die "Allgemeinzuteilung von Frequenzen
für induktive Geräte" (Vfg. 109/2021, geändert 91/2023) berufen.
Zulässig sind in 10m Entfernung auf z.B. Mittelwelle -15dBµA/m bei
10 kHz Bandbreite und breitbandig -5dBµA/m (Wissensstand Februar 2026).

## Kopplung durch Hf-Transformatoren

Hier ist aber zu beachten, dass der Trafo ausreichende Isolationsfestigkeit zwischen (treiberseitiger) Primär- und (radioseitiger) Sekudärseite hat. Gut eignen sich Ringkernübertrager, bei denen die Sekundärseite mit kunststoffisoliertem Draht ausgeführt ist, dessen Isolierung der Netzspannung verläßlich standhält. Diese Isolierstrategie wird deshalb empfohlen, weil viele gängige Ferritkerne einen gewisse elektrische Leitfähigkeit aufweisen, und somit bei schadhafter Isolierung keine ausreichende galvanische Trennung besteht. Der Draht kann im Dienste einer guten magnetischen Kopplung dünn sein, da keine nennenswerten Ströme übertragen werden. Die Primärseite kann im Gegensatz zur Sekundärseite aus kupferlackisoliertem Draht (typ. 0.3 - 0.5mm Durchmesser) bestehen.

Es ist jedenfalls darauf zu achten, dass die beiden Wicklungen **vollständig galvanisch getrennt sind und keine gemeinsame Masse besitzen**. Auf diese Details sollte man insbesondere achten, wenn man kommerziell erhältliche Baluns oder Ununs aus der Amaterufunktechnik verwenden möchte. 

Als Ferrite eignen sich generell solche, die den von Amidon gelisteten Materialien 77 (LW,MW) und 43 (funktioniert auch gut für KW-Bänder) entsprechen. Eine bequeme Baugröße ist z.B. FT114 oder FT140. 

Erfolgreiche Anwendung fanden z.B. Übertrager mit FT114/43-Ringkern und einem Windungsverhältnis 15 : 60 an einem Minerva375A und an einem Hornyphon W248U. Aber auch FT114/43 mit 15 : 30 funktioniert noch brauchbar. Damit wurden LW, MW und auch KW auf 49m erfolgreich eingekoppelt. F. Wolf berichtet über einen Ringkern FT240/77, Windungsverhältnis 10 : 30, der erfolgreich an einem LOEWE Opta‐Kantate mit mit einem amplitudenmodulierten Signalgenerator RF1 von HEATHKIT und einem CD‐Player. Das Ergebnis wurde als sehr zufriedenstellend eingestuft.

In Abb. 1 ist ein von C.P. Gallenmiller eingesetzter Balun zu sehen, bei dem beide Wicklungen aus kunststoffisolierter Litze mit 0,75 mm² Querschnitt bestehen. Diese wurde aus einer handelsüblichen Netzanschlußleitung 3x0,75 gewonnen. Das Windungsverhältnis ist 1:3. Als Kern kam ein FT82-27 Ringkern zum Einsatz.

{{% imgproc Balun_1 Fit "400x400 webp" %}}
*Abbildung 1:* Sicherheitstechnisch korrekt gearbeiteter Balun. Das Gehäuse ist von der antennenseitigen Wicklung galvanisch isoliert. Der Deckel ist für das Foto abgenommen worden. (Foto C.P. Gallenmiller)
{{% /imgproc %}}

**Anmerkung**: G. Gauert berichtet, dass bei einigen alten Geräten die Antenne erheblich zur Resonatorkapazität beiträgt und daher die bloße Ankopplung des Signalwandlers über einen Transformator zu unerwünschten Dämpfungen und Frequenzverschiebungen des Abstimmkreises führen kann. Auch erhebliche Signalstörungen können die Folge sein. Diese Erkenntnisse konnte H. Scharfetter mit einem Atwaterkent 10 aus dem Jahr 1924 bestätigen. In solchen Fällen empfiehlt es sich im MW-Band, eine Serie aus einem 220pF‐Kondensator und einem Widerstand (470 - 2200 \(\Omega\)) zwischen den Trafo‐Ausgang und den Antenneneingang des Radios zu schalten. Diese Maßnahme kann das Problem in der Regel beheben oder zumindest signifikant abmildern.

## Induktive Kopplung 

Dafür wird eine Sendespule benötigt, die so orientiert wird, dass ihre Achse für optimale Kopplung möglichst auf der Achse der Empfangsspule des Empfängers zu liegen kommt. Diese Spule wird am besten in Form einer nicht zu kleinflächigen Schleife mit typischerweise einer bis wenigen Windungen ausgeführt.
Es ist möglich, eine Spule direkt vom Ausgang eines fl2k-OSMO Dongles oder eines STEMLAB125-14 anzusteuern. Es ist aber empfehlenswert, einen Widerstand von 30 - 50 \(\Omega\) in Serie zu schalten, um das Gerät nicht zu überlasten. Diese Möglichkeit wurde mit Spulen mit 10cm Durchmesser und 6 - 8 Windungen getestet. Die Entfernung zwischen Spule und Empfänger muss aber in dieser passiven Variante sehr klein gehalten werden, meist unter 10cm. Um größere Distanzen von z.B. 1 - 2 m zu überbrücken, muss die Spule mit einem geeigneten Treiberverstärker angesteuert werden. 


Abb. 2 zeigt eine von H. Scharfetter implementierte aktive Anordnung mit einer zusammenfaltbaren rautenförmigen Schleife aus Messingstäben, die speziell für mobilen Einsatz gebaut wurde. 

{{% imgproc rahmenantenne_tx Fit "600x600 webp" %}}
*Abbildung 2:* Zusammenfaltbare Rahmenantenne mit einer Windung. Der Empfänger ist ein Transistorradio mit Ferritantenne. Die Versorgung erfolgt hier über eine 9V-Batterie.
{{% /imgproc %}}


Versorgt wird diese Schleife über einen kleinen batteriebetriebenen Videoverstärker der Type AD811. Die Schaltung entspricht der in  Abb. 3.5A im 
<a href="https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_Report2023_dt.pdf#page=23" target="_blank" rel="noopener noreferrer">
  Report 2023
</a>.

<!-- [Report 2023](https://cohiradia.radiomuseum.org/download/docs/Documentation/COHIRADIA_Report2023_dt.pdf#page=23) -->

Die Verstärkung kann zur Vermeidung von Übersteuerung ggf. auf max 5 reduziert werden. Da der AD811 nur max. 100mA Ausgangsstrom liefern kann, die Schleifenimpedanz bei 500 kHz aber nur etwa \(j2.5 \Omega\) beträgt, wird ein 4:1 Transformator (24:6 Windungen, 670uH : 40uH) als Impedanzwandler zwischen Verstärkerausgang und Schleifenterminals geschaltet. Damit 'sieht' der AD811 zusammen mit dem in den Ausgangspfad geschalteten \(50 \Omega\)-Widerstand etwa  \(50 + j40\Omega\), was den Strom bei 5V Ausgangsamplitude auf etwas unter 80mA hält. Außerdem wird die Verlustleistung im AD811 sicher unter 1W gehalten, ein Wert, den man unter Einhaltung der Sicherheitsmargen (und abhängig vom Gehäuse) nicht überschreiten sollte. Im konkreten Fall wird der AD811 entweder von einer 9V-Blockbatterie oder einem kleinen 12-V-Akku versorgt. Diese Anordnung funktioniert über eine Distanz von 3 - 4m z.B. für typische Kofferradios mit Ferritantenne. Abb. 3 zeigt einen von H. Scharfetter gebauten Prototypen mit zusammenfaltbarer und abschraubbarer quadratischer Schleife.


{{% imgproc rahmenantenne_balun Fit "600x600 webp" %}}
*Abbildung 3:* Ankopplung der Rahmenantenne an den Treiberverstärker (AD811) durch einen Balun.(Anm: Das PCB unter dem Ringkern dient nur als Träger für den SMA-Stecker, der 'Transistor' unterhalb der Mitte des Ringkerns ist defekt und funktionslos.)
{{% /imgproc %}}

Natürlich können auch andere Verstärker in diesem Kontext verwendet werden, sofern sie für den Frequenzbereich geeignet sind und ausreichend Strom treiben können. 

Die Auswahl von Windungszahl, Schleifengeometrie und Verstärker hängt vom Anwendungsfall ab. Normalerweise möchte man Geräte in einer Entfernung von wenigen Metern noch mit ausreichend Signal versorgen, ohne darüber hinaus Störungen in der weiteren Umgebung zu verursachen. Wie Berechnungen in 
<a href="/pdf/Berechnungen_Loop_Antenne_TX_fuer_Webpage_v2_reduced.pdf" target="_blank" rel="noopener noreferrer">
  diesem Dokument
</a> zeigen, ist es günstig, kleine Windungszahlen und dafür großflächige Schleifen zu verwenden. Dies ist darauf zurückzuführen, dass die axiale magnetische Feldstärke in einer gewissen Entfernung <i>z</i> bei gegebenem Schleifenstrom zwar proportional zur Windungszahl zunimmt, die Induktivität und damit die Lastimpedanz für den Verstärker aber näherungsweise mit dem Quadrat der Windungszahl. Bei gegebener Signalspannung des Verstärkerausgangs nehmen damit der Strom und das Feld mit der Anzahl der Windungen ab. 

Da die Spule eine induktive Last darstellt, fällt der Strom und damit die Feldstärke bei nicht-resonantem Betrieb umgekehrt proportional zur anliegenden Spannung ab. Dies stellt aber kein Problem für die Breitbandigkeit der Signalübertragung dar, da das Induktionsgesetz bei konstantem Feld in der Empfängerspule eine mit der Frequenz linear steigende Induktionsspannung bewirkt und den Effekt daher wieder ausgleicht.

Zwei konkrete Anwendungen an sehr alten Radios kann man in den beiden folgenden Beispielen sehen: 
Abb. 4 zeigt die direkte Einkopplung in die Schwingkreisspule eines Loewe OE333 aus dem Jahr 1927 im Kontext "Season's greetings 2025" (Klicken, um zm Video zu gelangen): 

{{< video_ext url="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/Seasons_greetings_20251220.mp4" width="30%" align="left" showframe_time="0" caption="Abb. 4: Ankopplung der Rahmenantenne an eine Korbspule des Loewe OE333" >}}

<!-- <a href="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/Seasons_greetings_20251220.mp4" target="_blank">
  <img align="left" width="200" height="150" 
       src="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/Seasons_greetings_20251220.png" />
     
</a> -->


<!-- <p align="left" style="width:300px;">
  <em>Abbildung #: Ankopplung der Rahmenantenne an eine Korbspule des Loewe OE333.</em>
</p> -->


Abb. 5 verlinkt auf ein Beispielvideo von G. Gauert, in dem eine Honigwabenspule mit 75 Windungen in Verbindung mit einem  LM7171 als Treiber-Verstärker benutzt wird.

{{< video_ext url="https://youtu.be/4jC2XtWUFI8" width="30%" align="left" showframe_time="0" caption="Abb. 5: Ankopplung einer Korbspule an ein Transistor-Kofferradio mit Ferritantenne">}}

<!-- 
<a href="https://youtu.be/4jC2XtWUFI8" target="_blank">
  <img align="left" width="200" height="100" 
       src="https://cohiradia.radiomuseum.org/download/docs/ressources_webpage/Screenshot_Gauertvideo_induktiveKopplung_COHI.png" />
</a>
<p align="left" style="width:300px;">
  <em>Abbildung #: Ankopplung einer Korbspule an ein Transistor-Kofferradio mit Ferritantenne </em>
</p> -->







<!-- comment -->