# Zielvorgabe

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
- Als Bindeglied all der Technik dient ein [Controller-Board](Home-Dokumentation-Schaltung.de.md) auf Atmega 328P Basis (bekannt als "Arduino"), das neben den benötigten Anschlüssen und Spannungen noch ein paar Steuertasten und Drehknöpfe mitbringt, die wir zum Scanbetrieb brauchen.
- Zur Kontrolle und zum Scharfstellen wird ein kleiner 5" HDMI-Monitor mit Auflösung 840x400 verwendet, was zum kadrieren und scharfstellen mehr als Ausreichend ist. Hier darf natürlich experimentiert werden.

### Mechanik
Für den schrittweisen Bildtransport sorgt ein [teilgeschlachteter Projektor](Home-Bauanleitung-Projektorumbau.de.md), der das besser, filmschonender und präziser kann als jede 3D-gedruckte Eigenkonstruktion.  
Für die Gesamtkonstruktion werden ansonsten nur eine stabile Basisplatte (z.B. 22 mm MDF) und ein paar Schrauben und Kleinteile benötigt. Mehr dazu unter [Endmontage](Home-Bauanleitung-Endmontage.de.md). 

### Optik

Herzstück des optischen Systems ist ein Vergrößerungsobjektiv. Diese Objektive haben zum Scannen ideale Eigenschaften: Sie sind „auf nah“ (statt auf unendlich) gerechnet, vignettieren wenig und zeichnen ausgeprochen scharf. Zusätzlich benutzen wir das Objektiv für optimale Leistung in Retrostellung, denn anders als im Vergrößerer liegt das Bild liegt ja nur wenige Zentimeter vor der Linse. Zu guter letzt sind sie meist sehr günstig gebraucht zu haben.

Die detaillierte Bauanleitung für das optische System befindet sich unter [Bauanleitung Objektiv](Home-Bauanleitung-Objektiv.de.md).

### Licht

Da der Film im Scanbetrieb ja viel langsamer läuft als er es im normalen Projektionsbetrieb tut, brauchen wir eine Lichtquelle, die wesentlich weniger Hitze auf den Film bringt als eine 100W Halogenbirne. Eine LED bietet sich hier also an! Sinnvoll (vor allem zum digitalisieren von Farbumkehrfilm) ist es ausserdem, den Film mit etwas kühler temperiertem Licht (~5000K) zu durchleuchten, denn dafür ist der Sensor ausgelegt und zeigt dann auch die beste Dynamik. Zu guter letzt darf die LED keinesfalls gepulst sein (bei gedimmten LEDs ist das meist der Fall), sondern muss kontinuierlich leuchten, sonst gibt es irgendwann unweigerlich Streifen im Ergebnis.

Ich empfehle, eine Lichtquelle auf Basis einer guten, weissen Power-LED selber zu bauen — die zu diesem Projekt gehörende Controller-Platine ("Scan Controller") macht es einem leicht, denn sie kann sehr präzis regelbaren Konstantstrom vom 0-5 A bei Spannungen von 1,5-32 V liefern. Gut ist es, wenn die LED einen CRI von 95 hat, mehr schadet keinesfalls. Man muss es hier aber auch nicht esoterisch übertreiben, denn das meiste Filmmaterial profitiert sowieso noch von einer leichten, globalen (also nicht szenenspezifischen) Farbkorrektur als „Basis“.

Ausführliche bebilderte Anleitungen für zwei mögliche (und von mir umgesetzte Lösungen) finden sich unter [Die Lichtquelle](Home-Bauanleitung-Lichtquelle.de.md).

