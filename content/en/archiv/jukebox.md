---
title: COHI Jukebox
linkTitle: Jukebox
type: "archiv"
menu: { main: { weight: 12 } }
---

<img align="left" width="25%" vspace="10" hspace="30" src="https://www.radiomuseum.org/forumdata/users/24/Radio_hoeren_1924.jpg" /> 
COHIRADIA is fundamentally committed to the conservation of historical broadband signals in the field of public broadcasting. A fundamental problem, however, is that there are practically no recordings from the early days of broadcasting up to the 80s.

However, it would be desirable to be able to play back signals on, for example, radio devices from the 20s to 50s that at least fit the content of these devices. The **COHI Jukebox** section attempts to approach this topic by providing synthetic AM bands in the long and medium wave range that have modulated content and music of that era onto a variety of common carrier frequencies. To make this possible, Claus Peter Gallenmiller and Hermann Scharfetter started a joint pilot project in which software for generating such AM band signals was first developed and initial test data was generated.

## Echoes of Bygone Radio Broadcasts
The series of recordings is opened by a recording **Echoes of Bygone Radio Broadcasts: from 20's to 50's, Vol.1**, which very impressively conveys how radio actually might have sounded back then.

On the various 'stations' you will find, on the one hand, a rich music program from Claus Peter Gallenmiller's shellac collection and, on the other hand, a selection of excerpts from archive recordings of historical radio broadcasts.

