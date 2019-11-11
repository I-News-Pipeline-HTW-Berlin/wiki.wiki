### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_5: I-News-Pipeline

> * Datum: 6.11.2019
> * Sitzungsleitung: Philipp
> * Protokoll: Rosanna
> * Laura entschuldigt

# Vorstellung Arbeitsergebnisse
## Uima - Marie / Philipp / Rosanna:

- Projekt mit UimaFit in Scala begonnen
- Philipp: JSON-Parser mit List von Maps von String auf String funktioniert für Crawling-Ergebnis-File von Ahmad (Liste von Dicts)
- Grundstruktur aufbauen
- Uima benutzt keine Entities, sondern XML Type-Descriptoren. Dazu muss in pom Konfiguration vorgenommen werden, die XML in Klassen umwandelt. Wie geht das mit sbt/Scala? Problem: Extra-Plugin benötigt - jcasgen-Maven-Plugin / Abhängigkeit. Hier kann man nicht einfach Maven-Konfigs übernehmen, sondern muss sie in sbt selbst konfigurieren
- momentan problematisch: sbt, nicht Scala
- Was ist mit Jens Haase (hat github-Repo mit Scala UimaFit)? Gibt es andere Personen, die uns Fragen zum Thema UimaFit mit sbt beantworten könnten?
- Prof. Gärtner: Uima mit Java wäre auch möglich, er befürchtet nur, dass auch mit Maven ähnliche Konfigurationsschwierigkeiten auftreten
- Prof. Gärtner erinnert sich an Bachelor-Arbeit zum Thema, möchte sie suchen und zur Verfügung stellen
- weitermachen mit Scala oder zu Maven/ Java wechseln? - Deadline bis Entscheidung setzen: nächste Woche (13.11.)
- Philipp: mögliche Lösung zum jcasgen-Problem: https://www.scala-sbt.org/1.x/docs/Library-Management.html#ivy-configurations

## Architektur / Struktur - Damian:

![IMG_20191106_121433](https://user-images.githubusercontent.com/16050267/68583496-970f3200-047d-11ea-8db3-630aea074062.jpg)

- Daten werden in MongoDB persistiert
- damit SolR Daten durchsuchen kann, brauchen wir einen Connector zwischen SolR und MongoDB. Connector nach batch-Prinzip, läuft nicht permanent
- ElasticSearch benötigt weniger Konfigurationen
- SolR bietet UIMA-Integration. Vorsicht: Konfiguration könnte aufwendig sein!
- Frontend, das HTTP-Requests annimmt und an SolR weiterleitet. Ohne Rest-Library dazwischen (wie ZooKeeper)? Rest-API extra in Scala konfigurieren - kann so auch restriktiver gestaltet werden. React als Framework
- Uima als Service?! DKPro!? Geht die Integration mit SolR auch mit UimaFit - uns fehlen die Kofigurations-XML-Dateien, die SolR braucht.. 
- TODO Damian: herauszufinden, ob Konzept auch auf UimaFit passt
- Wo befindet sich Speicher/ DB, die in SolR integriert ist?
- dank SolR müssen wir uns evtl. nicht mit zweiter DB beschäftigen
- TODO Damian: SolR Engine aufsetzen

- Lisa hat Frontend mit React erstellt

## Scraping - Flip / Ahmad:
- Ahmad: hat die neuesten Artikel der letzten ~2 Monaten bekommen
- welche IDs in DB verwenden? URLs als Schlüssel?
- viele Unterschiede zwischen verschiedenen News-Seiten. längerfristiges Ziel: generischer Code zum Crawlen?
- wollen wir auch die Archive crawlen? zuerst Crawler alles holen lassen. dann kleine Anwendung, die nur aktuelles crawlt. Basis, die täglich aufgestockt wird
- TODO Ahmad: Repo "Datenbeschaffung" anlegen mit bisherigem Scraping-Code
- Output noch kein richtiges JSON? 
- noch keine Anbindung an MongoDB
- Seiten zuerst nach Links durchforsten / sammeln und mit DB abgleichen? Um Dopplungen zu vermeiden, nur aktuelles holen
- Mit welcher Frequenz crawlen? 
- Wie Server aufsetzen?
- URL als ID? Vorsicht: URLs können sich ändern, wenn sich Titel des Artikels ändert!
- Begrenzung vorerst auf 2 Medien
- Flip: taz
- Ahmad: sueddeutsche
- TODOS: Datenbankanbindung, Format, Server aufsetzen

# noch offen: 
- zweiter HTW-Server für SolR?
- welche Rest-API: Akka HTTP? (andere Alternativen: s. Protokoll 2)

# Aufgabenverteilung für nächste Woche:

> * Sitzungsleitung nächste Woche: Ahmad
> * Protokoll nächste Woche: Marie