# Protokoll_10: I-News-Pipeline

* Datum: 11.12.2019
* Sitzungsleitung: Rosanna
* Protokoll: Philipp
* Teilnehmer: Ahmad, Damian, Flip, Herr Gärtner, Marie, Philipp, Rosanna

## Vorstellung Arbeitsergebnisse

### Scraping - Ahmad, Flip

* **Reset der gescrapten Article am Sonntag 8.12.**
* 2 neue Webseiten (noch nicht in der MongoDB)
  * heise.de (bereits ins git-repo gepusht)
    * hat auch Artikel von anderen Seiten
    * momentan werden nur die von heise geschriebenen Artikel gecrawlt
  * golem.de (noch in Arbeit &rarr; Ahmad)
* zeit.de erlaubt kein Scraping (Firewall)
* erstmal **STOPP** (keine neuen Webseiten)
* dpa-Meldungen sind zum Teil doppelt auf mehreren Seiten vorhanden
* Logging funktioniert (Datei momentan viel zu groß)
* Lösung: Logs in DB speichern
* Vorschlag Flip: Alert wenn großer Fehler auftritt
* Vorschlag Damian: Durchsuchen der Logs mit grep, versenden einer E-Mail / Pushnachricht / ? bei zu vielen Fehlern
* Scrapy schreibt alles in die Logs (das muss begrenzt werden)

### UIMA - Laura, Marie, Rosanna

* 150 fertig verarbeitete Artikel in Marie’s DB
* Neue ID eingearbeitet
* Problem: kein `jar` file bauen möglich 
* Types von DKPro werden beim build nicht mehr gefunden weil sie den selben Dateinamen haben
* maven-shade-plugin → Überdecken von dependencies → Umbenennung von files
* **oder** sbt-assembly
* (maven-shade-plugin) mit merge strategy werden types beim ausführen des jars nicht gefunden
* (sbt-assembly) Bauen funktioniert nicht, assembly strat egy noch nicht vorhanden

#### Umwege
1. Dependencies als jar hinzufügen, nicht alles in eine jar packen (`CLASSPATH`)
&rarr; Optionen für java Befehl anschauen
2. sbt auf Server installieren und mit `sbt run` starten

### Elastic Search - Damian

* logstash installiert
* Connector funktioniert jetzt (kein selbst geschriebener)
* funktioniert, erstellt Schema von selbst, wenig Konfigurationsaufwand
* Uima Daten noch nicht indiziert &rarr; TODO (Schema noch nicht final)

### Frontend - Lisa, Philipp
* Philipp: 
  * react-vis ausprobiert → React Library zur Erstellung von Grafiken und Diagrammen
  * für Analytics
  * Einfach zu benutzen, Demo-Graphen im Frontend Projekt erstellt (Branch: feature_analytics)
* Momentan wird im Frontend nur eine Seite benutzt
&rarr; in Unterseiten aufteilen (eine Seite für Artikelliste, einzelne Artikel, Analytics, ...)

## Aufgaben

* Ahmad &rarr; Scraper für heise und golem fertigstellen
* Damian &rarr; löscht verwaiste MongoDB auf news-Server, das was bei Elastic Search reingeschrieben wird cleaner gestalten (momentan noch timestamp, bson-Objekt)
* Damian & Philipp &rarr; API + ElasticSearch
* Flip &rarr; logstash für logfiles, oder per grep parsen
* Lisa & Philipp &rarr; Routen für Frontend
* UIMA &rarr; weiter probieren

## Nächste Woche

* Protokoll: Rosanna