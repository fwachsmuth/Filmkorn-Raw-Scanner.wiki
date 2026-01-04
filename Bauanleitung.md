# Bauanleitung

## Einkaufsliste

Folgende Dinge gilt es zu besorgen, falls sie nicht eh schon in der Bastelkiste liegen. Die Links sind nur beispielhafte Bezugsquellen, oft lohnt ein bisschen Suche, um einen guten Deal zu bekommen.

- [Raspberry Pi 4B mit 4 GB RAM](https://www.berrybase.de/raspberry-pi-4-computer-modell-b-4gb-ram?c=319) – 60 €
- [Raspberry Pi High Quality Camera mit C-Mount](https://www.berrybase.de/raspberry-pi-high-quality-kamera) – 60 €
- C-Mount Zwischenringe, gesamt ca. 60-65 mm, je nach Tiefe des nachfolgenden Adapters (z.B. [AliExpress](https://www.aliexpress.com/item/1005005202491215.html)): Hier lohnt es sich, kleinteilig zu stückeln, bis es passt – 10 €
- M42 auf C-Mount-Adapter ([Ebay](https://www.ebay.de/itm/174818582061) oder [AliExpress](https://de.aliexpress.com/item/1005006485679125.html)) – 15 €
- M39 auf M42 Adapter-Ring ([Ebay](https://www.ebay.de/itm/166490604271?) oder AliExpress) – 5 €
- Ein [gebrauchtes M39 Vergrößerungsobjektiv](https://www.ebay.de/sch/i.html?_from=R40&_trksid=p2334524.m570.l1313&_nkw=vergr%C3%B6%C3%9Ferungsobjektiv+50mm&_sacat=0&_odkw=vergr%C3%B6%C3%9Ferungsobjektiv+50&_osacat=0) mit 50 mm Brennweite (ebay) — ich verwende z.B. ein EL-Nikkor 2.8/50, aber es gibt eine Menge anderer guter Linsen – 20 €
- Eine LED mit gutem CRI und Tageslichtfarbe. Ich verwende eine etwas betagte YUJILEDS Full Spectrum CRI 98 COB LED [BC 135L (5600K, 9W)](https://www.yujiintl.com/bc-135l/) für €20, die aber schon eine Weile nicht lieferbar zu sein scheint. Eine gute Alternative könnten z.B. die [Cree CMA1303-0000-000C0Z0AL5A](https://www.mouser.de/ProductDetail/941-CMA1303C0Z0AL5A) oder [CXB1304-0000-000C0ZB2L5A](https://www.mouser.de/ProductDetail/941-CXB1304C0ZB2L5A) für knapp €5 sein (ungetestet) — auf dem LED Markt tut sich sehr schnell sehr viel Gutes. Auch [dieses USB-Nachtlicht](https://www.amazon.de/dp/B01M9CVNUO) ist einen Versuch wert – 10 €
- Kühlkörper und ggf. Lüfterchen für die LED (40 x 40 mm passt gut ins Lampenhaus), ggf. [Wärmeleitkleber](https://www.amazon.de/gp/product/B019MNSABG) oder -paste, falls nötig – 10 €
- 5″ HDMI LCD Display ([ebay](https://www.ebay.de/itm/192535170931) oder [aliexpress](https://www.aliexpress.com/item/1005006116832195.html)). Natürlich kann auch ein bereits vorhandener Monitor verwendet werden. Das kleine Ding ist aber zum Kadrieren und Scharfstellen praktisch und passt als „Deckel“ für den Controller – 25 €
- Einen alten, gern defekten Noris-Projektor o.ä. (mehr zur Projektorwahl unten) – 25 €
- Kleinmaterial: Sugru und/oder Epoxyknete, ein paar Schrauben, eine HT-Rohr-Schelle, Holz- oder MDF-Platte als Basis

Damit liegt man bei ca. 240€. Des weiteren benötigt man dann noch die Controller-Platine, die bei mir als fertig bestückte Platine für € 149,- zu beziehen ist, solange Nachfrage und Vorrat stimmen (TKTKTKTKTKTK Link).

Wer mag, kann den Controller auch auf einer Lochrasterplatine aufbauen, hierfür gibt es aber keine Anleitung und die Fehlersuche ist schwer. Unten abgebildet ist exemplarisch mein erster Prototyp auf Kurzstreifenraster, BoBs für einige der Chips verwendend. Den Schaltplan und eine detaillierte Beschreibung der kompletten Controller-Schaltung gibt es für Interessierte unter [Controller-Schaltung](https://www.filmkorn.org/filmkorn-scan-controller-die-schaltung/).

![Controller-Prototyp, Vorderseite](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Veroboard-2.jpg?resize=696%2C522&ssl=1)
*Lochrasterplatine des ersten Controller-Prototyps, Vorderseite.*

![Controller-Prototyp, Rückseite](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Veroboard-1.jpg?resize=696%2C522&ssl=1)
*Lochrasterplatine des ersten Controller-Prototyps, Rückseite.*

## Projektorwahl

Grundsätzlich eignet sich **jeder Projektor mit Gleichstrommotor** zum Umbau als Scanner. (Gleichstrommotoren haben mindestens all jene Projektoren, die sich in der Geschwindigkeit regeln lassen, ohne dafür einen Riemen, Treibräder oder Zahnräder umlegen zu müssen). Der Controller gibt dem vorhandenen Motor einfach so lange Strom, bis er eine Umdrehung geschafft hat, dann bremst er ihn. Das ist schnell, einfach, zuverlässig und leiser als ein „singender“ Schrittmotor.

Wichtig bei der Auswahl des Projektors ist ein guter Bildstand. Ich empfehle einen Projektor, der den Film mittels Zahnrolle („Vorwickler“) kontinuierlich bewegt, und dies nicht allein dem Greifer überlässt. Auch wenn letzteres beim Projizieren oft erstaunlich gut funktioniert, könnte das beim „Schrittbetrieb“ eines Scanners ganz anders aussehen, denn die gebende Filmspule muss mit jedem Transportschritt neu aus dem Stillstand beschleunigt werden. Das ist Stress für den Film und könnte den Bildstand negativ beeinflussen.

Meine Wahl ist ein quasi beliebiger, möglichst einfacher **Noris** Projektor der Firma „Ernst Plank KG, Nürnberg“. Diese Projektoren sind eher unsexy und damit meist sehr günstig, haben sehr häufig Gleichstrommotoren, verwenden Vor- und Nachwickelrollen mit schlupffreiem Kettenantrieb und sind überall dort, wo es drauf ankommt (Filmbahn!), aus solidem Metall gefertigt. Auch machen es viele Modelle (siehe unten) sehr einfach, das Filmende zu erkennen, um den Scanvorgang automatisch zu beenden. Sie haben aber noch einen weiteren, gern übersehenen und recht seltenen Vorteil: Der Filmandruck erfolgt von der Lampenseite, nicht von der Objektivseite aus. Dadurch gibt es keine Schärfesprünge, wenn sich die Filmdicke ändert, da die Schichtseite ihre Lage nie wechselt. So lassen sich auch gemischte, auf einer Rolle zusammengeschnittene Filmmaterialien scannen, ohne die Schärfe nachregeln zu müssen.

Zu guter letzt sind die Projektoren arm an Schnickschnack und Elektronik und lassen sich daher vortrefflich schlachten.

Gern möchte ich aber von anderen Umbauten hören, da geht bestimmt eine Menge. Bitte ggf. in den Kommentaren melden!

## Kleine Noris Modellkunde

Ideal geeignete Modelle von Noris sind wohl (mindestens):

- Noris Exclusiv 1000
- Noris Exclusiv 2000
- Noris Exclusiv 2000 D
- Noris Record D
- Noris Record D100
- Noris Record L
- Noris Record L100
- Noris Record SM
- Noris Record SMD
- Noris Record SM1200
- Noris Präsident
- Noris Präsident D

Alle Modelle mit einem D im Namen können übrigens mit wenigen Handgriffen auf Normal-8 Film umgebaut werden, so sich die beiden Zahnrollen und das N8-Gate noch im Lampenhausdeckel befinden. Praktisch! Die D-Modelle erkennt man auf Fotos schnell am vorderen Spulenarm, auf den eine weisse Adapterhülse geschoben ist.

Nicht geeignet sind wohl die alle „Noris Nori**mat**“ Modelle, leicht am hinten angeflaschten Kassettenrekorder zu erkennen. Sie sind nicht nur mit Elektronik zugebaut, sondern haben offenbar auch keinen regelbaren DC-Motor.

Vermutlich durchaus auch geeignet aber eigentlich „zu edel“ sind wohl die gut 20 verschiedenen „Noris Nori**sound**“ Modelle, die zwar keinen Kassettenrecorder mitbringen, aber überflüssige Hardware für Pistentonwiedergabe bereitstellen. Ggf. raus damit! Viele dieser Modelle sind übrigens auch Zweiformat-tauglich, und das ohne Umbau, per Schalter.

Abraten würde ich von den späten, in Japan von Yamawa oder Chinon gefertigten Modellen Norisound 512, 410, 412 und 510. Die sind auch schnell als Kuckuckseier zu erkennen. Ganz alte Modelle mit offenerem Filmpfad (Record, Record 100, „Super 8“) sind grundsätzlich geeignet, bringen aber keine Filmendeerkennung mit.

Eine ausführliche bebilderte Anleitung des Umbaus befindet sich hier (Link folgt).

## Das Bildfenster

Damit der Heimkinofreund nicht ständig den Bildstrich nachregeln muss, schummeln 8 mm Projektoren ein bisschen: Sie beschneiden das Filmbild großzügig und zeigen nur einen Ausschnitt dessen, was eigentlich auf dem Film zu sehen ist. Beim Projizieren mag das hilfreich sein (gerade bei schlechtem Bildstand), beim Scannen möchte man aber eigentlich immer alles sehen, was auch auf dem Film zu sehen ist (auch wenn es sich nicht gerade um [Attentate auf amerikanische Präsidenten](https://www.assassinationresearch.com/v2n2/zfilm/zframe067.html) handelt).

Deshalb lohnt es, das Filmfenster entsprechend aufzufeilen. Dieser Schritt ist optional, aber empfehlenswert, und nicht so schwer wie er klingt. Wenn man sich Zeit lässt und behutsam vorgeht, ist das viel einfacher, als es klingt, also nur Mut!

Laut SMPTE Standard S149-2004 ist das von der Kamera zu belichtende Super 8 Filmbild 5,69 x 4,22 mm groß. Das des Projektors ist nur mit 5,36 x 4,01 mm spezifiziert, und in der Praxis oft sogar noch deutlich kleiner ausgeführt. Viele Kameras belichten dabei sogar noch etwas breiter als die Norm es erlaubt, es gibt also viel bisher ungesehenes zu entdecken!

Insgesamt sollte man das Bildfenster auf ca. 6,2 x 4,6 mm bringen, dann hat man Luft zu allen Seiten und kann auch MAX-8 scannen. ***Das Ziel ist also, je ca. 0,8 mm in der Höhe und 0,6 mm in der Breite zu gewinnen.*** Auf besondere Genauigkeit kommt es nicht an; es gilt aber: Was weg ist, ist weg. Daher lieber immer erstmal behutsam feilen und ggf. nacharbeiten!

Falls ein zweiformatiger D-Projektor umgebaut werden soll: Das N8 Gate sollte man auf ca. 4,1 mm x 5,2 mm bringen — ebenfalls ca. 0,8 mm mehr in beiden Richtungen

Beim Noris ist das Filmfenster sehr leicht zugänglich. Zunächst klappt man den Objektivträger schräg nach vorne. Bei den D-Modellen kann man das Gate einfach zur Seite abziehen (bzw. aufstecken), bei den reinen S8-Modellen löst man die große Schlitzschraube:

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektivhalter.jpg?resize=696%2C522&ssl=1)

*Das am Objektivträger montierte Filmfenster lässt sich mit nur einer Schraube einfach entfernen*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-12-1.jpg?resize=696%2C522&ssl=1)

*Links ein unmodifiziertes Filmfenster am Objektivträger, rechts ein bereits aufgefeiltes (ohne Objektivträger, aus einem D-Modell). Rechts oben der schmale Greiferschlitz.*

Zum Umarbeiten ist es sehr hilfreich, mit einer Lupenbrille oder gar unter einem Auflichtmikroskop zu arbeiten — man sieht was man tut, und vor allem ist man durch die Vergrößerung automatisch viel behutsamer. Es geht aber auch ohne. Nimmt man sich hier einen Satz Nadelfeilen und zwei Stunden Zeit, bekommt das auch jemand unerfahrenes prima hin. Ich empfehle ein schrittweises vorgehen, wie auf der folgenden Bilderstrecke ersichtlich. Feilt man „auf ganzer Breite“, verliert man schnell den Überblick, wie weit man schon ist. Ach ja: Wenn möglich nicht abrutschen. Die Filmbahn selbst sollte nichts abkriegen, abkleben kann helfen!

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-01.jpg?resize=696%2C696&ssl=1)

*Das unbearbeitete Bildfenster*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-02.jpg?resize=696%2C696&ssl=1)

*Rechts sieht man, dass oben und unten ca. 0,4 mm abgetragen wurden. Das ist die Zielhöhe.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-03.jpg?resize=696%2C696&ssl=1)

*Nun wurde die gleiche Menge auch links abgetragen. Die verbliebenen Stege helfen beim orientieren und werden als letztes entfernt*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-04.jpg?resize=696%2C696&ssl=1)

*Hier sind die Ecken noch rund, die mache ich erst am Schluss mit einer dünnen Dreiecksfeile*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-05.jpg?resize=696%2C696&ssl=1)

*Nach rechts ist nur wenig Luft, dann kommt das Perfoloch. Hier nur wenig wegnehmen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-06-e1707653583370-1024x1024.jpg?resize=696%2C696&ssl=1)

*In Richtung Tonspur kann man eine ganze Menge entfernen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-07-e1707653635399-1024x1024.jpg?resize=696%2C696&ssl=1)

*Weiter als bis zur Mitte der Kufe (links) sollte man aber nicht gehen, damit der Filmandruck plan und gewahrt bleibt.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-08-e1707653660313-1024x1024.jpg?resize=696%2C696&ssl=1)

*Ggf. noch etwas begradigen… fürs Auge. Die Rechtwinkligkeit lässt sich ggf. sehr gut durch Projektion ohne Film prüfen.*

Es empfiehlt sich, den Fortschritt zwischendurch ab und zu zu prüfen, in dem man das Filmfenster wieder in den Projektor einbaut und mit einem Stück Filmrest prüft, ob rundum alles sichtbar ist.

Das war die Grobarbeit, jetzt wird nachgearbeitet, damit es auch ja keine Laufstreifen gibt. Wer hat, zieht Grat und Brauen mit Hemmungsfeilen ab. Man bekommt sie aber auch mit einer Dental-Sonde gut abgeschert. Auch die Rückseite des Bildfensters auf Grat prüfen!

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Feilen.jpg?resize=696%2C522&ssl=1)

*Meine Lieblingsfeilen — links grob, rechts fein. Baumarkt geht hier aber auch.*

im Anschluss poliere ich das ganze vorsichtig mit einem am Dremel angebrachten Filzkörper bei niedriger Drehzahl. Als Polierpaste schwöre ich auf „Nettoyant Flitz“, eine Chrompolitur o.ä. feines Zeug geht aber sicherlich auch. Hauptsache man trägt nicht nennenswert Substanz ab.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Polieren.jpg?resize=696%2C522&ssl=1)

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-09.jpg?resize=696%2C696&ssl=1)

*Keine Brauen mehr da, die Kanten leicht verrundet. Bitte beosnders auf die Ecken achten, die in die Kufe ragen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Gate-11.jpg?resize=696%2C696&ssl=1)

*Auch die seitlichen Auflageflächen sind glatt und makellos. Was man hier sieht, ist noch nicht vollständig entfernte Polierpaste. 🙂*

Im Anschluss die Polierpaste und den Abrieb sehr sehr gründlich entfernen (Spülen, Druckluft, whatever) und mit einem trockenen, sauberen Baumwolltuch spiegelglatt polieren. Wer der optischen und sensorischen Kontrolle nicht glaubt, kann noch ein Stück weißen Vorspann mit Whitebord-Marker bemalen und durch den Filmkanal ziehen. Das zeigt eventuellen Grat sofort.

Wer Perfektionist ist, kann das Filmfensters jetzt noch abkleben und von hinten mit scharzem Mattlack benebeln, um sicher gehen, dass es keine Reflektionen an den Innenkanten des Filmfensters gibt.

Fertig!


### Referenzen
- [1] Attentate auf amerikanische Präsidenten - https://www.assassinationresearch.com/v2n2/zfilm/zframe067.html

## Das Objektiv

Um das Filmbild auf den Sensor des Kameramoduls zu bannen, wird in diesem Scanner etwas so hochoptimiertes wie leicht verfügbares verwendet: Ein Vergrößerungsobjektiv.

Diese Optiken gibt es massenhaft von namenhaften Herstellern und oft für wenig Geld, denn sie sind für normale, bildmässige Fotografie weniger geeignet — nicht durch das ihnen eigene M39 Gewinde, sondern weil sie für den Nahbereich gerechnet wurden. Vergrößerungsobjektive arbeiten originär ja immer im Nahbereich (fast nie ist das Fotopapier mehr als einen Meter vom Negativ entfernt), verzeichnen so gut wie gar nicht, sind knackscharf und vignettieren wenig — all das natürlich vor allem dann, wenn die *förderliche Blende* gewählt ist. Bei dieser Blendenzahl bringt das Objektiv Höchstleistung. Fast immer liegt die förderliche Blende vor, wenn man das offene Objektiv um zwei bis drei ganze Stufen abblendet. Ein Objektiv mit der (voll geöffneten) Lichtstärke 1:2.8 zum Beispiel hat seine höchste Leistung im Blendenbereich 5,6 bis 8. Darüber und darunter sinkt die Abbildungsleistung wieder.

Vergrößerungsobjektive für Kleinbildfilme haben fast immer ein M39 Gewinde. Dieses kann mit einem simplen Adapterring auf M42 erweitert werden und passt dann direkt in den M42- auf C-Mount Adapter. Damit das Filmbild vom Sensor scharf gesehen werden kann, vergrößern wir den Abstand zwischen Kameramodul und dem Objektiv mit Hilfe der Zwischenringe.

Bei der Auswahl der Zwischenringe ist ein bisschen Experimentieren angesagt, mit zusammen etwa 60 mm sollte man etwa richtig liegen und etwas mehr als das (aufgefeilte) Gate des Projektors erfassen können. Mit 60 mm Zwischenringen sieht es etwa so aus:

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/01/overscan.jpg?resize=696%2C521&ssl=1)

*Bildstrich oben und unten sind noch zu sehen, ebenso die Ränder der benachbarten Einzelbilder*

Das eigentlich einzige Kriterium, das ich bei der Anschaffung des Vergrößerungsobjektiv zu beachten empfehle, ist mindestens einen Vierlinser zu nehmen. Die ganz billigen Dreilinser fallen qualitativ doch deutlich zurück. Für das Digitalisieren von 8 mm Schmalfilmen eignen sich die sehr üblichen 50 mm Brennweite glücklicherweise bestens.

Der Zusammenbau des optischen Systems ist einfach und im folgenden detailliert beschrieben.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-7.jpg?resize=696%2C522&ssl=1)

