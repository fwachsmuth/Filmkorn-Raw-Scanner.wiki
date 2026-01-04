# Ziel

## Ein 12-Bit 4K Filmscanner für ca. 350€

Noch ein DIY-Filmscanner? Schon, aber dieser ist anders: Der Filmkorn Raw-Scanner ist eine OpenSource Projekt, das die Digitalisierung von Schmalfilmen in atemberaubender Qualität zu einem sehr niedrigen Preis ermöglicht. Dieses Projekt wurde bereits 2020 aus einer Wette im deutschen Filmvorführerforum resultierend geboren, nachdem der unsägliche, aber ähnlich bepreiste „Wolverine“ Filmscanner aus China (aka Somikon, aka Winait, aka Kodak, aka Hammacher-Schlemmer) sich als unrettbare, filmzerkratzende Katastrophe herausstellte: Ist es überhaupt möglich, für weniger als 350€ einen wirklich hochqualitativen Scanner zu bauen?

Ja, es ist möglich. Und hier steht nun beschrieben, wie; damit ein jeder seine Filme schonend und in fantastischer Qualität digitalisieren kann. (Anmerkung: Durch die allgemeinen Preissteigerungen der letzten vier Jahre kommt man heute u.U. auf einen Gesamtbetrag von 350-400€, aber einiges hat man vielleicht ja auch schon in der Bastelkiste.)




### Objektiv

Herzstück des optischen Systems ist das Vergrößerungsobjektiv. Diese Objektive haben zum Scannen ideale Eigenschaften: Sie sind „auf nah“ (statt auf unendlich) gerechnet, vignettieren wenig und zeichnen ausgeprochen scharf. Zusätzlich benutzen wir das Objektiv für optimale Leistung in Retrostellung, denn anders als im Vergrößerer liegt das Bild liegt ja nur wenige Zentimeter vor der Frontlinse.

