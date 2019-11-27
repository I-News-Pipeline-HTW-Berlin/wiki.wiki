# Die Elastic Search VM

# Die VM erreichen

Um die virtuelle Maschie via SSH erreichen zu können, muss man im Netzwerk der HTW-Berlin sein. Das heißt, man ist entweder vor Ort oder nutzt den VPN der HTW-Berlin (siehe auch: https://anleitungen.rz.htw-berlin.de/de/vpn/).

## Elasticsearch

Elasticsearch läuft auf der Virtuallen Maschine _solrnews_.
Elasticsearch wird auf dieser Maschine von dem Nutzer _elasticsearch_ gemanaged.

ElasticSearch liegt dementsprechend im `/home/elasticsearch` Verzeichnis.

Der ElasticSearch Prozess wird durch _systemd_ am laufen gehalten.\
Das Script dafür ist `/lib/systemd/system/elasticsearch.service`.

ElasticSearch ist über den Standardport 9200 erriechbar.  (Die Firewall ist zu beachten)

## Kibana

Kibana ist ein Visualisierungstool für ElasticSearch-Daten. Kibana liegt im `$HOME` Verzeichnis des local users.

> Kibana läuft standardmäßig nicht und muss deshalb zur Nutzung selber gestartet werden.

## Zugriff von zu Hause

Um von zu Hause Anfragen an ElasticSearch stellen zu können, muss man Port-Forwarding via SSH nutzen.\
Für Kibana gilt das gleiche, wenn man das Tool nutzen möchte.

Das WebInterface von Kibana sollte dann unter http://localhost:5601 erreichbar sein.

Die nötigen Befehle lauten wie folgt:

Wofür? | Befehle
-|-
ElasticSearch von zu Hause | $ ssh -L 9200:localhost:9200 local@solrnews.f4.htw-berlin.de
Kibana | $ ssh -L 5601:localhost:5601 local@solrnews.f4.htw-berlin.de <br> $ kibana-7.4.2-linux-x86_64/bin/kibana
