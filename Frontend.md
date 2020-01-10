## Repository

Das Frontend-Repository liegt unter /home/local

## Build erstellen

Um einen neuen Build zu erstellen, wird der Befehl ```yarn build``` ausgeführt. Die Dateien liegen dann im Frontend-Repository im build-Ordner und müssen in den Ordner /etc/nginx/html kopiert werden.

## Nginx

Als Web-Server wird nginx verwendet. Die Konfigurationsdatei ist im Miscellaneous-Repository abgelegt. Das Frontend läuft auf Port 80, das Backend ist von außen über den Port 8081 zu erreichen.
Die nginx-Konfigurationsdatei ist auf dem Server unter /etc/nginx/conf.d/default.conf abgelegt.

Nginx kann mit folgendem Befehl gestartet werden:
```sudo systemctl start nginx```
