# Protokoll_11: I-News-Pipeline

> * Datum: 18.12.2019
> * Sitzungsleitung: Laura
> * Protokoll: Rosanna

Scraping: 

- Flip hat Idee für Logging, muss noch umgesetzt werden
- Ahmads Scraper muss noch angepasst werden
- Scraping startet momentan einmal täglich, immer 00:01h -> Uima sollte dann in etwa eine Stunde später starten; ist jetzt auf 01:00h gesetzt
- Scraping-Time später noch anpassen an Analyseergebnisse (unterschiedliches Aufkommen von News je nach Tageszeit). Evtl. insgesamt später kürzere Scraping-Intervalle (bisher jeweils alle 24h)
- die Keywords fallen je nach Medium unterschiedlich detalliert aus: Bei SZ werden hier nur Departments vermerkt, taz geht mehr ins Detail mit spezifischeren Kategorien.
- TODO Flip: Medium als solches aus keywords herausnehmen, da redundant und nicht aussagekräftig

- Backend holt die Daten am besten aus der Uima-gefilterten DB

- Frage an alle: Wer benötigt welche Daten? Kann die DB noch bereinigt werden, falls bestimmte Kategorien gar nicht verwendet werden sollten. Bsp: crawl_time, long o. short urls..

- Vorschlag von Lisa: Kürzel zur Identifikation einführen. Z.B: "sz" statt "sueddeutsche.de". Hierzu Abstimmung zwischen Scrapern und Frontend nötig

- Was soll im Frontend stehen? 

Frontend: 
- Lisa hat Endpunkte mit Philipp festgelegt. OpenAPI-Definition zur Darstellung der Endpunkte (?). Filter bisher: Offset & Count & query/Volltextsuche & medium/department & autoren. Volltextsuche, Autorensuche, Zeitungssuche. Das Filtern nach IDs funktioniert bereits vollständig

- TODO: JSON mit dem erstellen, was Frontend benötigt

- TODO: Artikel nach publish-Time sortieren


Backend: 
- API-Doku
- TODO: Routen implementieren


UIMA: 

- TODO: Umbenennung in CamelCase
- läuft jetzt auf Server mit systemd. mit sbt run (ohne jar)
- Tf-Idf-Komponente in Entwicklung (TODO). Implementierung mit dkpro-Modul war fehlerhaft
- Problematik: Tf-Idf bezieht sich auch immer auf Gesamtmenge. Wie mit dynamischer News-Menge umgehen? Auf aktuellste Collection von einem Tag beschränken; z.B. im Vergleich zum gesamten Vormonat
- TODO: keywords generieren und auffüllen.
- Vorschlag: mit tfIdf z.B. die 10 relevantesten Begriffe holen als Kategorien (und als Ersatz für Topic Modeling). Anzahl der Tags in Abhängigkeit von Länge der Artikel. Im nächsten Schritt evtl. die n relevantesten Sätze als Zusammenfassung holen. -> TODO

- Was passiert mit den Tags? Wie sollen sie im Frontend dargestellt werden?
-> tagesaktuelle Tags anzeigen, auf die man klicken kann (auf Hauptseite) & pro Artikel Tags, auch anklickbar; führt dann zu weiteren Artikeln, die mit dem gleichen Tag gekennzeichnet sind
-> Departments darstellen. Aus keywords holen
-> taz-Departments auf unsere konventionellen Ressorts mappen. Z.B. "Regional" für "Görli", "Bayern"

-> UIMA TODO: im JSON 2 neue Spalten - eine für Departments, andere für keywords. Abfrage, zu welchem Department keyword gehört

ElasticSearch: 
- Index bereinigt
- Volltextsuche

- zeitliche Darstellung mit publish_time; falls publish_time null: dann crawl_time (für Analyse/ Visualisierung)


Kommunikation über die Weihnachtsferien: alle sind die meiste Zeit erreichbar

nächstes Treffen:
- Sitzungsleitung: Marie
- Protokoll: Flip