Von links nach rechts (Hier die [Einkaufsliste mit ein paar Links](https://www.filmkorn.org/ein-12-bit-4k-filmscanner-fuer-ca-350e/#shoppinglist)):

- Das Raspberry Pi HQ Camera-Modul
- C-Mount Zwischenringe mit einer Gesamtlänge von ca. 60 mm
- einen C-Mount auf M42-Adapter
- einen M39 auf M42 Adapterringg
- das Vergrößerungsobjektiv **mit** passendem Objektivdeckel
- das Objektiv des verwendeten Projektors, bzw. dessen Hülse als mechanische Führung

Alles vom Kameramodul bis zum Vergrößerungsobjektiv wird einfach miteinander verschraubt:

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-6.jpg?resize=696%2C522&ssl=1)

Wichtig ist aufzupassen, dass auf den Sensor kein Dreck kommt. Natüclich kann man ihn reinigen, durch seine recht kleine Fläche (11 mm Diagonale) ist aber wirklich jedes kleinste Staubkorn sichtbar. Daher am besten die Zwischenringe und den M42-Adapter gründlich ausblasen und direkt aus der Verpackung genommen verschrauben, das Vergrößerungsobjektiv versiegelt den Tubus dann und das System ist staubsicher. Das Flachbandkabel lässt sich am Kameramodul einfach entfernen, indem man den Stecker vorsichtig aufschiebt, das macht das Handling einfacher und man zieht sich keinen Kabelbruch zu.

Damit das ganze später stabil mit dem Projektor verbunden bleibt (man glaubt nicht wie sehr kleinste Erschütterungen sonst zu Erdbeben werden), schlachtet man das Projektionsobjektiv als Halterung. Dazu werden alle Linsen entfernt. Man kann diese Objektive meist einfach mit einer beherzten Bewegung auseinander knacken.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-5-1.jpg?resize=696%2C522&ssl=1)

