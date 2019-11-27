### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_8: I-News-Pipeline

> * Datum: 27.11.2019
> * Sitzungsleitung: Flip
> * Protokoll: Lisa

# Vorstellung Arbeitsergebnisse
## Scraping:

__Ergebnisse__
* Beide Scraper wurden refactored und vereinheitlicht
* Duplikate werden gefiltert
* Ausführliches Readme ist erstellt
* Crawler laufen auf dem news-Server und können periodisch über einen cron-Job gestartet werden
* Testweise wurden ca. 10000 Artikel gescraped und in die gemeinsame MongoDB gepeichert (Collection: scraped_articles)

__Datenstrukturänderungen__
* Authors werden jetzt als Liste gespeichert, da mehrere Author*innen möglich sind
* Description und Intro wurden getrennt
  * Description = Teaser auf Übersichtsseite
  * Intro = Einleitung im Artikel
* Bei der SZ besteht die Description teilweise aus Bullet Points. Wenn dies der Fall ist, werden sie zu einem Text zusammengefügt

__Nächste Schritte__ 
- Scraper für Zeit Online schreiben und auf GitHub zum bestehenden Projekt hinzufügen (Ahmad)
- Überprüfung der gescrapten Artikel
- Überprüfung, ob Filterung der Duplikate funktioniert
## Uima:

__Ergebnisse__
* Berechnung von Lesezeit funktioniert
* Auslesen von Daten aus der MongoDB mit Testdaten funktioniert

__Planung__
* Hinzufügen der Daten zu JSON-Output
  * Lemmatisierter Text
  * Lesezeit
  * Description wird mitgeführt
* Anhand des Crawldatums wird bestimmt, welche Artikel aus Rohdaten-MongoDB mit UIMA bearbeitet werden

__Nächste Schritte__ 
* Priorität: Infrastruktur aufbauen
* LDL-Algorithmus zur Textanalyse auf Basis der bisherigen Vorbereitung (Lemmatisierung, Filtern von Stopwörtern)
* DKPro: Topic-Modelling zur Ausführung des Algorithmus

## Elasticsearch:

__Ergebnisse__
* Kibana installiert
* Wiki für Elasticsearch-Konfiguration erstellt (wird in Protokoll-Wiki abgelegt)

__Nächste Schritte__ 
* Skript für Daemon in GitHub ablegen
* Verbindung zu MongoDB und Erstellen des Index

## Backend:

__Ergebnisse__
* Code für Web-Service in GitHub abgelegt
* Erster Entwurf für Routen in Readme

__Planung__
* Backend und Frontend getrennt laufen lassen
* Backend sendet Suche zur Vorverarbeitung an UIMA und schickt dieses Ergebnis dann als Request zur Elasticsearch

__Nächste Schritte__ 
* Backend auf Server installieren (Phillip / Damian)

## Frontend:

__Nächste Schritte__ 
* Artikel-Volltextansicht implementieren
* Pagination implementieren

# Aufgaben bis nächste Woche

- Phillip: Web-Service auf Server installieren
- Flip, Lisa: Scrapy prüfen / verbessern
- Marie, Laura: UIMA weiter implementieren
- Ahmad: Scraper für Zeit Online schreiben, Frontend
- Lisa: Frontend (Pagination /Volltextansicht)
- Damian: Verbindung der Elasticsearch mit MongoDB

