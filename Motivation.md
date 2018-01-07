# Über template72

Was ist template72? Mit welchen Zielen wurde es entwickelt?

## Wofür ist template72 gedacht?

template72 ist eine **Template Engine** und erfordert mindestens **Java 8**.

Templates dienen der **Trennung von Logik und Layout**. HTML wird nicht durch Java-Klassen erzeugt, sondern ist in Template-Dateien enthalten. Diese enthalten Steuerbefehle mit denen die Template Engine die Daten eintragen kann.

Wenn auch häufigster Einsatzzweck ist die Template Engine aber **nicht nur für HTML** Erzeugung gedacht. Sie eignet sich auch für Code-Generatoren und durch die mögliche Syntaxänderung selbst als Vorlage für die Generierung von Template-Dateien.

**Full stack developer:** template72 wird von einem Java Developer verwendet, der auch gleichzeitig das HTML gestaltet. Die HTML Bearbeitung erfolgt mit einem Texteditor.

### Wofür ist template72 nicht gedacht?

* **Trennung von Developer und Designer.** Das HTML soll von einem Nicht-Entwickler bearbeitet werden und dazu soll ein spezieller HTML-Editor verwendet werden. Hier eignet sich eher Thymeleaf (oder Wicket), da damit Templates HTML-konform bleiben. Generell sind die hochgezüchteten Template Engines besser für den Fall bei dem man für eine unveränderliche Datenbasis viele Templates schreiben muss. template72 ist für den Fall, dass unter einer URL eine HTML-Datei geliefert werden soll.
* **Streaming.** Template-Input ist ein String oder eine Datei aus dem JAR (sog. Resource file). Render-Output ist ein String. Riesige Datenmengen oder Streaming sind derzeit nicht vorgesehen.
* **Denkbar höchstmögliche Geschwindigkeit.** Dadurch dass template72 einfach ist, ist es recht schnell und bleibt vom Sourcecode her trotzdem verständlich. Es hat bspw. keine Near-zero-copy-Optimierung wie Rocker. Die Erzeugung von normal großen Dateien dauert unter 30ms. Velocity hatte im Eclipse-Debug-Modus 6 Sekunden benötigt, was schon sehr störend war. Die javaseitige Velocity Benutzung war nicht gerade intuitiv.
* **Template Engine im Browser.** In der clientseitigen Angular Programmierung kann man besser Handlebars verwenden.
* **Rapid Prototyping.** Für diesen Anwendungsfall ist vermutlich Reflection von Vorteil.

## Motivation

template72 wurde durch die [Water Template Engine](https://github.com/tiagobento/watertemplate-engine) inspiriert. Dabei soll es aber leichter einsetzbar sein. Bei Water muss man leider von der Template Klasse ableiten, was den Umstieg erschwert. Außerdem brauchte ich include Befehle, um Doppelungen zu vermeiden. template72 ist kein Water Fork, sondern eine komplette Neuentwicklung mit eigenen Zielen. Der Syntax wurde dabei durch Mustache/Handlebars inspiriert. Alle Platzhalter und Befehle werden mit zwei geschweiften Klammern umschlossen: {{name}}

Aus Unzufriedenheit mit Velocity, Thymeleaf und Water habe ich diese neue Java Template Engine entwickelt. Ich hatte keine Lust mehr mir weitere Template Engines (z.B. Freemarker, Twig-Varianten) anschauen zu müssen und fand auch keinen wirklich brauchbaren Vergleich der vorhandenen Template Engines. Ich werde meine Velocity und Thymeleaf Templates auf template72 umstellen.

Die 72 ist übrigens mein Geburtsjahr(-1900). Ein treffender und schlichter Name. :-)

## Was ist ein Template?

Ein Template bestimmt das Layout und kümmert sich um die HTML Technik.

Ein Template kennt Platzhalter, Wiederholungen und bedingte Ausgaben.

### Was ein Template aber nicht enthalten sollte

* Formatierungen
* Berechnungen
* Logik (z.B. year >= 2000)
* Funktionsaufrufe
* irgendwelche Magie

### Keine Reflection

Außerdem soll keine Reflection verwendet werden. Denn so erzielt man Refactoring-Sicherheit und eine höhere Geschwindigkeit. Die Lesbarkeit der Templates wird auch erhöht, da es keine komplexen Formeln mehr enthält.

### Typsicherheit

Java ist typsicher und so sollten auch Templates typsicher sein. Templates kennen nur diese vier Datentypen:

* String,
* boolean,
* List,
* Map.

Wobei es nur einen Map Typen gibt, der o.g. Datentypen als Schlüssel-Wert-Paare enthält. Es gibt auch nur einen List Typ, der Map Objekte enthält. Der String Typ wird für die Ausgabe von Textinhalten verwendet. Der Typ boolean kann dafür nicht verwendet werden und dient nur der bedingten Ausgabeerzeugung.

Formatierungen, Berechnungen und Logik müssen im Java Code abgehandelt werden. Denn da gehören sie auch hin!