Nur der äußere Teil wird benötigt, der Rest kann in die Bastelkiste. Der leere Tubus muss jetzt mit der *Vorderseite* des Objetivdeckels verbunden werden. und damit das Licht es durch den Tubus schafft, muss in den Objektivdeckel ein Loch gebohrt werden.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-4.jpg?resize=696%2C522&ssl=1)

Ich habe hier einen 30 mm Forstnerbohrer verwendet — es muss aber überhaupt nicht hübsch und gerade werden. Man kann den Objektivdeckel auch mehrfach mit einem kleinen Bohrer im Kreis lochen und das Mittelstück dann herausbrechen. Sieht am Ende keiner!

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-3.jpg?resize=696%2C522&ssl=1)

Zur Herstellung der Verbindung empfehle ich ein halbes Päckchen Sugru. Natürlich geht auch Expoxyknete, Sugru lässt aber mehr Korrekturen (Zentrierung!) zu und lässt sich ggf. spurlos wieder entfernen. Heißkleber wäre auch denkbar, aber ich weiss nicht, wie thermostabil die Kunststoffe hier sind. Zumal wir die andere Hälfte Sugru eh noch brauchen können (siehe unten)

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-2.jpg?resize=696%2C522&ssl=1)

Mit einem angefeuchteten FInger bebkommt man sogar eine hübsch glatte Oberfläche hin. Man kann jetzt noch in aller Ruhe die Zentrierung korrigieren. Kontrollieren kann man sie recht gut auf einem Plattenteller. 🙂 So ultragenau muss das ganze aber gar nicht zentriert sein, denn der Objektivdeckel lässt sich später ja ggf. noch drehen. Augenmaß reicht.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-1-1.jpg?resize=696%2C522&ssl=1)

