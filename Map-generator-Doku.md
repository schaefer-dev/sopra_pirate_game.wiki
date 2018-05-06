# MapGenerator 


Es sind momentan 3 Möglichkeiten der Kartengenerierung möglich:

### Zufällige Kartengenerierung: ###

+ Es muss als erstes das Wort *generate* übergeben werden, danach die Parameter x-Koordinate, y-Koordinate, Anzahl der Inseln, Größe der Inseln(Wert zwischen 1(sehr groß) und 10(sehr klein)), Anzahl der Flotten und Zahl der Schiffe pro Flotte.

+ Beispielaufruf: 'generate 199 199 40 5 5 8'

### Einlesen einer Bilddatei als Karte: ###

+ Es muss als erstes das Wort *transform* übergeben werden, danach den Namen der Bilddatei, Skalierung, Anzahl der Flotten und Zahl der Schiffe pro Flotte.

+ Bei der Skalierung wird der Wert eingetragen, den die x-Koordinate haben soll, wobei die y-Koordinate automatisch angepasst wird. Ein 2000x1000px Bild wird bei bei einem Skalierungswert von 200 zu einem 200x100px Bild.

+ Beispielaufruf: 'transform map.png 199 5 8'

### Einlesen eines Kartenausschnittes mittels *Google Maps Static*: ###

+ Es muss als erstes das Wort *url* übergeben werden, danach die Bilddatei, in die die Karte geladen werden soll, dann die Skalierung, Anzahl der Flotten, Zahl der Schiffe pro Flotte und als letztes den Ort, der angezeigt werden soll(in beliebiger Sprache)

+ Skalierung: *siehe oben*

+ Beispielaufruf: 'url map.png 199 5 8 newzealand'

### Einschränkungen: ###

+ x-, y-Koordinate und Skalierung müssen zwischen 2 und 199 liegen
+ Anzahl der Flotten darf höchstens 26 sein
+ Größe der Inseln muss zwischen 1 und 10 sein, aber am besten einfach 5
