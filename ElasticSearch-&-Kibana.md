# Die Elastic Search VM

# Die VM erreichen

Um die virtuelle Maschine via SSH erreichen zu können, muss man im Netzwerk der HTW-Berlin sein. Das heißt, man ist entweder vor Ort oder nutzt den VPN der HTW-Berlin (siehe auch: https://anleitungen.rz.htw-berlin.de/de/vpn/).

## Elasticsearch

Elasticsearch läuft auf der Virtuallen Maschine _news_.

Der ElasticSearch Prozess wird durch _systemd_ am laufen gehalten.\

ElasticSearch ist über den Standardport 9200 erriechbar.  (Die Firewall ist zu beachten)

## Kibana

Kibana ist ein Visualisierungstool für ElasticSearch-Daten und läuft standardmäßig.

## Zugriff von zu Hause

Um von zu Hause Anfragen an ElasticSearch stellen zu können, muss man Port-Forwarding via SSH nutzen.\
Für Kibana gilt das gleiche, wenn man das Tool nutzen möchte.

Das WebInterface von Kibana sollte dann unter http://localhost:5601 erreichbar sein.

Die nötigen Befehle lauten wie folgt:

Wofür? | Befehle
-|-
ElasticSearch von zu Hause | $ ssh -L 9200:localhost:9200 local@news.f4.htw-berlin.de
Kibana von zu Hause |  $ ssh -L 5601:localhost:5601 local@news.f4.htw-berlin.de <br> 

Falls Kibana nicht läuft:
$ systemctl start kibana <br>