Das Sugru sollte man 24 Stunden durchtrocknen lassen, dann ist es ausgehärtet — und fertig ist das optische System!

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Objektiv-8.jpg?resize=696%2C522&ssl=1)

So, und um das angebrochene Sugru-Päckchen nicht zu vergeuden, verlängert man damit am besten gleich den Filmeinlaufverschluss am noch umzubauenden Projektor. Das sollte so aussehen:

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Film-Ende-Sensor-2.jpg?resize=696%2C522&ssl=1)

Es gilt hier, den schwarzen Kunststoffknopf nach vorne um ca. einen Zentimeter zu verlängern. Das ganze wird die Basis des Film-Ende-Sensors. Von oben sollte es bei geöffnetem Filmkanal etwa so aussehen:

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Film-Ende-Sensor-1.jpg?resize=696%2C522&ssl=1)

Links von der aufgesetzten Verlängerung muss der Film ungehindert einlaufen können, rechts sollte sich eine ca. rechtwinklige Kante zur Projektorfront bilden. Hier wird später ein optischer Sensor montiert.

Sugru lässt sich übrigens in erhärtetem Zustand prima mit dem Cuttermesser schnitzen, auch hier muss mal also nicht sonderlich genau arbeiten.

So, Zeit für ne Tasse Tee!


### Referenzen
- [1] Einkaufsliste mit ein paar Links - https://www.filmkorn.org/ein-12-bit-4k-filmscanner-fuer-ca-350e/#shoppinglist

## Die Lichtquelle

Ich selbst habe es bei meiner ersten Lichtquelle ein wenig übertrieben, der Forschungstrieb war stark. Ich habe hier einen Tischtennisball mit einer aus Bariumsulfat und Polyvinylalkohol angerührten Firnis von innen benetzt und daraus eine Miniatur-Ulbrichtkugel gebaut. Der größte Vorteil einer solchen Mischkammer ist absolut ungerichtetes Licht an der Austrittspupille, wodurch Kratzer, Staub und Laufstreifen deutlich unsichtbarer werden. Allerdings haben ein paar kürzlich ausgeführte Versuche mit einer einfachen PTFE-Scheibe als Diffusor ebenfalls hervoragende Ergebnisse gebracht. Andere wiederum bevorzugen punktförmige Lichtquellen für den Callier-Effekt (erhöhte Kantenschärfe) und entfernen Kratzer ggf. nachträglich digital. Hier ist viel Platz für Experimente!

Eine ausführliche bebilderte Anleitung meines Pingpong-Lichts befindet sich hier (Link folgt).

## Power-LED mit PTFE-Diffusor

Die hier beschriebene Lichtquelle ist sehr einfach aufzubauen, ist preiswert, kommt ohne aktive Kühlung aus und steht qualitativ der von mir zuvor (sehr aufwendig) gebauten Ulbrichtkugel offenbar in nichts nach. Genaue Vergleichstests, die zeigen ob die Ulbrichtkugel nicht doch noch etwas besser Kratzer und Laufstreifen kaschiert, stehen noch aus. Die hier verwendete COB-LED ist eine [Cree CXB1304-0000-000C0ZB2L5A](https://www.mouser.de/ProductDetail/941-CXB1304C0ZB2L5A) in der 9V Version. Diese LED hat einen hervorragenden CRI, ein sehr gleichmässiges Spektrum und einen sehr hohen Wirkungsgrad, verheizt also relativ wenig. Dabei ist sie auch noch preiswert.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe.jpg?resize=696%2C522&ssl=1)

*Als Träger für die COB-LED wird ein 40 x 40 x 20 mm Kühlkörper dort montiert, wo ursprünglich der Halter für die Projektor-Birne saß. Man kann den Kühlkörper zwar einfach mit Wärmeleitkleber an das Projektorchassis kleben, ich verschraube ihn aber lieber, um später ggf. die Lichtquelle einfach wechseln zu können. Zum Verschrauben lassen sich die beiden vorhandenen Löcher (im Bild mittig) wiederverwenden.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-1.jpg?resize=696%2C522&ssl=1)

*Hierzu den Kühlkörper an der vorderen Kante ausrichten (so ist er gerade) und von hinten mit einem Bleistift die beiden Löcher anzeichnen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-2.jpg?resize=696%2C522&ssl=1)

*Der Lochabstand beträgt hier genau 30 mm. Das kann sich von Projektor zu Projektor aber durchaus unterscheiden…*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-3.jpg?resize=696%2C522&ssl=1)

*Mit einem HSS-Bohrer wurden zwei M2.5 Löcher gebohrt. Es empfiehlt sich, hierbei gleich durch zwei oder drei Kühlrippen zu bohren, damit die haltende Schraube genug Platz hat. In die Löcher habe ich schnell M3-Gewinde geschnitten, da ich keine passenden M2.5 Schrauben in meinem Vorrat gefunden habe.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-4.jpg?resize=696%2C522&ssl=1)

*Damit meine M3-Schrauben auch durch das Projektorchassis passen, habe ich die vorhandenen M2.5 Löcher auf 3 mm augebohrt. Das untergelegte Papier sammelt zuverlässig die Aluminiumspäne auf, die möchte man ja nicht in der Mechanik kleben haben…*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-5.jpg?resize=696%2C522&ssl=1)

