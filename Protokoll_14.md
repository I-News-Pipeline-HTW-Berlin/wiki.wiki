Datum: 22.1.2020

Sitzungsleitung: Damian

Protokoll: Rosanna




## SCRAPING: 

- Logging ist online. Logging Infos werden in Collection übertragen, Grafiken mit Kibana möglich. Wer hat Kibana-Erfahrungen?
- Damian ist Flips Python-Skripts durchgegangen und hat sie executable gemacht. Connector zwischen MongoDB und Elastic Search ist jetzt ausführbar. 

## UIMA:

- Heap space Probleme. 9000 Artikel sind da. Danach abgebrochen. Vermutlich weil Model immer größer wird.
- unterschiedliche Lösungsmöglichkeiten: 
  - Spark integrieren. Wie gut kann Spark mit Uima zusammenarbeiten? Muss ausprobiert werden
  - Named Entity Recognizer herausnehmen -> altes Problem: Vor- und Nachname in most relevant Lemmas wären wieder getrennt. nur zur Not. aber testweise am besten schon für die 46000 Artikel ausprobieren
  - max Anzahl von 1000 auf 500 heruntersetzen
- uninitialisierte Variablen in Scala? Injektion von Parametern mit Annotation @ConfigParameter. Variablen werden jetzt direkt aus ConfigFile geladen, nicht injiziert
- TODO: heise-Artikel in Departments mappen
- Damian unterstützt UIMA-Team, wenn nötig

## ELASTIC SEARCH:

- Connector läuft täglich
- TODO: Relations / Queries für most relevant lemmas

## BACKEND:

- API auf neues processed data Schema angepasst. Departments, most relevant lemmas und newspapers funktioniert
- Query von Lisa implementiert
- im Frontend Unterseite erstellt, auf der man nach Begriffen suchen kann -- Vorkommen wird dann nach Datum dargestellt. In wie vielen Artikeln kommt Begriff vor? Volltextsuche. TODO: Skalierung. Kann theoretisch auch nach Wochen aggregiert werden oder anderen Zeiträumen

## FRONTEND:

- Umstrukturierungen
- jetzt wird richtiger News-Endpunkt genutzt
- TODO: Verschönerungen, Analytics
- Philipp unterstützt Lisa
- Fließtext könnte noch formatiert werden
- TODO: Duplikate zu Departments auf unterschiedlichen Paginations vermeiden

## PRÄSENTATION:

- Idee von Prof. Gärtner: Unwort des Jahres "Klima-Hysterie" darstellen
- Damian erstellt Google Präsentation. Damian erstellt ein zweites Dokument für Notizen zur Präsentation
- unser Vortrag fndet am 31.1. um 10.45h in Raum 356 statt. Start der Veranstaltung um 10h. Danach Absprache über Endabgabe-Termin
- Use Case: 2 Suchboxen. Begriffe vorbereiten (wie z.B. Klimahysterie, Iran, Irak) und gegeneinander stellen. Häufung im zeitlichen Verlauf zeigen - pro Tag oder pro Woche
- zu welchen Uhrzeiten werden die meisten Artikel veröffentlicht?
- s. zur Inspiration auch Spiegel-Mining
- Idee von Lisa: 2 Unterseiten: 1 für statische (Statistiken zusammentragen), eine für dynamische Datenauswertung (Begriffe eingeben)
- häufigste most relevant lemmas in bestimmtem Zeitraum (auf Startseite) -- Frontend
- Use Case: Klimahysterie. Wenn das schön funktioniert, gut. Sonst andere Begriffe testen
- Vorschläge aus Publikum aufgreifen
- Idee für Statistik: nach Zeitungen aufteilen für Begriffe
- Idee für Statistik: Häufung von Artikeln pro Department nach Zeitungen
- MITTWOCH, 29.1. als Deadline für letzte Implementierungen!!
- HTW Corporate Design nutzen. Klassische Gestaltung. 
- Brauchen wir 2 Beamer??

