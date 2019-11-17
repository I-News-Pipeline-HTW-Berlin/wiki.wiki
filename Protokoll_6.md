### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_6: I-News-Pipeline

> * Datum: 13.11.2019
> * Sitzungsleitung: Laura
> * Protokoll: Marie

# Vorstellung Arbeitsergebnisse
## Scraping:

- Scraper wurde verbessert
- Weiterhin Problem gesamten Artikel zu bekommen
- TODO: 
* Scrapy auf Server aufsetzen! → Lisa und Rosanna helfen
* Git Repo mit Code anlegen
* Jsons in die DB schreiben

## Frontend:

- läuft auf Server (bzw. hat funktioniert)
- Code in GitHub
- später nochmal besprechen

## Architektur:

- Solr hat doch keinen Uima support
- Plan: Scraper schreibt in DB, Uima holt aus DB und schreibt wieder in DB
- Wir nutzen Elastic Search
- TODO: Rest Schnittstelle und Elastic Search, macht Damian, mit Lisa, eventuell Phillip und Marie
- TODO: Neues Bild (Damian)

## Uima:

- dkpro wird genutzt
- Json Parser funktioniert
- deutsche Models funktionieren jetzt
- Was wollen wir machen?
1. Geschätzte Lesezeit
2. Wichtigste Sätze
3. Tags (Topic Modelling / Labeling) 
4. Wichtige Themen pro Zeitraum
- TODO: Schnittstelle zur DB
- TODO: Recherche (Laura, Rosanna)
- TODO: Infos zu Elastic Search einholen (Was genau macht es?) / Abgrenzung zu Uima

# Weiteres Vorgehen:

## Suchanfragen: Volltextsuche oder Lemmatisierte Suche?

## Restapi:

- zur Vorverarbeitung der Suchanfragen (wahrscheinlich)
- welches Framework? Akka vs scalatra vs Play
- Phillips Favorit ist akka eventuell in Verbindung mit Elastic Search (erstmal angucken)
- Vorschlag von Damian: Tomcat, Servlets, wegen JVM

## Doku:

- ReadME erstellen / erweitern
- mehr Doku im Wiki

## Abschlusstermin (Vortrag) : 31.1.2019

# Aufgaben bis nächste Woche

- Phillip: Rest, Elastic Search
- Flip, Lisa: Scrapy Server, Scrapy / Mongo DB
- Rosanna, Laura: Recherche zu Uima
- Laura: PoS Tagging
- Damian: Elastic Search installieren, Recherche, Architektur überarbeiten, Sevlets / Tomcat
- Marie: geschätze Lesezeit, eventuell DB-Schnittstelle Uima, Elastic Search Recherche, JSON-Writer

