### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_3: I-News-Pipeline

> *  Datum: 23.10.2019
> *  TeilnehmerInnen: Damian, Philipp, Ahmed
> *  Zu spät: alle anderen
> *  Nicht da: Rosanna

## Ankündigungen
* Server ist da

## Aufgaben bis nächste Woche
    Ahmad: Protokolle bei github einstellen → WIKI
    Ahmad: Für festgelegte Seiten herausfinden ob diese immer gleiche Klassennamen vergeben
    Gärtner: Mongo-DB klären → Antwort bei Slack
    Damian, Lisa: Lucene → Elastic Search (?)
    Marie, Laura: Schlagwortclustering mit UIMA
    Ahmad, Flip: Scrapy
    bestimmen was ist Relevanz (Begriffsdefinition) → Wie oft wurde etwas geklickt oder wie relevant ist es in Verbindung mit dem Suchbegriff?
    Scrapy Tutorial anschauen 

## Use-Cases
1. nach Begriffen suchen (Schlagwortsuche) → auch mit Synonymen des Suchbegriffs
1. Default: z.B. die letzten 10 aktuellen Artikeln
1. Anzahl an Begriffen pro Text
1. Filterung nach Metadaten (Datum [letzte Woche/Monat/...], Website/Quelle, AutorIn), verwandten Begriffen, eventuell Filterung mit Blacklist (welche Begriffe sollen nicht enthalten sein)
1. Filterung nach Kategorie (vorgegebene, z.B. Sport/Politik/Kultur und dynamische, z.B. Brexit, Demonstrationen Hongkong)
1. Suche 
1. Analytics (z.B. wie oft wurde welcher Begriff im Verlauf der Zeit gesucht)
1. Schlagwortcluster
1. zeitlicher Verlauf
1. Duplikate erkennen/filtern
1. grafische Darstellung (z.B. für Kategorien/Tags/...)
1. Sortierung (nach Datum, Relevanz, Quelle)
1. eventuell Artikel exportieren (→ Druckerbutton)

## Welche Seiten werden gecrawlt?
* Festlegung Sprache der gecrawlten Seiten (deutsch)
* taz
* zeit
* süddeutsche
* heise
* golem
* t3n
* faz
* spiegel
* bbc deutsch
* chip


## Misc
- eventuell Filterung vor Speichern der Daten in DB, oder eine DB mit Rohdaten, eine mit bearbeiteten (Entscheidung: keine Beschränkung auf ein Themengebiet)

## Nächste Woche
- Priorisierung der Use-Cases

