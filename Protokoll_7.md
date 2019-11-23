### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_
# Protokoll_7: I-News-Pipeline

> * Datum: 20.11.2019
> * Sitzungsleitung: Phillip
> * Protokoll: Ahmad

# Vorstellung Arbeitsergebnisse

#  Scrapy : 
* Was ist der Stand von Scrapy?
* Artikeln sind alt 
* Man braucht Geld 
* Lisa hat auch Scrapy auf server laufen lassen, code von Flip 
* Und hat Artikeln in mongoDb gespeichert 
* Man kann den Code zu bestimmten Zeiten laufen lassen!
* Duplikaten müssen entfernt werden ! Wir arbeiten dran 
* Wir müssen erstmal testen ! Wie man Duplikate entfernen kann uns die in die DB speichern kann
* Alle Newsletter können in einem Programm gecrawlt werden
* Wir müssen alle Seiten in server testen 


## Frontend:
> nothing

## Architektur:
* Es gibt ein Bild auf Slack das muss ich noch gucken und beschreiben !
* Kibana : Kibana is an open source data visualization dashboard, das kann mit elastic search die Daten visualisieren

## Akkhattp : 
* Philip hat eine keine App geschrieben, die http requests schickt und JASN Dateien hin und her schicken. Restschnittstelle : 
* Damian : Elastic search lauft grade alleine (server läuft und auf Anfragen wartet)
* Port 9200 darf nicht von außen erreichbar sein. Eine Firewall-frage 
* Server an der HTW ist nach aussen nicht sichtbar 

Es gibt 2 Server (scrapyserver , elastic search server ) 

Eine Speicherstruktur in der DB muss man definieren, damit man weiß wie elastic search suchen soll.
Translator : Wortstamm Finden, für die Suche von Users!
In Wiki hat Rossana ein Repo angelegt für UIMA und es werden grade einpaar Sachen organisiert 


UIMA braucht Maven plugin, die man selber implementieren muss. 
Die Datenbank Verbindung funktioniert noch nicht aber es wird weiter versucht 
Scala und UIMA sind zusammen anstrengend ! 




# Aufgaben : 
1. Ahmad : scrapy auf server laufen lassen, und beide Webseiten in einem bestimmten Zeitintervall laufen lassen. 
2. Damian: warten bis das Format bereit ist, und dann elastic search konfigurieren. Kibana installieren 
3. Philip : UIMA XML Klassen, AKKAHTTP Webserver auf unserem Server laufen zu lassen,
4. Laura : Textanalyse 
5. Marie: Weiter MIT UIMA 
6. Lisa : Scrapy auf server laufen lassen 