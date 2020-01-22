* Datum 15.1.2020
* Sitzungsleitung: Lisa
* Protokoll: Laura

TOPS

1. Scraping
2. UIMA
3. ElasticSearch
4. Backend
5. FrontEnd
6. Analytics
7. Präsentation


## 1. Scraping:

* heise-Scraper läuft, wird mehrere tausend Artikel scrapen
* ES-Properties müssen noch ersetzt werden --> Damian & Flip
* Aus Keywords müssen heise und co herausgefiltert werden (departments von heise in keywords)
  * Mapping in Uima hinzufügen (s.u.)
* Logging Infos/ Warnungen eingebaut
  * Warnungen über Zeitverlauf sollten einsehbar sein (v.a. für Hinweis, ob Website umgebaut wurde bei Sueddeutsche etc.)
* Flip versucht Kibana-Visualisierung


## 2. UIMA:

* Lemmas nun schöner
  * weitere Satzzeichen entfernt
  * neue Tagger für Named Entities (3 für deutsche insgesamt; einer funktionierte sehr gut
    * händisch gelöst, Vor- und Nachnamen zusammengefügt
* aktuelles Problem: Laufen auf Server auf großer DB
  * Problem mit Firewall gelöst
  * weiterhin Problem:
    * hoher Speicherverbrauch vermutlich (~ 15.000 Artikel)
    * Verbindung zum Server wurde beim Laufen jedes Mal unterbrochen
      * Start mit sbt run; über ssh Verbindung (diese wird scheinbar abgebrochen)
    * Problem: Port auf Server geschlossen?
    * Idee: Output in File pipen?
    * Momentan nach 2-3Stunden Abbruch 
    * mit 1.000 lief es gut
      * Idee: batch_size mit 1.000, diese nacheinander durchjagen
      * Arbeitsspeicher der JVM auf 6GB hochsetzen?
    * Screen installieren (Vorschlag Damian) oder Tmax
      * mehrere Terminals gleichzeitig geöffnet
      * session detachen → wird im Hintergrund ausgeführt


* noch offen:
  * auf Server zum Laufen kriegen (siehe oben)
  * Named Entities: 
    * bisher nur Personen verwendet & in Most Relevant Lemmas eingefügt
    * Orte und Organisationen werden erstmal nicht nochmal neu behandelt
  * Config Files
  * Logger
  * Rechtschreibung
    * erstmal ausgenommen; too much
  * heise departments hinzufügen

## 3. ElasticSearch

* muss auf Uima warten, bis neues Mapping erstellt werden kann
  * field data auf news server nicht vergessen (TODO für Damian von Philipp) für processed data
* Duplikate sind nicht mehr in Indizes vorhanden
  * document_id aus mongo db übernommen = klappt
* betreffend Abfragen für Frontend:
  * aggregation mit keywords, lemmas etc. gut möglich, nicht mit text field
* TODO für Damian
  * queries recherchieren
  * z.b. most relevant topics des letzten tages rausfinden

## 4. Backend

* Mit jeder article query wird Anzahl der Gesamtartikel mitgeschickt
* als Parameter mehrere Artikel etc. angebbar
* funktioniert mit aktueller processed_data mit Elastic Search
* noch sind aber Felder mit underscore drin
* von Schema, was von Uima kommen soll:	
  * departments und most relevant lemmas fehlen noch in der aktuellsten von Elastic Search indizierten Collection

## 5. Frontend

* Bilder da! Yay!
* Lesezeit wird angezeigt
* unten noch keywords drin → durch most relevant lemmas ersetzbar
* Suche:
  * wahrscheinlich Volltextsuche
  * Autoren: auto complete funktioniert (mit debounce)
* momentan nicht von außen erreichbar; wird für Präsi für Htw Netz freigestellt
* was noch fehlt:
  * departments
  * news paper kommt noch nicht als Liste zurück
  * result count reduzieren auf z.b. 10 artikel pro seite anzeigen
  * Anzeige in query, von welcher Zeitung der Artikel ist

## 6.Analytics

* Frontend und API
    1. relevanteste Wörter z.B. der letzten Woche auf Startseite anzeigen?
    2. Möglichkeit Worte bzw. deren Bedeutung für einen bestimmten Zeitraum gegenüberzustellen

## 7. Präsentation

* 40min gesamt
  * 20min Vortrag
  * 10min Systemdemo
  * 10 min Fragen
* wahrscheinlich 2. Gruppe am Vortragstag ~ 10.45 Uhr
  * 4 Gruppen insgesamt
* gemeinsam einen Use Case überlegen
  * Bsp.: „Mord“/“Beziehungstat“ vs. „Familiendrama“ → Verwendung des Begriffs über die Zeit anhand eines Graphen darstellen

* Rollenverteilung/ Bereiche
  * allgemeinen Aufbau des Projekts: Damian?
  * Scraping: Flip
    * Logos der scrapped articles zeigen
    * wichtigste Probleme aufzeigen
      * z.B. Startseite der Sueddeutschen im Boxmodel zeigen und auf Problemstellen hinweisen (als Idee)
  * Backend: Philip
  * Uima: Marie
    * Grafik der Pipeline darstellen
  * Frontend: Lisa
    * hier UseCase vorstellen?

* Idee: erst UseCase als Demo vorstellen, um Idee des gesamten Projekts wiederzu


* TODO: bis nächste Woche hat jeder Bereich ~2 Folien für seinen Präsi-Teil
* Entscheidung: bis 29.1. Präsi soweit haben / üben
  * am 29.1. um 10 Uhr treffen!!