# Overview

## Ein 12-Bit 4K Filmscanner für ca. 350€

Noch ein DIY-Filmscanner?  
Schon, aber dieser ist anders: Der Filmkorn Raw-Scanner ist ein Open Source Projekt, das die Digitalisierung von Schmalfilmen in atemberaubender Qualität zu einem sehr niedrigen Preis ermöglicht. Dieses Projekt wurde bereits 2020 aus einer Wette im deutschen [Filmvorführerforum](https://www.filmvorfuehrer.de/topic/31851-challenge-framescanner-f%C3%BCr-350%E2%82%AC-bauen/) resultierend geboren, nachdem der unsägliche, aber ähnlich bepreiste „Wolverine“ Filmscanner aus China (aka Somikon, aka Winait, aka Kodak, aka Hammacher-Schlemmer) sich als unrettbare, filmzerkratzende Katastrophe herausstellte: Ist es überhaupt möglich, für weniger als 350€ einen wirklich hochqualitativen Scanner zu bauen?

Ja, es ist möglich. Und hier steht nun beschrieben, wie; damit ein jeder seine Filme schonend und in fantastischer Qualität digitalisieren kann. 

*(Anmerkung: Durch die allgemeinen Preissteigerungen der letzten fünf Jahre kommt man heute u.U. auf einen etwas höheren Gesamtbetrag, aber einiges hat man vielleicht ja auch schon in der Bastelkiste. Und der Kodak REELS kostet mittleweile auch knapp 500€...)*

### Features
- 4K oder 2K Scans im unkomprimierten 12 Bit CinemaDNG-Format, damit auch bestens für Farbnegativfilme geeignet
- Scangeschwindigkeit ca. 2 fps (4K) oder 7 fps (2K) mit einem Raspi 4b
- Stand-Alone-Betrieb ohne weiteren Computer. Benötigt wird nur ein USB-Laufwerk für die Scans
- Optionaler Netzwerkbetrieb, in dem die Scans direkt auf dem Computer landen. So kann man mit der Bearbeitung beginnen, während noch gescannt wird. (Derzeit nur auf macOS getestet)
- Over-the-air Software-Updates per Knopfdruck (inkl. Rollback auf ältere Vesionen, falls erfolrderlich)
- Automatsicher Sleep-Modus zum Energiesparen und für sofortige Einsatzbereitschaft
- Automatische Film-Ende-Erkennung
- Vollautomatische Installation, keine Computerkenntnisse nötig

Hier zunächst ein grober Überblick. Zu den relevanten Themen gibt es ausführliche Detailseiten.

### Elektronik
- Als Bildsensor verwende ich die Raspberry Pi HQ Camera. Für ca. 50€ bekommt man einen sehrguten Sony-Sensor mit etwa den Abmessungen eines Super 8 Einzelbildes, der 4K Auflösung bei 12 Bit pro Farbkanal liefert und zudem noch für C-Mount Objektive gedacht ist.  
- Diese Kamera hägt – naheliegend – an einem Raspberry Pi 4b Einplatinencomputer, der aus den Kamera-Rohdaten prächtige Einzelbilder ohne Informationsverlust macht. 
- Als Bindeglied all der Technik dient ein [Controller-Board](Home-Dokumentation-Schaltung.md) auf Atmega 328P Basis (bekannt als "Arduino"), das neben den benötigten Anschlüssen und Spannungen noch ein paar Steuertasten und Drehknöpfe mitbringt, die wir zum Scanbetrieb brauchen.
- Zur Kontrolle und zum Scharfstellen wird ein kleiner 5" HDMI-Monitor mit Auflösung 840x400 verwendet, was zum kadrieren und scharfstellen mehr als Ausreichend ist. Hier darf natürlich experimentiert werden.

### Mechanik
Für den schrittweisen Bildtransport sorgt ein [teilgeschlachteter Projektor](Home-Bauanleitung-Projektorumbau.md), der das besser, filmschonender und präziser kann als jede 3D-gedruckte Eigenkonstruktion.  
Für die Gesamtkonstruktion werden ansonsten nur eine stabile Basisplatte (z.B. 22 mm MDF) und ein paar Schrauben und Kleinteile benötigt. Mehr dazu unter [Endmontage](Home-Bauanleitung-Endmontage.md). 

### Optik

Herzstück des optischen Systems ist ein Vergrößerungsobjektiv. Diese Objektive haben zum Scannen ideale Eigenschaften: Sie sind „auf nah“ (statt auf unendlich) gerechnet, vignettieren wenig und zeichnen ausgeprochen scharf. Zusätzlich benutzen wir das Objektiv für optimale Leistung in Retrostellung, denn anders als im Vergrößerer liegt das Bild liegt ja nur wenige Zentimeter vor der Linse. Zu guter letzt sind sie meist sehr günstig gebraucht zu haben.

Die detaillierte Bauanleitung für das optische System befindet sich unter [Bauanleitung Objektiv](Home-Bauanleitung-Objektiv.md).

### Licht

Da der Film im Scanbetrieb ja viel langsamer läuft als er es im normalen Projektionsbetrieb tut, brauchen wir eine Lichtquelle, die wesentlich weniger Hitze auf den Film bringt als eine 100W Halogenbirne. Eine LED bietet sich hier also an! Sinnvoll (vor allem zum digitalisieren von Farbumkehrfilm) ist es ausserdem, den Film mit etwas kühler temperiertem Licht (~5000K) zu durchleuchten, denn dafür ist der Sensor ausgelegt und zeigt dann auch die beste Dynamik. Zu guter letzt darf die LED keinesfalls gepulst sein (bei gedimmten LEDs ist das meist der Fall), sondern muss kontinuierlich leuchten, sonst gibt es irgendwann unweigerlich Streifen im Ergebnis.

Ich empfehle, eine Lichtquelle auf Basis einer guten, weissen Power-LED selber zu bauen — die zu diesem Projekt gehörende Controller-Platine ("Scan Controller") macht es einem leicht, denn sie kann sehr präzis regelbaren Konstantstrom vom 0-5 A bei Spannungen von 1,5-32 V liefern. Gut ist es, wenn die LED einen CRI von 95 hat, mehr schadet keinesfalls. Man muss es hier aber auch nicht esoterisch übertreiben, denn das meiste Filmmaterial profitiert sowieso noch von einer leichten, globalen (also nicht szenenspezifischen) Farbkorrektur als „Basis“.

Ausführliche bebilderte Anleitungen für zwei mögliche (und von mir umgesetzte Lösungen) finden sich unter [Die Lichtquelle](Home-Bauanleitung-Lichtquelle.md).

## Beispiele

## Einzelbilder

![JPEG mit Automatik](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Briana-JPG.jpeg?resize=696%2C494&ssl=1)
*JPEG mit Automatik: Lichter/Schatten clippen, Farben stimmen nicht.*

![RAW aus der Kamera](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Briana-DNG.jpeg?resize=696%2C494&ssl=1)
*Gleiche Szene als RAW: Details in Lichtern und Schatten, natürlichere Hauttöne.*

![Komplett roter Lehrfilm](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/vorher.jpg?resize=696%2C520&ssl=1)
*Unkorrigiertes Einzelbild aus einem komplett roten Lehrfilm.*

![Korrigierter Blaukanal](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/nachher.jpg?resize=696%2C515&ssl=1)
*Blaukanal verbogen, keine erfundenen Details: alles stammt aus dem RAW-Scan.*

![Farbnegativ unkonvertiert](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/negative-plain.jpg?resize=696%2C522&ssl=1)
*Farbnegative sind maskiert und flach graduiert.*

![Farbnegativ konvertiert](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/negative-converted.jpg?resize=696%2C522&ssl=1)
*RAW-Scan liefert genug Dynamik für natürliche Farben ohne Banding.*

## Konzept

Der maßgeblichste Unterschied dieses Scanners zu wohl nahezu allen anderen Scannern ist, dass er unkomprimierte Videodateien **mit 12 Bit Auflösung** pro Farbkanal liefert, und das in 4K. Kurz gesagt: Das ist das *vierfache* dessen, was eine ProRes 422 Datei an dynamischer Auflösung (nicht Pixelauflösung) speichern kann. Das bringt so einige erhebliche Vorteile:

- Der Scanner kann völlig unbeaufsichtigt scannen, sämtliche eventuellen Korrekturen von Belichtung oder Farben sind frei von jeglichen Qualitätseinbußen im Nachgang machbar
- Auch Farbnegativfilm kann in hervorragender Qualität und mit fantastischen Farben digitalisiert werden
- Durch den Entfall jeglicher scanner- bzw. kameraseitigen Nachbearbeitung oder automatischer „Verbesserungen“ bleibt der Filmlook uneingeschränkt erhalten
- Es können beliebige Bildraten erzeugt werden, ohne das Einzelbilder verdoppelt, gemischt oder neuberechnet werden. Ein 18 B/s Film bleibt auch digital ein 18 B/s Film und läuft in korrekter Geschwindigkeit

Alle Komponenten des Scanners (Datenformate, Hardware, Software) sind zudem quell-offen („Open Source“) und damit frei verfügbar und dokumentiert.

## Hardware

Zum Abtasten wird der sehr populäre Sony 1/2.3″ CMOS-Sensor IMX477 aus der *Exmor RS* Familie verwendet. Er ist sehr rauscharm und hat mit ca. 11 mm annähernd die gleiche Bilddiagonale wie ein Super 8 Film. Als „Raspberry Pi High Quality Camera“ kostet dieser Sensor zudem nur knapp 60€. Ein passender Raspberry Pi Mini-Computer macht den Sensor zusammen mit einem Vergrößerungsobjektiv zur maßgeschneidert steuerbaren Abtasteinheit und Datenpumpe.

Für den Filmtransport wird einfach ein solider, guter Projektor verwendet. Der transportiert Film nämlich besser, präziser und schonender als alles Selbstgebaute. Es wird auch kein Schrittmotor verbaut, denn ein Projektor hat in der Regel bereits einen kräftigen und geeigneten Motor.

Es wurde viel Wert auf Flexibilität und idealen Betrieb verschiedener möglicher Lichtquellen gelegt. Ich verwende zur Zeit eine 9 Watt LED mit CRI 98, die über einen zur Ulbrichtkugel umgebauten Tischtennisball ideal diffuses Licht erzeugt, um Kratzer, Staub und Laufstreifen verschwinden zu lassen.

Die Kamera braucht ca. 0,45 Sekunden pro Einzelbild, und ein Einzelbild ist knapp 20 MB groß, es entstehen also jede Sekunde gut 40 MB an rohen Bilddaten. Der Scanner schickt diese erheblichen Datenmengen (ca. 75 GB pro 15 m Super 8-Film) idealerweise über das LAN direkt zu einem „richtigen“ Computer, wo sie „live“, also schon während des Scannens, in ein CinemaDNG-Projekt gewandelt werden. Dieses kann direkt und ohne weitere Konvertierungen in z.B. Davinci Resolve geöffnet werden. Ein Scannen direkt auf eine Festplatte oder SSD (ohne Computer) ist aber ebenfalls möglich. Die Wandlung in lesbares CinemaDNG erfolgt dann in einem separaten Schritt.

Bindeglied zwischen dem Benutzer, dem Kamera-Modul, dem Projektor, der Lichtquelle, ggf. einem Kontrollmonitor und dem empfangenden Computer ist eine eigens entwickelte Controller-Platine nebst Software. Auch diese ist frei erhältlich und kann und soll beliebig erweitert, verbessert und verändert werden. Eine fertig bestückte, programmierte und einsatzbereite Controller-Platine biete ich als Kleinserie für interessierte an.