*Die zwei M3-Schrauben (hier 8 mm lang) werden von der Motorseite aus eingesteckt und in den Kühlkörper geschraubt.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-6.jpg?resize=696%2C522&ssl=1)

*Mit einer Taschenlampe lässt sich nun ganz gut feststellen, wo die LED sitzen muss, um möglichst zentriert im FIlmfenster zu sein. (So super genau kommt es aber durch den Diffusor nicht drauf an.) Den Mittelpunkt mit einem Bleistiftpunkt markieren.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-7.jpg?resize=696%2C522&ssl=1)

*Die Trägerplatine der LED ist 13 x 13 mm groß, mit dem Geodreieck zeichnet man eine entsprechende Fläche auf dem Kühlkörper an. *

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-8.jpg?resize=696%2C522&ssl=1)

*Die LED wird jetzt mit (wenig) Wärmeleitkleber auf den Kühlkörper gedrückt und provisorisch fixiert, bis der Kleber ausgehärtet ist. Alternativ kann man sie natürlich auch mit einfacher Wärmeleitpaste und zwei Schrauben, die die Platine einklemmen, noch eleganter befestigen. Achtunf: Die LED am besten so ausrichten, dass die Kabel nach hinten unten im Projektor zeigen, so sind die der Motorwelle nicht im Weg.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-9.jpg?resize=696%2C522&ssl=1)

*Den Diffusor habe ich aus einem Stück PTFE-Platte geschnitten, die es sehr Preiswert bei Ebay gibt. Die Platte hier ist 1 mm dick und etwas 20 x 50 mm groß, so ist sie dem Greifer nicht im Weg. PTFE lässt sich gut mit einem scharfen Cuttermesser schneiden.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-10.jpg?resize=696%2C522&ssl=1)

*Der Diffusor wird von hinten aufs Bildfenster befestigt. Hier habe ich das einfach mit Klebeband gemacht, um das Bildfenster ggf. auch von hinten einfach reinigen zu können.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-11.jpg?resize=696%2C522&ssl=1)

*Der Kühlkörper mit der aufgebrachten LED wird jetzt seitlich dünn mit Wärmeleitpaste bestrichen und fest an das Chassis geschraubt. Im obigen Bild messe ich gerade die Temperatur nach 20 Minuten Betrieb: Diese LED kommt dieserart passiv gekühlt ohne Lüfter aus, der Kühlkörper wird nicht wärmer als Körpertemperatur. (Ab 50° würde ich einen Lüfter einbauen). Bei 450 mA sehe ich eine Vorwärtsspannung von 8,8 V und nach 20 Minuten ist der Kühlkörper nur 32° warm. Diese Parameter sehen ideal für Dauerbetrieb aus.
Auch bei 600 mA (und UF = 9,1 V) wird sie nur 37° warm und ist ensprechend etwa 50% heller. Die Lichtqualität und erreichte Farbtemperatur unter diesen Bedingungen wären aber noch zu testen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-12.jpg?resize=696%2C522&ssl=1)

*Die LED im Einsatz, hier fürs Foto aber auf 5 mA runtergedimmt 😉*

Fertig!


### Referenzen
- [1] Cree CXB1304-0000-000C0ZB2L5A - https://www.mouser.de/ProductDetail/941-CXB1304C0ZB2L5A

## Simpel

## Ulbrichtkugel

## Projektorumbau

Diese Anleitung zeigt den Umbau des Projektors exemplarisch am Beispiel eines Noris Projektors. Es lässt sich sicherlich aber quasi jeder Projektor umbauen, die nötigen Schritte sind wohl immer die gleichen:

1. **Entfernen der Lamp und des Lampenhalters**
1. *Optional: Platz schaffen durch Entfernen überflüssiger Technik (Lüfter, Schalter, Elektronik)*
1. *Optional: Entfernen der Flügelblende — nur nötig bei Einbau einer Ulbricht-Kugel*
1. *Optional: Ausbau der Projektorsteuerung*
1. *Optional: Nutzbarmachung des Trafos */ *Einbau eines Schaltnetzteils*
1. **Anbringen der optischen Sensoren**

Die folgenden Bilder sind von einem Noris 100D, die Modelle ähneln sich aber alle sehr.

### Entfernen der Lamp und des Lampenhalters

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-20.jpg?resize=696%2C522&ssl=1)

*Zunächst wird die Lampe entfernt und der Lampensockel samt Anschlussklemme entfernt*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-1-1.jpg?resize=696%2C522&ssl=1)

*Die Lampenhalterung wird abgeschraubt. Es gibt hier verschiedene Versionen, aber alle sind einfach festgeschraubt*

### Platz schaffen durch Entfernen überflüssiger Technik (Lüfter, Schalter, Elektronik)

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/CleanShot-2024-02-11-at-23.10.48.jpg?resize=696%2C618&ssl=1)
Die hier folgenden Schritte sind optional. Man kann die ganze Technik auch im Projektor lassen und einfach nur den Motor abklemmen. Die Flügelblende muss nur ausgebaut werden, wenn man eine Ulbricht-Kugel als Lichtquelle verwenden will, denn diese muss möglichst dicht an das Filmfenster bewegt werden, um vollen Effekt zu zeigen.

Bei Einsatz einer LED mit Diffusorscheibe kann man alle Folgenen Schritte bis „**Ausbau der Projektorsteuerung**“ überspringen.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-2-1.jpg?resize=696%2C496&ssl=1)

*Unter dem Lampenhalter wird nun eine Schraube sichtbar, die das Lüftergehäuse auf der Rückseit festhält. Raus damit!*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-3-1.jpg?resize=696%2C522&ssl=1)

*Auch die untere Schraube des Lüftergehäuses wird entfernt (diesmal von der Rückseite aus)*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-4-1.jpg?resize=696%2C522&ssl=1)

*Nun lässt sich das Lüftergehäuse abziehen. Es wird nicht mehr benötigt.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-5-1.jpg?resize=696%2C522&ssl=1)

*Das Lüfterrad ist mit einem Seegerring gesichert. Diesen leicht Aufbiegen und von der Achse schieben*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-6-1.jpg?resize=696%2C522&ssl=1)

*Um das Lüfterrad von der Achse zu bekommen, muss der Motor nach hinten geschoben werden. Hierzu die vordere Schraube der Halteschelle etwas lösen*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-7-1.jpg?resize=696%2C522&ssl=1)

*Nun lässt sich das Lüfterrad abziehen. (Wenn der Motorriemen getauscht werden muss, ist jetzt ein guter Zeitpunkt, ihn über die Welle zu bekommen!) *

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-8-1.jpg?resize=696%2C522&ssl=1)

*Einige Noris haben oberhalb der Motorwelle noch einen Microschalter, der durch einen Fliehkraftmechanismus betätigt wird (zur Verringerung der Lampenspannung im Slomo- oder Stillstandsbetrieb). Um diesen Auszubauen, schraubt man erst den Schalter selbst ab. Die Kabel einfach alles abknipsen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-9-1.jpg?resize=696%2C522&ssl=1)

*Nachem Schlater entfernt man dessen gesamte Halterung*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-10-1.jpg?resize=696%2C522&ssl=1)

