### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_9: I-News-Pipeline

Datum: 04.12.2019
- Teilnehende: *Damian*, Philipp, Lisa, Flip, Rosanna, Laura, *Marie*, (Gärtner)
- Entschuldigt: Ahmed
- Sitzungsleitung: Marie
- Protokollführung: Damian

---

## Scrapy

Flip, Ahmed

### Beschwerden

- wurden aufgenommen
- kein Fortschritt seit letzter Woche

### Probleme

- Artikel sind manchmal leer
- wenn Artikel leer, dann Fehlermeldung im Log

### Ziele

- Probleme lösen
- in MongoDB die defaultID nutzen
- eigene ArtielID hinzufügen (short URL)

---

## UIMA

Marie, Lisa, Rosanna

### Umgesetzt

- ID wird mitgenommen
- doppelte verarbeitung von dokumenten wird verhindert
- Ergebnisse werden in MongoDB geschrieben

### Probleme

- Nulls/fehlende Werte in Datenbank sorgen für Fehler

### Absprache mit Scrapy-Gruppe

- bei leeren Text/Überschrift: nicht in DB schreiben
- bei nicht gefundenem Author, PreText etc.: leere Liste

### Zielnoch zu erledigen

- UIMA auf Server ziehen
- auf `news` VM

---

## ElasticSearch

Damian

### Probleme

- Connector to MongoDB funktioniert nicht (Versionen inkompatibilität)

### Ziele

- Eigenen Connector schreiben

---

## API

Philip

### Was wurde seit letzter Woche getan

- executable jar erstellt
- systemd service file geschrieben
- auf `solrnews` installiert
---

## Backend

### Server Umstellungen

- `news` bekommt mehr speicher
- `solrnews` wird auf news exportiert

---

## Frontend

Lisa

## http://141.45.146.229/

## Noch zu erledigen

- Filter einrichten:
    - Kategorie
    - Zeit
        - letzter Monat
        - Letztes Jahr
        - heute
        - etc.
    - Zeitung
- Suche nach _ einrichten
    - Authoren
    - Überschrift
    - Text
- Authoren o.ä. in Suchergebnissen als Filter auswählbar machen

- Analytics
    - z.B.: Wie viele artikel wurden in den Letzten Tagen geschrieben?

- Wikipage für Frontend anlegen

---

## Nächste Woche

 Sitzungsleitung: Rosanna
 Sitzungsprotokol: Laura
