### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_4: I-News-Pipeline

> * Datum: 30.10.2019
> * Sitzungsleitung: Damian
> * Protokoll: Marie

# Vorstellung Arbeitsergebnisse
## Scraping - Ahmad / Flip:
* Alle Seiten getestet, keine dynamischen Klassen → alle können gecrawlt werden, super!
* Sueddeutsche Politik und taz als erster Anlauf erfolgreich
* Artikel voererst gespeichert in Json File mit Artikel und Titel, noch nicht in DB gespeichert
* es werden nur neue Artikel gespeichert
* Es werden nur Links zur Sueddeutschen selbst verfolgt
* würde auch funktionieren für z.B. Kategorie Sport 
* Vereinbarung: erstmal keine Bilder scrapen, aber dafür Link zum original Artikel

> * Todos / offene Fragen:

* Was ist, wenn ein Artikel auf mehreren Seiten ist?
* Scraper auf Server laufen lassen, wie oft wird was gemacht?
* speichern in Db
* Struktur der Webseite verstehen → Crawler für gesamte Seite bauen 
* Wie vorgehen mit Duplikaten?
* Json entwerfen (Grundstruktur für alle Webseiten gleich)
* Was ist mit Artikel Sperre?
* Finden wir für alle Seite dieselben Metainformationen?
* Was machen wir mit Elementen wie Zwischenüberschriften?
* Vorschlag von Damian: gesamte html Seite speichern

## Uima - Laura / Marie:

* UimaFit HelloWorld funktioniert
* bietet Infrastruktur – Analysis Engines müssen selbst geschrieben werden

> * Todos / offene Fragen:

* Textkategorisierung implementieren
* Frage: benutzen wir Uima oder nicht?
* Programmteile in Python schreiben?

## Lucene / Elastic Search - Lisa / Damian:
* Lucene – Problem: Verteilen der indizierten Daten 
* Lösung: Elastic Search oder Solr nutzen, Lucene in Spark einbinden
* Elastic Search kann gut in Verbindung mit MongoDB verwendet werden
* dient dazu, dass wir schneller suchen können

# Schnittstellen / Programmstruktur
> * Idee: 
-> Scrapen mit Scrapy in Python
-> speichern als json 
-> Serialisierung 
-> Verarbeitung durch Uima 
-> dann speichern in DB
-> Such mit Elastic Search 

* Fazit: muss noch genauer erabeitet werden

# Aufgabenverteilung für nächste Woche:
* UIMA Textkategorisierung: Rosanna, Marie, Phillip, Laura
* Architektur / Struktur: Damian, Lisa
* Scraping: Flip, Ahmad (dazu gehört json erstellen, speichern in MDB)
* Server: Lisa, Damian
* Searchengine: Lisa, Damian

> * Soweit sinnvoll eigene Arbeitsschritte im Wiki dokumentieren

> * Sitzungsleitung nächste Woche: Rosanna
> * Protokoll nächste Woche: Phillip