*Jetzt lässt sich auch der Wärmeschutzfilter entnehmen. Wird ebenfalls nicht mehr benötigt!*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-11-1.jpg?resize=696%2C522&ssl=1)

*Jetzt liegt die Flügelblende schön frei, so dass sich die drei Flügel bequem abtrennen lassen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-12-1.jpg?resize=696%2C522&ssl=1)

*Das geht sehr einfach mit einem Dremel mit Trennscheibe. Ich halte en Dremel stationär und drehe mit der Hand vorne langsam an der Motorwelle, dann verkantet man nicht. (Achtung: Funkenflug, natürlich Schutzbrille etc. tragen)*

Es ist sehr hilfreich, wenn ggf. eine zweite Person mit dem Staubsauger den beim Schneien entstehenden Schleifstaub absaugt. Die Eisenspäne setzen sich sonst an allen magnetischen Oberflächen (Motor!) fest und verbinden sich mit dem Fett der bewegten Teile zu einem garstigen Schleifmittel. Zusätzlich oder alternativ sollte man beim schneiden alle anderen Projektorteile gut abdecken (im Foto vergessen).

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-13-1.jpg?resize=696%2C522&ssl=1)

*Die abgetrennten Flügel*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-20-1.jpg?resize=696%2C522&ssl=1)

*Nun gilt es noch, den verbliebenen Ring wegzuschneiden, damit er der Ulbrichtkugel nicht im Weg ist. Vorsicht dabei mit dem Greifernocken und dem Schmierfilz! Es empfiehlt sich, den Dremel stationär zu halten und langsam mit der Hand die Motorwelle zu drehen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-21.jpg?resize=696%2C522&ssl=1)

*Der abgetrennte Ring kann nun von der Welle entfernt werden. Nun ist Platz für den Tischtennisball!*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-18-1.jpg?resize=696%2C522&ssl=1)

*Die einzigen Kabel die wir in jedem Fall brauchen werden, sind diese beiden hinten am Motor. Sie sollten aber verlängert oder durch längere getauscht werden*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Fliehkraftregler.jpg?resize=696%2C522&ssl=1)

*Falls auf der Motorwelle noch ein Fliehkraftschalter sitzt (z.B. für ein Wärmeschutzfilter oder eine Begrenzung der Lampenhelligkeit), kann man diesen mit etwas Klebeband umwickeln, damit er später nicht klappert.*

### Ausbau der Projektorsteuerung

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/CleanShot-2024-02-11-at-23.10.48.jpg?resize=696%2C618&ssl=1)
Der Ausbau der Projektorsteuerung ist nur nötig, wenn man den eingebauten Trafo weiterverwenden möchte oder ein Schaltnetzteil ***in******den Projektor einbauen*** will. Man kann stattdessen auch ein externes Netzteil direkt an die Controller-Platine anschliessen, in diesem Fall macht man unten beim Schritt „**Anbringen der optischen Sensoren**“ weiter.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-14-1.jpg?resize=696%2C522&ssl=1)

*Die Platine wird mittig von einer Schraube gehalten, die sich von unten entfernen lässt*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-15-1.jpg?resize=696%2C522&ssl=1)

*Um die Platine zu entfernen, muss der Schalterblock gelöst werden, in dem die zwei ihn haltenden Schrauben in der Bodenplatte gelöst werden*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-16-1.jpg?resize=696%2C522&ssl=1)

*Auch den Gleichrichter lösen, er ist sonst im Weg*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-17-1.jpg?resize=696%2C522&ssl=1)

*Jetzt lässt sich der Schaltblock herausruckeln. Dazu alle vier Tasten gleichzeitig drücken und alle Kabel an der Platine abknipsen.*

### Nutzbarmachung des Trafos

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/CleanShot-2024-02-11-at-23.10.48.jpg?resize=696%2C618&ssl=1)
Auch die hier folgenden Schritte sind optional. Den vorhandenen Trafo sollte man nur wiederverwenden, wenn man sich mit Elektrik und den nötigen Sicherheitsregeln **gut** auskennt. Je nach Alter ist mit starkem Leerlaufbrummen zu rechnen. Der einfachere und sicherere Weg ist es, einfach die Kaltgerätebuchse stillzulegen (Ausbauen und Öffnung Verschliessen) und ein kleines, fertiges Schaltnetzteil zu verwenden (z.B. [MeanWell LRS-50-24](https://www.amazon.de/dp/B06XWSYHR4) o.ä.), siehe hierzu den nächsten Schritt.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Projektor-19-1.jpg?resize=696%2C522&ssl=1)

*Das braune Kabel der Kaltgerätebuchse wird mit dem schwarze Kabel des Spannungswählers verbunden — entweder mit einer (isolierenden) Wago-Klemme, durch ein neues, direkt verbindendes Kabel, einen Schalter oder einen Sicherungshalter, der dem Noris leider fehlt. Elektrische Sicherheit beachten!*

Die verbliebenen Anschlussleitungen der Sekundärwicklungen gehen alle vom hinteren Ende des Trafos ab. Die Bezugsleitung ist bei allen mir bekannten Noris-Projektoren schwarz, sollte aber unbedingt ausgemessen werden. Üblich scheinen folgende Kabelbelegungen (jeweils gegen schwarz):

- Braun: 24 V (Leerlauf ca. 30 V): Motorstrom (nach Gleichrichtung und Siebung). Dieser Kreis ist ideal für die Controller-Platine!
- Gelb: 12 V, 10 A: Lampenstrom. Nutzbar, aber etwas geringe Spannung für schnelles Spulen, kann in der Regel stillgelegt werden. Nutzung als Versorgung für den Raspi ist denkbar, aber warum?)
- Blau: 8.5V: Reduzierter Lampenstrom für Slomo- oder Stillstandbetrieb
- Modelle mit direkter 18/24 Umschaltung (z.B. SMD) haben oft noch einen Kreis mit reduzierter Motorspannung für 18 B/s (keine einheitliche Farbe?).

## Einbau eines Schaltnetzteils

Möchte man den Projektortrafo lieber nicht benutzen, klemmt man ihn am besten komplett ab — alle Leitungen so kurz wie möglich abknipsen, auch am Spannungeswähler, der mit einem modernen Schlatnetzteil nicht mehr benötigt wird.

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil.jpg?resize=696%2C522&ssl=1)

*Das vorgeschlagene Meanwell-Schaltnetzteil findet bequem im Projektor Platz. Mit einer Schraube oder auch etwas Doppelklebeband lässt es sich am Pojektorboden fixieren.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-1.jpg?resize=696%2C522&ssl=1)

*Um es mit Strom zu versorgen, baut man die Kaltgerätebuchse aus und lötet sauber ein paar frische Kabel an. Der Schutzleiter (gelb-grün) sollte immer das längste Kabel sein, dmait es im Falle eines Falles als letztes abreisst.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-2.jpg?resize=696%2C522&ssl=1)

*Phase, Nulleiter und Schutzkontakt werden ans Netzteil geschraubt und die Kaltgerätebuchse wieder eingebaut. Die ca. 40 cm lange schwarz-rote Leitung versorgt später den Scan-Controller.*

## Anbringen der optischen Sensoren

