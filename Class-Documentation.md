# IMPORTANT NEWS
- relative direction 6 = gibt eigenes Feld zurück bei getneighbour. Das heißt relative Richtung 6 immer = absolute Richtung 6, da Feld des Betrachters gemeint
- delete in Ship ruft auch im eigenen Team deleteShip auf
- deleteShip und addShip in Team bekommen kein Schiff mehr mit
- in changeMoral(-1) wenn Moral schon auf 1 ist wird moral NICHTmehr runtergesetzt (da dabei geloggt werden würde) sondern das Schiff stattdessen zerstört

# Class-Documentation

## Translator
- erhaelt als Argument einen InputStream, die der Aufrufer uebergibt (die taktikfiles, mit denen das Programm initialisiert wird). 
- gibt eine Liste mit den Commands zurück.
- Wirft bei falschen Taktikeingaben IllegalArgumentException.

### Enum: Register

- enthaelt eine Liste der vorhandenen Register

### Class: Checksemantics

- enthaelt nur Methoden, die die Gueltigkeit von Token ueberpruefen. 

### Class: Token

- erhalten vom Aufrufer einen String und zwei Ints, die die Position des Tokens im File angeben. (zeile/spalte)

### Enum: ShipType

### Enum: CellType

## Log
- enthält als Attribute 2 Logger, die bei Konstruktion übergeben werden (diese Logger sind der eigentliche Logger und unser GUI das LogWriter implementiert)
- in den Methoden wird lediglich auf beiden LogWritern die exakt selbe Methode aufgerufen. Der Log leitet die Aufgaben also lediglich an beide (oder auch mehr -> beliebig erweiterbar) Logger weiter. 

