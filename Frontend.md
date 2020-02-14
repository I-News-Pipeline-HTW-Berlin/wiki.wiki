
## Repository

Das Frontend-Repository liegt unter /home/local. Owner des Directory ist der User local.

## Build erstellen

Um einen neuen Build zu erstellen, wird der Befehl ```yarn build``` ausgeführt. Die Dateien liegen dann im Frontend-Repository im build-Ordner und müssen in den Ordner /etc/nginx/html kopiert werden.

## Nginx

Als Web-Server wird nginx verwendet. Die Konfigurationsdatei ist im Miscellaneous-Repository abgelegt. Das Frontend läuft auf Port 80, das Backend ist von außen über den Port 8081 zu erreichen.
Die nginx-Konfigurationsdatei ist auf dem Server unter /etc/nginx/conf.d/default.conf abgelegt.

Nginx kann mit folgendem Befehl gestartet werden:
```systemctl start nginx```

Nginx kann mit folgendem Befehl gestoppt werden:
```systemctl stop nginx```

Das Frontend ist unter http://news.f4.htw-berlin.de/ erreichbar.

## Projektstruktur und Dependencies

Die Anwendung ist mit [React](https://reactjs.org/) erstellt worden. Es werden einige Komponenten von [Material UI](https://material-ui.com/) verwendet. [React Router](https://reacttraining.com/react-router/web/guides/quick-start) ist für das Routing eingebunden worden. Die Visualisierung der Suchbegriffe über einen bestimmten Zeitraum erfolgt mithilfe von [react-vis](https://uber.github.io/react-vis/) (Hinweis: react-vis wird seit Januar 2020 nicht mehr weiterentwickelt).
