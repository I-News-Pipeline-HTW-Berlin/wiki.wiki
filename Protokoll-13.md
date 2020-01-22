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
6. Präsentation


## 1. Scraping:

* heise-Scraper läuft, wird mehrere tausend Artikel scrapen
* ES-Properties müssen noch ersetzt werden --> Damian & Flip
* Aus Keywords müssen heise und co herausgefiltert werden (departments von heise in keywords)
  * Mapping in Uima hinzufügen (s.u.)
* Logging Infos/ Warnungen eingebaut
* * Warnungen über Zeitverlauf sollten einsehbar sein (v.a. für Hinweis, ob Website umgebaut wurde bei Sueddeutsche etc.)
* Flip versucht Kibana-Visualisierung


## 2. UIMA:

* Lemmas nun schöner
* * weitere Satzzeichen entfernt
* * neue Tagger für Named Entities (3 für deutsche insgesamt; einer funktionierte sehr gut
* * * händisch gelöst, Vor- und Nachnamen zusammengefügt
* aktuelles Problem: Laufen auf Server auf großer DB
* * Problem mit Firewall gelöst
* * weiterhin Problem:
* * * hoher Speicherverbrauch vermutlich (~ 15.000 Artikel)
* * * Verbindung zum Server wurde beim Laufen jedes Mal unterbrochen
* * * * Start mit sbt run; über ssh Verbindung (diese wird scheinbar abgebrochen)
* * * Problem: Port auf Server geschlossen?
* * * Idee: Output in File pipen?
* * * Momentan nach 2-3Stunden Abbruch 
* * * mit 1.000 lief es gut
* * * * Idee: batch_size mit 1.000, diese nacheinander durchjagen
* * * * Arbeitsspeicher der JVM auf 6GB hochsetzen?
* * * Screen installieren (Vorschlag Damian) oder Tmax
* * * * mehrere Terminals gleichzeitig geöffnet
* * * * session detachen → wird im Hintergrund ausgeführt


* noch offen:
* * auf Server zum Laufen kriegen (siehe oben)
* * Named Entities: 
* * * bisher nur Personen verwendet & in Most Relevant Lemmas eingefügt
* * * Orte und Organisationen werden erstmal nicht nochmal neu behandelt
* * Config Files
* * Logger
* * Rechtschreibung
* * * erstmal ausgenommen; too much
* * heise departments hinzufügen