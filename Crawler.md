

## Directory

Auf dem Server liegt das Repository unter ```/home/local/crawler```.

## Crawler-Settings

In der Datei settings.py ist hinterlegt, in welcher Datenbank die gescrapten Daten sowie die Log-Daten abgelegt werden. Zudem muss in der jeweiligen Spider eingestellt werden, ob nur einige Testkategorien und -artikel gescraped werden sollen oder ein Archiv aufgebaut wird. Variablen: ```testrun_cats```, ```testrun_arts``` und ```limit_category_pages``` (SZ). 

## Deployment

Der Crawler wird mithilfe von scrapyd bzw. dem scrapyd-client deployt. Der Befehl ist:
```scrapyd-deploy```. Dadurch werden der build-Ordner erstellt und Projektinformationen in project.egg-info  sowie in setup.py gespeichert.

## Starten der Spider
Nachdem das Projekt deployt wurde, müssen die Spider gestartet werden. Dies geschieht über den Endpunkt, der in scrapy.cfg definiert ist. Über die Kommandozeile können die Spider mit folgenden Befehlen gestartet werden.

```curl http://localhost:6800/schedule.json -d project=inews_crawler -d spider=sueddeutsche```  
```curl http://localhost:6800/schedule.json -d project=inews_crawler -d spider=taz```  
```curl http://localhost:6800/schedule.json -d project=inews_crawler -d spider=heise```  

Über die Kommandozeile können auch die zuletzt gelaufenen Spider angezeigt werden.

```curl http://localhost:6800/listjobs.json?project=inews_crawler```

Um einmal pro Tag automatisch die Spider zu starten, wurde ein Cronjob angelegt.

## Cronjob
Die aktuell angelegten Cronjobs für den User local können wie folgt ausgegeben werden.

```crontab -l -u local```

Der Job kann editiert werden:
```crontab -e```

Durch den Cronjob wird das Skript scrape.sh aufgerufen, welches die Spider startet.

## Logging
Es werden Logdaten in einer mongoDB-Collection gespeichert, die mittels eines Cronjobs mit ElasticSearch verbunden wird, und deren Daten per Kibana visualisiert werden können (Zugriff siehe [hier](https://github.com/I-News-Pipeline-HTW-Berlin/wiki/wiki/ElasticSearch-&-Kibana)):

[Kibana Dashboard](http://127.0.0.1:5601/goto/01b3034cb9c07768d317cbbbcf231ee4)

Weitergehende Logdaten liegen unter: ```/logs/inews_crawler```

## References
[https://scrapyd.readthedocs.io/en/stable/](https://scrapyd.readthedocs.io/en/stable/)  
[https://scrapyd.readthedocs.io/en/stable/api.html](https://scrapyd.readthedocs.io/en/stable/api.html)  
[https://github.com/scrapy/scrapyd-client#deploying-a-project](https://github.com/scrapy/scrapyd-client#deploying-a-project)