Die detaillierte Bauanleitung für das optische System befindet sich unter [Das Objektiv](https://www.filmkorn.org/das-objektiv/).

![Fertiges optisches System](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-8.jpg?resize=696%2C522&ssl=1)
*Fertig montiertes optisches System des Scanners.*

### Beleuchtungseinheit

Da der Film im Scanbetrieb ja viel langsamer läuft als er es im normalen Projektionsbetrieb tut, brauchen wir eine Lichtquelle, die wesentlich weniger Hitze auf dem Film entwickelt als eine 100W Halogenbirne. Eine LED bietet sich hier also an! Sinnvoll (vor allem zum digitalisieren von Farbumkehrfilm) ist es ausserdem, den Film mit etwas kühler temperiertem Licht (4000-5000K) zu durchleuchten, denn dafür ist der Sensor ausgelegt und zeigt dann die beste Dynamik. Zu guter letzt darf die LED keinesfalls gepulst sein (bei gedimmten LEDs ist das meist der Fall), sondern muss kontinuierlich leuchten, sonst gibt es unweigerlich Streifen im Ergebnis.

Ich empfehle, eine Lichtquelle auf Basis einer guten, weissen Power-LED selber zu bauen — der Controller macht es einem Leicht, denn er kann sehr präzis regelbaren Konstantstrom vom 0-5 A bei Spannungen von 1,5-32 V liefern. Gut ist es, wenn die LED einen CRI von 95 hat, mehr schadet nicht. Man muss es hier aber auch nicht esoterisch übertreiben, denn das meiste Material bekommt sowieso noch eine leichte, globale (also nicht szenenspezifische) Farbkorrektur als „Basis“.

Eine ausführliche bebilderte Anleitung meines Pingpong-Lichts befindet sich unter [Die Lichtquelle](https://www.filmkorn.org/die-lichtquelle/).

Ich selbst habe es bei meiner ersten Lichtquelle ein wenig übertrieben, der Forschungstrieb war stark. Ich habe hier einen Tischtennisball mit einer aus Bariumsulfat und Polyvinylalkohol angerührten Firnis von innen benetzt und daraus eine Miniatur-Ulbrichtkugel gebaut. Der größte Vorteil einer solchen Mischkammer ist absolut ungerichtetes Licht an der Austrittspupille, wodurch Kratzer, Staub und Laufstreifen deutlich unsichtbarer werden. Allerdings haben ein paar kürzlich ausgeführte Versuche mit einer einfachen PTFE-Scheibe als Diffusor quasi identische Ergebnisse gebracht. Andere wiederum bevorzugen punktförmige Lichtquellen für den Callier-Effekt (erhöhte Kantenschärfe) und entfernen Kratzer ggf. nachträglich digital. Hier ist Platz für Experimente!

Eine ausführliche bebilderte Anleitung meines Pingpong-Lichts befindet sich hier (Link folgt).

### Projektor-Umbau

#### Das Bildfenster

Siehe [Das Bildfenster](https://www.filmkorn.org/das-bildfenster/).

#### Störendes entfernen

Siehe [Projektorumbau](https://www.filmkorn.org/filmscanner-projektorumbau/).

### Raspberry Pi aufsetzen

kommt noch

### Controller Anschliessen und Abgleichen

(Bilder fehlen noch) Siehe [Controller anschliessen und abgleichen](https://www.filmkorn.org/filmkorn-scan-controller-anschluss-und-abgleich-des-controllers/).

### Scan-Software auf dem Computer installieren

#### CineDNG Wandlung

kommt noch

#### Farbnegativ Wandlung

kommt noch

### Verwendung der CineDNG Dateien

kommt noch




### Referenzen
- [1] Raspberry Pi 4B mit 4 GB RAM - https://www.berrybase.de/raspberry-pi-4-computer-modell-b-4gb-ram?c=319
- [2] Raspberry Pi High Quality Camera mit C-Mount - https://www.berrybase.de/raspberry-pi-high-quality-kamera
- [3] AliExpress - https://www.aliexpress.com/item/1005005202491215.html
- [4] Ebay - https://www.ebay.de/itm/174818582061
- [5] AliExpress - https://de.aliexpress.com/item/1005006485679125.html
- [6] Ebay - https://www.ebay.de/itm/166490604271?
- [7] gebrauchtes M39 Vergrößerungsobjektiv - https://www.ebay.de/sch/i.html?_from=R40&_trksid=p2334524.m570.l1313&_nkw=vergr%C3%B6%C3%9Ferungsobjektiv+50mm&_sacat=0&_odkw=vergr%C3%B6%C3%9Ferungsobjektiv+50&_osacat=0
- [8] BC 135L (5600K, 9W) - https://www.yujiintl.com/bc-135l/
- [9] Cree CMA1303-0000-000C0Z0AL5A - https://www.mouser.de/ProductDetail/941-CMA1303C0Z0AL5A
- [10] CXB1304-0000-000C0ZB2L5A - https://www.mouser.de/ProductDetail/941-CXB1304C0ZB2L5A
- [11] dieses USB-Nachtlicht - https://www.amazon.de/dp/B01M9CVNUO
- [12] Wärmeleitkleber - https://www.amazon.de/gp/product/B019MNSABG
- [13] ebay - https://www.ebay.de/itm/192535170931
- [14] aliexpress - https://www.aliexpress.com/item/1005006116832195.html
- [15] Controller-Schaltung - https://www.filmkorn.org/filmkorn-scan-controller-die-schaltung/
- [16] Das Objektiv - https://www.filmkorn.org/das-objektiv/
- [17] Die Lichtquelle - https://www.filmkorn.org/die-lichtquelle/
- [18] Das Bildfenster - https://www.filmkorn.org/das-bildfenster/
- [19] Projektorumbau - https://www.filmkorn.org/filmscanner-projektorumbau/
- [20] Controller anschliessen und abgleichen - https://www.filmkorn.org/filmkorn-scan-controller-anschluss-und-abgleich-des-controllers/
