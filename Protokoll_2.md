### _[Home](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki)_

# Protokoll: I-Newspipeline Projekt

> * Datum: 16.10.2019
> * TeilnehmerInnen: alle da

## Tool: Webcrawler
* Scrapy (Python Bibliothek) ENTSCHEID FÜR SCRAPY
* kostenlos
* JSON (Standard), XML, CSV Dateiformate möglich
* direkt in DB speicherbar
* Tool zu Verbindung mit DB
* robot.txt (regelt Zugriffsverbot durch Content-Manager; mit Scrapy leicht umgehbar)
* viel Support; gut dokumentiert
* mit Selenium oder Splash als Lightweight-Browser erweiterwar → Javascript baut DOM vollständig auf
* mit Beautiful Soup erweiterbar
* hauptsächlich crawlen; auch parsen möglich
* Doku-Link von Ahmad:
* https://www.youtube.com/watch?v=ve_0h4Y8nuI&list=PLhTjy8cBISEqkN-5Ku_kXG4QW33sxQo0t
* Beautiful Soup (Python)
* „nur“ html-parser
* selektieren, parsen von html-Dateien
* sehr gut dokumentiert
* https://www.crummy.com/software/BeautifulSoup/bs4/doc/ 
* Heritrix
* kostenlos
* für archive.org benutzt
* speichert als Extraformat; unnötig umwegig
* eher breiter organisiert; nicht auf News-Seiten spezialisiert
* Konfiguration durch JavaBeans? Unschön; Infos separat aus Seiten holen?!
* arachnode
* Zusammenarbeit mit lucin.net (direkte Speicherung von Indizes)
* https://arachnode.net/
* in C#
* w get?
* Belastung des filesystems
* kein Support für JavaScript
* Kampf mit Argumenten; schwer konfiguierbar
* norconex
* Java
* mit Maven als depencency einbindbar
* Formate: html, pdf, word, xml, raw files, javascript
* Nutch
* Hadoop; verteilt crawlen möglich
* Apache

## Chrome-Browser Extension: Selection Gadget
* Klassennamen, Tags herausfinden

## Fokus/ Weiteres Vorgehen bei diesem Punkt:
* Web Crawler sollte Veränderung auf Websites erkennen
* Crawler für 1-10 Seiten reicht aus; verteilt momentan nicht nötig (so Gärtner)
* Virtuelle Maschine einrichten (für Scrapy) 
* Offene Fragen (auf später vertagt):
* headless browser etc.
* JavaScript umgehen
* Tool: Splash (Leightweight browser)
* Paket: Scrapy zusammen mit Splash vorhanden!?

## Frameworks: UIMA und Lucene

  ### UIMA
        Apache (früher IBM)
        unstrukturierte Informationen (z.B. Text) Struktur zu geben
        Pipeline: Analyse etc.
        Fokus: NLP (Bilder, Videos etc. auch möglich)
        modular
        in Java, C++
        gut skalierbar, performant
        openNLP
        genutzt bei Watson (KI bei IBM)
        hat alle Funktionen, die Lucene hat und mehr
        weniger gut dokumentiert/ zugänglich?!
        Gärtner eher Tendenz hierfür geäußert
        
  ###  Lucene
         Indizierung und Suche
         weniger komplex als UIMA
         viele Tutorials vorhanden; gut dokumentiert


## Offene Fragen:
	Wo den Filter setzen, was genau wir rausziehen wollen? Filter „am Anfang“, vor Datenbank oder erstmal alles ziehen, und später filtern?
	Entscheidung, welches wir nehmen (auf nächste Woche) verschoben → TODO: jede_r recherchiert nochmal selbst bisschen?


## REST Schnittstelle

  ### Play Framework
    weniger funktionale Programmierung
    vom Unternehmen von Martin Odersky
    open source
    Doku: übersichtlich, Beispielanwendungen, kl. Tutorials
    sbt als build system
    solide Lösung; populär; gut gepflegt
    over the top um nur eine API zu entwickeln? Templating Engine etc. too much?
    Gewisser overhead: v.a. Einarbeitungszeit
    heavy, komplex
    tausend PlugIns etc.

  ### Scalatra (http://scalatra.org/)
	ähnlich Play Framework
	eher micro framework; kein full stack
	gut für EinsteigerInnen
	API nicht type-safe?
	In anderem Gärtner-Projekt genutzt (ECCO) mit ähnlichen Anforderungen
	gute Dokumentation

  ### akka.http
	Sammlung an Bibliotheken
	für simple http-Fragen
	simpel
	gute Dokumentation
	weniger funktionale Programmierung
	Doku: https://doc.akka.io/docs/akka-http/current/introduction.html

  ### finch
	schnell
	Fokus funktonale Programmierung
	von Twitter
	low level
	eher veraltet?

  ### http4s
	eher für sehr erfahrene NutzerInnen
	funktionale Programmierung
	schlechte Dokumentation
        Noch im Rennen: Play, Scalatra oder akka.http
        genaue Entscheidung vertagt, bis genauere Funktionalitäten geklärt


## sbt: dependency management

   Probleme kommen, wenn sie da sind (noch offen)


## GitHub

	Separater Account für Projekt beschlossen
	Vorteile: Projekt an einer Stelle strukturiert mit Unterpunkten FrontEnd, BackEnd, Datenbeschaffung
	geht nur public
	TODO: Philipp erstellt Account


## Brainstormen: Anforderungen

	Idee: „Startdatum“ überlegen, ab wann wir Inhalte von News-Seiten runterziehen wollen, ab dann regelmäßig (täglich feste Uhrzeit?) die neuesten/ wichtigsten neu in die Datenbank hauen
	definieren: was „neu“/“wichtig“? 
	Nur ersten 10 Artikel von Haupseite? Auf Kategorien auf News-Seiten achten? Noch klären
	Idee: Nur News zu einem bestimmten Thema überhaupt sammeln
	über Frontend Suchfunktionen innerhalb dieses Themas?
	Erstmal „alle“ News ziehen (Tendenz hier)
	UseCase: Filtern nach z.B. Politik in der Türkei → zeigt alle Artikel von verschiedenen News-Seiten dazu an


# Aufgaben:

## TO-DO bis nächste Woche: 
	User-Stories/ Use cases überlegen, um gewünschte Funktionalitäten zu ermitteln
	in 2-3er Gruppen
	welche Websites sollen gecrawlt werden, …
	siehe Brainstorming oben
        Laura: Channel für Protokolls (vorläufig auf Slack bis Github steht)




### Für nächste Woche festgelegt:

    Sitzungsleitung: Laura
    Protokoll: Philipp





