* Datum 8.1.2020
* Sitzungsleitung: Marie
* Protokoll: Flip

TOPS

1. Scraping
2. UIMA
3. Backend
4. Frontend
5. ElasticSearch
6. Präsentation
7. Features to do  
8. Abschlussveranstaltung


## 1. Scraping:

taz- und sz-spider geändert, dass nicht mehr newssite in keywords gespeichert wird. Muss jetzt auch in bereits gescrapeten Daten verändert werden oder db neu gescraped -> wir verändern die Daten

Damian 
- schmeisst die newssites aus den keywords per MongoDB ("Süddeutsche Zeitung", "tageszeitung", "taz")
- ändert news-site von "sueddeutsche.de" => "sz", "taz.de" => "taz"

heise-spider ist noch nicht einsatzfähig wegen verschiedener paywalls (ct, heise plus)

Unterstrich wird von UIMA in processed_articles zu CamelCase verändert, beim Scrapen bleibt Unterstrich.


## 2. UIMA:

Model wird erst nach UIMA Durchlauf erstellt, nicht währenddessen.
Deswegen hat Marie zwei Pipelines erstellt: 
1. Model schreiben: IDF-Model (aufgrund aktueller Daten + voriger Models)
2. Tasks: Lemmas berechnen, most relevant Lemmas, reading time

Departments werden gemapped wie in dem von Laura geschickten JSON
UIMA-most relevant werden extra gespeichert und nicht zu den gescrapeten Keywords hinzugefügt 


## 3. Backend:

Anbindung an Elatic-Search ausgetauscht, jetzt mit Elastic4S
Kann sich jetzt alle Artikel, einzelne Artikel rausholen, theoretisch auch per author usw.
alle Routen erreichbar

offen: 
- Suchen bei Artikeln
- Suchparameter bei authors
- Gesamtanzahl der gefundenen Artikel zu Query

Philipp braucht Schema, um auf processed-data zuzugreifen statt auf scraped data



## 4. Frontend:

Routing eingefügt, manche Endpunkte funktionieren noch nicht. 
NginX läuft, wenn Backend offen ist 

Müsste Security-mäßig verbessert werden
Wir verändern es zumindest so, dass Frontend nur über htw-VPN erreichbar ist.

Braucht: Keywords über Zeit


## 5. ElasticSearch:

Problem: doppelte + dreifache Indizierung
in Mongo-DB sind alle noch ok, Connector scheint Probleme zu machen

Lisa fragt auf Arbeit nach
Damian probiert weiter am Plugin bzw schreibt es sonst selbst.

Gerne alle Dateien (mit anonymisierten Passwörtern) in Github


## 6. Präsentation

Freitag 31.1. Präsentation
20 min Präsentation (Was haben wir gemacht, Struktur, kritische Betrachtung)
10 min  Systemdemo
10 min Fragen
5 min Auf+Abbau

- nicht alle müssen reden.
- eventuell anhand von use-case vorstellen

- alle Abteilungen (Scraping, UIMA, ...) schreiben schon Stichpunkte zu ihrem Teil, Struktur


## 7. Features to do  

Noch 2 Wochen Zeit für letzte Features, dann nur noch Präsentationsvorbereitung
- UIMA-Integration Backend (je nachdem wie weit wir kommen
- Analytics (dafür muss Elastic-Search funktionieren, Vorüberlegungen bis nächster Woche) 


## 8. Abschlussveranstaltung

Sobald wir Doku fertig haben - im Zweifelsfall auch erst im April.


### nächste Sitzung

* Sitzungsleitung: Lisa 
* Protokoll: Laura