## Simulator
- Simulator-konstruktor erhält Dateien von Main.java 
- erstellt ArrayList [Anzahl der Teams] aus Teams mit Taktikfiles, Ausnahme: wenn eine Taktik erstellt er alle 26 Teams direkt mit dieser Taktik (SONDERFALL: Es muss irgendwo getestet werden nachdem die komplette Map gebaut wurde ob es in den Teams "Lücken" gibt. Das heißt dass wenn in Team d kein Team mehr ist auch Team e,f,g,... leer sein müssen.
- leitet relevante Daten an MapGenerator weiter, der wiederum die Map an den Simulator zurückgibt. Diese Map gibt per Getter sowohl firstShip-Zeiger als auch Krakenliste (als LinkedList) an den Simulator zurück (Krakenliste am besten nur einmalig, firstShip jeden Zug, da das erste Schiff ja gelöscht werden könnte!
- alle 20 Züge ziehen die Kraken vor den Schiffen

## MapGenerator
- wird von Simulator aufgerufen und konstruiert
- dient als Factory für Map indem es die Map leer erstellt und dann aus dem Map file ein Array aus Fields baut 
- Testet wenn alle Felder gesetzt ob jede Taktik auch ein Ship enthält, wenn nein Fehler werfen AUSSER es gab nur ein Taktikfile, dann wird kein Fehler geworfen
- zaehlt bei erstellen der Map bereits belegte IDs hoch
- gibt Array und beide FreeID-Werte anschließend mit setMapValues(Array,FreeID1,FreeID2) weiter, die in der Klasse Map das Field Array einfügt.
- Schiffe werden vor ihrem Field erstellt da setField auf Schiff nicht loggt und somit das Feld im Schiff ohne Probleme anschließend gesetzt werden kann. Das entgültige setzten des fields in Ship und Kraken erfolgt im Konstruktor des entsprechendes fields. Es ist also nicht notwendig nocheinmal seperate setField aufzurufen.
- Iteration der Schiffliste über einen currentship zeiger, der auf das zuletzt erstellte schiff zeigt. Das nächste Schiff wird in dessen Methode setNextShip(new ship(currentship, id, team, ...)) gesteckt.
- Am Ende wird als Nachfolger von currentShip null gesetzt, damit man sieht dass ein Zug vorbei ist wenn man bei null ankommt

## Team
- initialisiert mit Punktzahl = 0
- Namen müssen! aufsteigend von a angefangen sein
- add- + deleteShip fügt Schiffe zum Team hinzu (erhöhen counter um 1) oder löscht sie. Adden findet beim konstruieren der Map stück für stück statt. Wenn es mit dem Buchstaben noch kein Team gibt erstelle es, ansonsten füge das Schiff in das Team hinzu
- addLoot(-2) bei reperatur, daher muss vorher bei repair getestet werden ob Basis mindestens 2 Punkte hat!!!


## Map 
- erhält im Konstruktor ausschließlich den Zufallszahlengenerator sowie den LogWriter.
- In Methode setMapValues wird das fertige Array sowie die Liste der Kraken übergeben.
- Per setFirstShip wird nach dessen Erstellung das erste Schiff übergeben.
- verwaltet IDs von Objekten(+Kraken) und Schiffen
- giveNewID() gibt die aktuell freie ID zurück und erhöht das Attribut anschließend um 1
- getNeighbour erhält die *absolute* Direction und ein Feld, zurückgegeben wird das benachbarte Feld des übergebenen Feldes in der übergebenen Richtung
- enthält KrakenListe und firstShip das einmalig von Mapgenerator in der Klasse Map gesettet wird. Gibt diese Attribute mit den dazugehörigen Gettern jede Runde (oder nur einmal aus Laufzeitgründen an den Simulator hoch)

## Ship
- bekommt im Konstruktor NICHT sein Feld übergeben, sondern setzt dieses zuerst auf Null. Das Feld wird erst anschließend über SetField(field) gesetzt, da die instanz des Feldes erst nach erzeugen des Objektes entsteht.
- bei Erstellung wird getestet ob für den Buchstabe überhaupt eine Taktik vorliegt, wenn nein OutOfBoundsException fangen und Fehler werfen da zu wenig Taktiken
- loggt in SetCondition, SetMoral, ... die nur in ChangeCondition, ChangeMoral, ... aufgerufen werden die entsprechenden Register Änderungen wenn es sie durchführt. Wenn hier Condition unter 1 fällt rufen wir zusätzlich destroy() auf und das Schiff wird auf seinem eigenen Field entfernt und die Zerstörung geloggt. Die Entfernung aus der Schiffliste (wenn Condition <1) findet im Simulator vor jedem einzelnen step statt. ChangeMoral, ChangeCondition, ChangeXYZ,... arbeitet relativ das heißt es wird mit -1 aufgerufen wenn der Wert um 1 verringert werden soll.
- relativToAbsolut berechnet zu einer relativen (zur Blickrichtung des Schiffes angegebenen) Richtung die daraus resultierende absolute Richtung
- hat Methoden getSenseRegister(register:Register):int und setSenseRegister(register:Register, value:int):void die über Register[enum.ordinal] an die Werte kommen und sie verändern / getten können. Die erhaltenen Werte können dann mit ErgEnum.ordinal verglichen werden um zu wissen was das Ergebnis war.
- LastPositiveAction wird vor dem execute um 1 erhöht und nach der Aktion überprüft ob = 40, wenn =40 dann setzen wir wieder auf 0 und verringern Moral um 1
- LastPositiveAction wird bei einem (erfolgreichen!) Pickup oder einem Refresh oder dem erreichen / überfahren der eigenen Piratenbasis wieder auf 0 gesetzt
- bei ChangeMoral mit einer positiven zahl wird der lastPositiveActionCounter = 0 gesetzt 
- Getter und setter nur für nextShip
- Ship Konstruktor bekommt zusätzlich previousShip übergeben und setzt dieses Feld in sich UND setzt IN previousShip next auf THIS.
- ship.delete enthält die komplette delete funktionalität. Das heißt sie setzt previousShip.nextship= this.nextship um das aktuelle Schiff zu löschen
- Team.addLoot(-2) bei reperatur, daher muss vorher bei repair getestet werden ob Basis mindestens 2 Punkte hat!!!
- Act Methode erhöht vor dem execute Aufruf den PC um 1, wenn break = 0 wird in act executed ansonsten break -1 und nichts executen (kein pc verändern)
- Am Ende(!) von Act wird er überprüft ob lastPositiveActionCounter =40, dann wird er wieder auf 0 gesetzt und die Moral um 1 verringert.

## Field
- wird immer über Konstruktor einer seiner Unterklassen konstruiert und per super(x,y,z,...) werden ALLE Attribute von Field selbst im Konstruktor der Unterklasse gesetzt. In Base wird zusätzlich das Team im Attribut gespeichert
Im Konstruktor wird, falls ein Ship bzw. ein Kraken übergeben wird, im Kraken bzw. Ship das field auf das soeben Konstruierte field gesetzt. Dies muss also nicht seperat in createMap erfolgen.
- Änderungen in einem Field werden in den entsprechenden Settern geloggt. MoveXYZ stellt dabei eine Bewegung einer Krake oder eines Schiffes da. Die Methode setzt automatisch das Field in der Krake bzw. dem Schiff auf das neue übergebene Feld und setzt Kraken bzw. Ship im alten Feld auf Null und in dem neuen Feld auf this (das Schiff/die Krake) WICHTIG: Die Fallunterscheidungen von Move (also ob man auf Land, Wasser, Base, Schiff, ... trifft findet IMMER in execute des Commands aus, hier wird also lediglich die Bewegung ausgeführt und geloggt. Was passiert wird vorher in execute festgelegt). Trotzdem werfen wir in der Überschreibung von den Settern an stellen an denen dieser Setter eigentlich nicht aufgerufen werden könnte Fehler aus Debug-Gründen. WICHTIG BEI SETTERN: bei setzen auf null wird NICHT geloggt (die Zerstörung würde in destroy schon geloggt werden und wenn es sich um eine Bewegung handelt wird das Loggen im Setter des neuen Feldes aufgerufen)
- Übernimmt in PlaceBuoy und exchangeTreasure auch das ggf. erstellen einer neuen Buoy/Treasure und das dazugehörige loggen. Auch die damit verbundenen Fallunterscheidungen (also ob zB Buoy schon gesetzt ist findet hier statt). Bei erstellen einer neuen Treasure oder einer neuen Buoy werden die entsprechenenden IDs an deren Konstruktoren weitergegeben und in Map wird wie gehabt die nächst-freie-ID hochgesetzt
- Das "Löschen" von Schätzen und Buoys findet ebenfalls in Field statt (den entsprechenden exchangeTressure / deleteBuoy Methoden)
- Die Überprüfung ob die Boje schon gesetzt wurde findet in placeBuoy statt
- getFieldType Methode gibt Inseltyp als Enum aus, damit über ein Switch(field.getFieldType()) in execute die verschiedenen Fälle für die Inseltypen "ausgesucht" werden können


## Island, Base, Water, ...
- überschreiben getFieldType() methode
- überschreiben SetterMethoden aus Debug-Gründen damit an "falschen" Stellen an denen dieser Setter nie aufgerufen werden dürfte Fehler geworfen werden
- Base überschreibt exchangeTressure damit an dieser Stelle keine neuen Treasures erzeugt werden sondern stattdessen dem entsprechenden Team Punkte gutgeschrieben werden

## Buoy
- loggt NICHTS
- prüft NICHT ob Buoy schon da ist, setzt lediglich Team und Type in Attributen und ruft super mit der übergebenen ID auf um diese in entity zu setzen

## Treasure
- loggt NICHTS
- setzt lediglich seinen Wert und ruft super mit der übergebenen ID auf um diese in entity zu setzen
- über setValue(x:int) wird der Wert der Kiste verändert
- "zerstören" von Treasures findet in in Field statt

## Kraken
- bekommt im Konstruktor NICHT sein Feld übergeben, sondern setzt dieses zuerst auf Null. Das Feld wird erst anschließend über SetField(field) gesetzt, da die instanz des Feldes erst nach erzeugen des Objektes entsteht.
- in move() wird zufällig eine Bewegung in ein benachbartes Feld ausgewürfelt und auf dem Feld das entsprechende moveKraken auf das neue Feld aufgerufen (das Loggen findet daher NICHT in Krake statt)

## Command
- enthalten alle möglichen Taktik-Befehle in Form von einzelnen Unterklassen mit entsprechenden Attributen des Befehls
- führen ALLE überprüfungen durch, sämtliche funktionalität findet also in den execute Methoden statt. Es werden hier also nur moveShip, exchangeTressure, ... - Methoden von Field aufgerufen die wiederum Setter in Field verwenden die das loggen übernehmen. Execute überprüft also alle relavanten Zustände für eine Handlung und entscheidet was genau passiert und ruft die entsprechenden Befehle/Setter auf die das Ändern und Loggen der Werte übernehmen. Das schon vorhanden seins einer Treasure / Buoy muss hier NICHT überprüft werden, da diese Überprüfung schon in exchangeTreasure / placeBuoy stattfindet. Gleiches gilt für deleteBuoy

## Comparison
- stellen einen einzelnen Vergleich zwischen Register mit Register oder Register mit absoluten Wert dar ODER einen einzelnen Bool Wert (dann ggf. mit Verneinung) (sofern die Typung korrekt ist)
- bei absoluten Werten enthalten die Comparisons ebenfalls diesen absoluten Wert in const/type : ShipType (also enemy, friend) oder int
- regLeft, regRight beschreiben die beiden Operanden sollten diese beide ein Register sein
- eval Methode returnt die Auswertung (true oder false) des Vergleiches
