# Sonstiges zu dem Projekt

## Wichtiges zur VM

Die Java und Scala Applikationen benötigen alle Java 8 (für die UIMA Pipeline sogar das JDK). Jedoch ist diese nicht im PATH. Sie befindet sich in `/usr/lib/jvm/java-a-openjdk-amd64`
Für die UIMA-Pipeline wird ebenfalls SBT auf der VM benötigt.

## Services auf der VM

Auf der VM laufen folgende Services:
- die HTTP-API
- Elasticsearch
- Kibana
- die UIMA-Pipeline
- Webfrontend
- Scraper
- MongoDB-Elasticsearch-Connectoren

### HTTP-API

Die HTTP-API wird durch Systemd gemanaged.
Das Service-File liegt in `/lib/systemd/system/inewshttpapi.service`.
Die API läuft unter einem eigenen User: `http_api` (man sollte sich nicht als diesen einloggen können) In dessen Home-Verzeichnis findet man die `inews-http-api-assembly-0.1.jar`, welche die Executable der HTTP-API darstellt.

### Elasticsearch und Kibana

Elasticsearch und Kibana wurden als Debian Packages installiert:
- https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html
- https://www.elastic.co/guide/en/kibana/current/deb.html

Diese wurden als Service bei Systemd enabled. Siehe auch das [Servicefile](https://github.com/I-News-Pipeline-HTW-Berlin/miscellaneous/blob/master/elasticsearch.service).
Ansonsten laufen diese mit den Standardeinstellungen.

### UIMA-Pipeline

Die UIMA-Pipeline wird durch Systemd gemanaged.
Das Service-File liegt in `/etc/systemd/system/inews_uima.service`. Die UIMA-Pipeline liegt in einem eigenen Home-Verzeichnis.
In dem Home-Verzeichnis finden sich die UIMA-Programme zur Analyse der Daten.

### Das Webfrontend

Das Webfrontend läuft durch `nginx`. Nginx wurde durch das Debian Repository installiert. Das config-File liegt auch in [Github](https://github.com/I-News-Pipeline-HTW-Berlin/miscellaneous/blob/master/default.conf).

### Scraper

Die Scraper liegen im `/home/local/crawler` Verzeichnis. Sie werden täglich als Cronjob gestartet. Zum Anpassen: `crontab -e` ausführen, es wird aber empfohlen, sich anzuschauen, wie Cronfiles funktionieren.

### MongoDB-Elasticsearch-Connectoren

Die [MongoDB-Elasticsearch-Connectoren](https://github.com/I-News-Pipeline-HTW-Berlin/MongoDB-Elasticsearch-Connector) liegen im Verzeichnis `/home/local/mongodb_connectors`. Sie werden ebenfalls durch Cron gestartet. 