The second file , titled **Europa 1**, is not yet complete, but it marks the beginning of a collection of radio broadcasts that were actually aired on the frequencies assigned to the respective broadcasters at the time. The broadcasts date from 1960 to 1983 and come partly from private tape recordings and partly from public archives such as [archive.org](https://archive.org/). Special thanks go to A. Knedlik, who has provided numerous files from his fantastic archive (see digiandi.de). We are currently working on expanding the collection to include additional important European stations.

The recordings have the same wav-IQ format as all previous COHIRADIA recordings and can be played back with the same software products described on the Hard/Software pages of COHIRADIA.

If you would like to assemble your own AM bands according to your own taste, you can use the synthesizer of [COHIWizard](/en/docs/documentation/software/#cohiwizard) or – without any IQ file – play a station list in real time (see [below](#station-lists)).

If you like the idea of the COHI Jukebox, we would of course be happy to receive corresponding feedback. **Contact:** Claus Peter Gallenmiller [email](mailto:cpg-radio@gmx.de).

The following two videos show the playback of our first recording on two old receivers by Gerald Gauert:

* [Example Video A](https://youtu.be/RRBtvOd3pog)
* [Example Video B](https://youtu.be/4jC2XtWUFI8)

## Synthetic Recordings

{{% archive-table synthetic="true" id="jukebox" %}}

<a id="station-lists"></a>

## Jukebox in real time: station lists with internet radios and audio files

A drawback of the IQ wav files mentioned above is that they have to be computed laboriously with the synthesizer and need a lot of disk space. With **COHIWizard from version 2.3** (universal drivers) and the **COHI-Player from version 1.2** the synthesis is now also possible in real time: a **station list** defines which audio source is transmitted on which carrier frequency. The programs modulate the sources onto their carriers during playback and send the sum signal directly to the signal converter. No IQ file is created.

Suitable audio sources are

* internet radio streams (live programmes),
* audio files on a web server, e.g. archive recordings on archive.org,
* local audio files (all formats ffmpeg can read).

Several titles per station are played one after the other in an endless loop, with an adjustable pause in between. So every user can put together their own programmes.

The station lists can be used in three ways:

| | COHIWizard (player, field *MODE*) | COHI-Player (operating mode) |
|---|---|---|
| IQ recording only | *IQ band only* | COHI-Player |
| IQ recording plus stations of the list | *IQ band and audio modulator* (slider *Mixer* ±30 dB) | COHI-Player+Stream |
| stations of the list only | *audio modulator only* | COHI-Stream |

<br/>

You can create such station lists (extended m3u files) yourself with the tab **Station Editor** of COHIWizard: files can be dragged from the file manager into the list, web addresses are simply inserted, the editor marks faulty lines (e.g. frequencies used twice or files not found) in red, and *Load into Player* loads the list directly into the player. The finished lists can also be played by the COHI-Player. For details see the [COHIWizard user manual](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf) (section 1.12).

**Tips:**

* When mixing into an IQ recording, all carriers including their bandwidth must lie within the band of the recording. They should also lie exactly in the frequency raster of the recording (9 kHz in Europe) on free channels. Otherwise whistling tones occur: an artificial carrier at 764 kHz next to a recorded station at 765 kHz produces a 1 kHz whistle.
* Internet radio streams need a stable internet connection, preferably via LAN cable.
* With the **AMWaveSynthPropagationSimulator** by radiolab81 the COHI-Player can control the field strength of every station according to time of day and reception location (dusk, skywave, thunderstorms), see [community projects](/en/docs/documentation/projekte/).
* From the same m3u list the synthesizer of COHIWizard can still compute an IQ file (import of an m3u list, manual section 1.11.5). Live streams are skipped, as they have no fixed length.

### Station lists for download

The following lists are currently provided by COHIRADIA. COHIWizard offers exactly these lists directly in the program (*Download m3u ...* in the player or menu *File → Download station lists (m3u) from COHIRADIA ...*).

* **[Luzerner Wellenplan 1](https://cohiradia.radiomuseum.org/download/data/juke/m3u/Luzerner%20Wellenplan%201.m3u)**

  26 internet radio streams on medium wave frequencies from 556 to 1557 kHz, based on the Lucerne wave plan of 1934, e.g. SRF 1, SWR1, ORF Radio Wien, UK 1940s Radio Station, 1920s Radio Network, WDR 3, RTÉ Gold, Radio Dismuke, France Musique La Jazz, Deutschlandfunk Kultur.

  *Use:* stations of the list only (COHI-Stream or *audio modulator only*).

* **[Web radios and Saar archive](https://cohiradia.radiomuseum.org/download/data/juke/m3u/sample_list_webradios_plus_archive_URLS_Saar.m3u)**

  Four web radios (Radio Caroline Flashback, UK 1940s Radio Station, ORF Radio Wien, MDR Kultur) and one station with archive items "50 Jahre Saarländischer Rundfunk" from archive.org (e.g. Hanns Dieter Hüsch, Funkhaus Berlin, Albert Einstein, ...).

  *Use:* band 1125 kHz ± 625 kHz, therefore also suitable for mixing into medium wave recordings.

We are happy to add your own lists. **Contact:** see [About COHIRADIA](/en/about/#contact).

**Example of a streamable audio file from archive.org:** the last English-language shortwave broadcast of Radio Netherlands, "Farewell and Thank You", transmitted on 29 June 2012 on 6165 kHz and recorded with a 1956 National NC-183D (about 59 minutes, licence CC BY-NC-SA 3.0, [item on archive.org](https://archive.org/details/RadioNetherlandsFinalEnglishLanguageBroadcast)). To add it as a station to your own station list, insert the direct file address in the Station Editor with *Add URL ...*:

`https://archive.org/download/RadioNetherlandsFinalEnglishLanguageBroadcast/rnw_29-june-2012_0500utc_6165khz.ogg`

### Tips for archive URLs

* **Use direct file URLs**, not the overview page of an item. On archive.org the address is `https://archive.org/download/<identifier>/<file name>`. Spaces and special characters must be URL-encoded (space as `%20`, `/` within a file name as `%2F`).
* **Common path:** If many titles are in the same archive item, the common beginning of the address can be entered as a prefix in the global parameters of the Station Editor; this shortens the list.
* **Formats:** mp3 and ogg work, as do all other formats ffmpeg can read. On archive.org preferably use the original file; archive.org additionally creates derived copies.
* **Checking:** When playback starts, COHIWizard lists all stations that cannot be played; the others keep running. When importing into the synthesizer, unreachable addresses (e.g. *403 Forbidden*) are reported and left out.
* **Web radio addresses change:** If a station stays silent, check the stream address. Directories such as [radio-browser.info](https://www.radio-browser.info/) help to find current addresses.
* **Data rate:** Every station is a separate download. With many simultaneous streams or archive titles, the internet connection or the archive server can become the bottleneck.
* **Lifetime:** Archive items can be removed or renamed. For permanent installations (e.g. in museums) check the lists regularly.

### Notes on copyright

The station lists only contain **references** (addresses) to audio sources, no audio data. COHIRADIA does not provide the linked content and holds no rights to it. The following notes are not legal advice.

* Internet radio programmes and archive recordings are generally protected by copyright. The fact that content is freely accessible on the internet does not mean it may be used in any way.
* When a station list is played, nothing is stored permanently; you listen to the source as in a browser, only through the old radio. Whoever creates an **IQ file** from protected titles with the synthesizer, however, makes a copy. Such a file must not be passed on or published without permission.
* **Public playback** (museum, exhibition, demonstration, club evening) requires a licence in many countries, also for streams (e.g. via GEMA, AKM or SUISA). Please clarify this before such use.
* **archive.org:** The rights are stated for every item (licence field or description) and vary greatly. Example: of the two recordings of the farewell broadcasts of Radio Netherlands on 29 June 2012, one is licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) (non-commercial), the other bears the note "© Radio Netherlands Worldwide (now RNW Media)". Some items, such as the contributions "50 Jahre Saarländischer Rundfunk", contain no licence information at all.
* The station lists on this page have been compiled to the best of our knowledge. If you are a rights holder and would like a reference removed, please write to us (see [contact](/en/about/#contact)).