Der Scan-Controller benötigt zwei Sensoren: Einen, der jede Umdrehung der Motorwelle erkennt, und einen, der das Filmende erkennt, um den Scanvorgang zu beenden. Der Scancontroller hat dafür zwei optische Sensoren an Bord, die sich flexibel einbauen lassen. Dazu bricht man die beiden Fingernagelgroßen Platinen vorsichtig an der Perforation ab.

#### Motorwellensensor

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-5.jpg?resize=696%2C522&ssl=1)

*Eine bewährte Montagemöglichkeit braucht eine M2-Schraube mit Mutter und einen ca. 13 mm langen M3 Abstandshalter. Ein paar einfache Schrauben funktionieren aber genauso gut.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-3.jpg?resize=696%2C522&ssl=1)

*In das Halteblech neben der Motorriemenscheibe wird mit einem 3 mm HSS-Bohrer ca. mittig ein Loch gebohrt.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-4.jpg?resize=696%2C522&ssl=1)

*Gelegentlich absetzen und/oder Schneidpaste verwenden, damit der Bohrer nicht überhitzt*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-6.jpg?resize=696%2C522&ssl=1)

*Der fertig montierte Sensor, dessen „Auge“ mit ca. 2-3 mm auf die Riemenscheibe blickt*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-7.jpg?resize=696%2C522&ssl=1)

*Auf die Riemenscheibe wird ein Stückchen schwarzes Isolierband o.ä. geklebt, an dem der Reflexsensor die vollbrachte Umdrehung der Motorwelle erkennt. Die Position für das schwarze Stück Klebeband sollte man so wählen, das der Greifer den Bildschritt gerade vollendet hat, und eine ggf. noch vorhandene Flügelblende sicher offen steht. Ggf. lässt sich die Position des Klebebandes später natürlich noch leicht ändern.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Schaltnetzteil-9.jpg?resize=696%2C522&ssl=1)

*Die optischen Sensoren haben jeweils drei Anschlüsse: Masse (Pin 1, markiert), den Ausgang (mitte) und schliesslich den Plus-Pol der Versorgungspannung. Die drei Leitungen lassen sich gut locker flechten und werden später ebenfalls an den Scan-Controller angeschlossen. *

#### Filmendesensor

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Filmende.jpg?resize=696%2C522&ssl=1)

*An den Filmende-Sensor bringt man zweckmässig von hinten ein Stück Pfostenfeldleiste („Male Header“) oder steife Kabel an, weil er am Noris rechtwinklig befestigt wird.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Filmende-1.jpg?resize=696%2C522&ssl=1)

*Den Sensor so positionieren, dass er bei eingelegtem Film ca. 1 mm Abstand zur ausgeschwenkten Einlaufkanalsperre hat.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Filmende-2.jpg?resize=696%2C522&ssl=1)

*Ohne eingelegten Film sieht der Sensor das kleine Stück aufgeklebte Papier dann nicht mehr und meldet das Filmende.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Filmende-3.jpg?resize=696%2C522&ssl=1)

*Ich habe eine Dupont-Buchsenleiste (dreipolig) mit etwas Epoxyknete am Gehäuse angebracht, so lässt sich der Sensor ggf tauschen und auch noch etwas positionieren. Hier ist aber jede Befestigungsmethode erlaubt. Natürlich kann man den Sensor auch durch eine Gabellichtschranke oder einen den Film seitlich tastenden Schalter ersetzen.*

## Durchbrüche

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Loch.jpg?resize=696%2C522&ssl=1)

*An der weiß markierten Stelle bohrt oder feilt man nun eine kleine Aussparung für die Sensorkabel.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Loch-1.jpg?resize=696%2C522&ssl=1)

*Das gleiche an der Unterseite mittig, nach vorne zeigend. Hier werden später die Kabel nach aussen geführt. (Im Bild fehlen noch die Motorkabel und die Stromversorgung für die Lichtquelle)*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-15.jpg?resize=696%2C522&ssl=1)

*Der gesamte Kabelstrang (hier jetzt mit Lampenkabel) wird mit einem oder mehreren Kabelbindern gebündelt und zugentlastet. Die Kabel dabei so verlegen, dass sie nicht in die bewegten Teile kommen.*

![Abbildung](https://i0.wp.com/www.filmkorn.org/wp-content/uploads/2024/02/Lampe-14.jpg?resize=696%2C522&ssl=1)

*Hier der fertig umgebaute Projektor mit wieder angebrachter Rückwand. *

Fertig!


### Referenzen
- [1] MeanWell LRS-50-24 - https://www.amazon.de/dp/B06XWSYHR4

**Nur, falls man die Platine selbst gefertigt hat**, müssen die Fuses des Atmega noch gesetzt und die Firmware des Controllers einmalig geflasht werden. Von filmkorn.org gefertigte Platinen **sind bereits konfiguriert und geflasht**. Daher kann dieser Schritt meist übersprungen werden. Leider ist das setzen der Fuses durch den Raspi zur Zeit noch nicht möglich, hier wird ein externer ICSP Programmer benötigt.

1. Als erstes wird der bereits „gepaarte“ Raspi stromlos gemacht und von allen seinen Kabeln befreit. Beim Auf- und Absetzen der Controllerplatine (selten nötig) sollten grundsätzlich alle Stromversorgungen vollständig abgeschaltet sein, denn der Raspi ist sehr empfindlich!
1. Ohne irgendetwas an die blaue Controller-Platine angeschlossen zu haben, werden alle vier Spindel-Potentiometer darauf mit einem Schlitzschraubenzieher ganz nach rechts gedreht (wie ein zu schliessender Wasserhahn). Diese Potis haben keinen harten mechanischen Anschlag, daher muss man solange drehen, bis ein leises Klicken zu hören ist. So sind Strom und Spannung maximal begrenzt und man macht sicher nichts kaputt. Anschliessend wird das „Current“ Poti wieder eine Umdrehung nach links gedreht, damit es nicht ganz geschlossen ist und wir später eine Spannung einstellen können (ohne Strom keine Spannung…)
1. Die beiden Rändelpotis „RunSpeed“ und „StepSpeed“ bringt man zweckmässig zunächst ca. in Mittelstellung.
1. Den Controller jetzt bis zum Anschlag auf den immer noch stromlosen Raspberry Pi stecken. Hierbei ist darauf zu achten, dass alle 40 Kontaktstifte des Raspi Ihre Buchse finden und man den Controller nicht versehentlich um eine Position versetzt aufsteckt. Ein Verkanten ist zu vermeiden, dann geht es auch nicht schwer. 🙂
1. Jetzt bekommt der Raspi Strom — weitere Kabel sind noch nicht nötig.Mindestens die grüne Power-LED des Controllers sollte nun aufleuchten.
1. Nun wird die Versorgungsspannung für Motor und LED an den „36V in“ Kontaktblock des Controllers angeschlossen und eingeschaltet. Nutzt man den Projektortrafo, muss der Projektor eingeschaltet werden. Die Versorgungsspannung kann bis zu 36V betragen und Gleich- oder Wechselstrom sein. Zweckmässig ist ein Verwenden der 24V-Wicklung des Projektortrafos. Da der Trafo in meinem Noris aber unglaublich laut brummte, habe ich ein kleines [Meanwell-Schaltnetzteil](https://www.amazon.de/dp/B06XWSYHR4/) verwendet (24V / 2.2A, 15€). Wichtig ist nur, dass es genug oder mehr Spannung für die verwendete LED liefert, und den Projektormotor zum Drehen bringt.
1. Als erstes wird die Spannung für den LED-Lüfter eingestellt, falls ein solcher verwendet werden soll. Hierzu wird ein Multimeter (Betriebsart V, DC) an + und – des „Fan“-Kontaktblocks angeschlossen. Durch Drücken der „Lampe“ Taste ganz links am Bedienfeld leuchtet eine kleine weiße LED auf, diese zeigt, dass das Projektorlicht jetzt eingeschaltet ist. Durch Drehen am „Fan Speed“ Spindel-Poti links auf der Platine stellen wir eine geeignete Lüfterspannung ein (bei mir zum Beispiel reichen 5V). Der Regelbereich liegt zwischen 3,8 V und 11,3 V.
1. Im nächsten Schritt stellen wir zunächst eine künstlich kleine Vorwärtsspannung für die Projektor-LED ein, damit wir danach den Kurzschlussstrom einstellen können, ohne die Messkabel zum Schmelzen zu bringen (Der LED-Treiber des Controllers schafft über 150W Ausgangsleistung!). Dazu wird das Multimeter nun an + und – des „LED“-Kontaktblocks angeschlossen. Bei leuchtender weißer LED wird jetzt das „Voltage“ Poti so lange nach links gedreht, bis sich ein Wert von 3-4 V eingestellt hat.
1. Nun wird der Maximalstrom der Konstantstromquelle eingestellt, er ist für die Lebensdauer der LED der wichtigste Wert. Den idealen Strom für Dauerbetrieb und besten CRI (Farbechtheitsindex) entnimmt man dem Datenblatt der LED. Bei meiner YUJILED sind es 400 mA. Das noch am „LED“-Kontaktblock angeschlossene Multimeter wird jetzt auf Strommessung (A, DC) umgestellt, idealerweise fängt man im höchsten Bereich an (oft 10A). Dazu muss man meist auch die Messkabel am Gerät in die dafür vorgesehene Buchse umstecken. Bei leuchtender weißer LED wird jetzt das „Current“ Poti so lange nach links gedreht, bis die gewünschte Strombegrenzung eingestellt ist (bei mir z.B. 400 mA).
1. Da das Projektorlicht sicherlich mehr eine Vorwärtsspannung von mehr als 3-4 V benötigt, wird jetzt erneut die **Spannung** am LED-Anschluss gemessen (V, DC — Messkabel ggf. wieder umstecken!) und mit dem „Voltage“ Poti auf mindestens die maximale Vorwärtsspannung der LED eingestellt, bei mir sind das 20 V. Eigentlich ist dieser Wert egal, man könnte das Poti auch ganz aufdrehen, da LEDs Konstantstrom bekommen müssen und sich die Vorwärtsspannung daher selber einstellt. Eine Einstellung auf die maximale Vorwärtsspannung nach Datenblatt ist aber ein zusätzlicher Schutz für die LED und kostet nichts extra.
1. Jetzt wird die Power-LED („Lamp“) und ggf. auch der Lüfter („Fan“) an die mit + und – gekennzeichneten Buchsen angeschlossen. Ein Drücken der „Lampe“ Taste am Controller sollte beide gemeinsam ein- und ausschalten. Jetzt ist ein guter Moment, um die Lampe mal eine halbe Stunde leuchten zu lassen und dabei die Temperatur zu messen — evtl. muss man die Lüftergeschwindigkeit am Kühlkörper noch etwas nachregeln. Lieber etwas mehr Luftstrom als eine zu heisse LED! Wer mag, kann den tatsächlich im Betrieb fliessenden Strom auch messen, in dem die LED nicht an + und -, sondern an den unbeschrifteten, mittleren Anschluss des Kontaktblocks und – angeschlossen wird. Hält man das Strom-messende Multimeter (A, DC) jetzt an das mittlere und das „+“ Lötauge vor dem Kontaktblock, hängt es in Reihe mit der LED und misst, welcher Strom tatsächlich durch sie fliesst. Dies kann etwas weniger als der eingestellte Maximalstrom sein, auf keinen Fall sollte es mehr sein.
1. Jetzt ist ein guter Zeitpunkt, die Spindelpotis für „Voltage“ und „Current“ mit einem Tropfen Lack oder Kleber zu sichern, so dass man sie nicht mehr versehentlich verdreht. Die LED wird es mit langem Leben danken.
1. Nun können auch die anderen Kontaktblöcke angeschlossen werden:
  - An „Motor“ gehen direkt die Kabel des Projektoreigenen DC-Motors. (Stimmt die Drehrichtung anschliessend nicht, die Kabel einfach tauschen)
  - An „End“ wird der Film-Ende-Sensor angeschlossen (Polung beachten)
  - An „Shaft“ wird der Motorwellensensor angeschlossen. (Auch hier: Polung beachten)

1. Nun ist ein guter Zeitpunkt, um die Position der beiden Sensoren zu optimieren. Der Filmende-Sensor muss so positioniert sein, dass bei eingelegtem Film (bzw ausgeschwenkter Sperre am EInfädelstück) die rote „No Film“ LED links auf dem Controller erlischt. Der Sensor an der Motorwelle soll die rote „Shaft“ LED aufleuchten lassen, sobald die Motorwelle über den Totpunkt des Greifers hinaus ist und der Sensor die schwarze Markierung sieht. Die genaue Halteposition der Motorwelle ist unkritisch (solange der Greiferschritt abgeschlossen wurde) — nur sollten keine Impulse „übersehen“ werden.
1. Sobald alles verkabelt und die Sensoren richtig platziert sind, kann man mit den fünf Transporttasten (ähnlich wie an einem Tonbandgerät) den Film im Projektor kontinuierlich oder Einzelbildweise hin- und herfahren und stoppen. Die Geschwindigkeit für Einzelschritt und Dauerlauf lassen sich getrennt an den beiden dafür vorgesehenen Potis einstellen, das ist zum Beispiel praktisch, wenn man mit dem Scanner seine Filme zurückspulen möchte.
1. Nach diesem kurzen Testbetrieb halten die Power-Taste oben links für zwei Sekunden gedrückt. Das fährt den Raspi sauber herunter und schaltet den Controller komplett ab; die LEDs erlöschen. Ein erneuter Druck auf die Taste fährt den Scanner wieder hoch. Bevor weitere Hardware an den Raspi angeschlossen oder abzegogen wird (Display, Camera, Festplatte, Ethernet…) sollte dieser aber immer unbedingt heruntergefahren und idealer ganz stromlos gemacht werden.
1. Das wars! Nach erfolgter Einstellung lässt sich das 5″ (oder auch 4.3″) Display (800×480 Pixel) mit Abstandshaltern als „Deckel“ auf dem Controller montieren. Das ist praktisch, kompakt und sieht gut aus:


### Referenzen
- [1] Meanwell-Schaltnetzteil - https://www.amazon.de/dp/B06XWSYHR4/
