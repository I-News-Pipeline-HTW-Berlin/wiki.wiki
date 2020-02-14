## Was sind GitHub Actions

[GitHub Actions]([https://github.com/features/actions](https://github.com/features/actions)) ermöglichen es, eine CI/CD-Pipeline aufzubauen und diese direkt in GitHub zu integrieren, ohne externe Tools zu verwenden. GitHub Actions wurden 2019 veröffentlicht. 

## Wie werden Workflows erstellt

Im Root-Ordner eines Repository wird ein Ordner ```.github/workflows``` erstellt. In diesem können dann eine oder mehrere yml-Dateien angelegt werden, in der sich eine Ablaufbeschreibung der [Workflows]([https://help.github.com/en/actions/configuring-and-managing-workflows/configuring-a-workflow](https://help.github.com/en/actions/configuring-and-managing-workflows/configuring-a-workflow)) befindet. 

## Workflows im Frontend-Repository

Im Frontend-Repository ist ein Workflow ```test.yml```angelegt. In diesem werden das Projekt ausgecheckt, die Dependencies installiert, ein Build erstellt und dieser auf dem Server deployt, sofern in den Master-Branch gepusht wurde. Das Deployment erfolgt durch das Kopieren der Build-Files in den html-Ordner in ```/etc/nginx/```und Neustarten von nginx.

## Runner für GitHub Actions

GitHub stellt einen [Runner]([https://help.github.com/en/actions/hosting-your-own-runners](https://help.github.com/en/actions/hosting-your-own-runners)) bereit, der selber gehostet werden kann. Auf dem Server unter ```/home/local/actions-runner``` ist dieser installiert und wird mithilfe eines daemons neu gestartet, wenn der Server neu gestartet wird. Über ```sudo ./svc.sh status``` kann der Status des Runners angezeigt werden. Sobald in einen Branch gepusht wird, läuft der Workflow durch. Wenn in den Master-Branch gepusht wurde, erfolgt das Deployment. Im [Action-Tab]([https://github.com/I-News-Pipeline-HTW-Berlin/Frontend/actions](https://github.com/I-News-Pipeline-HTW-Berlin/Frontend/actions)) des Repository kann der Fortschritt der Tests eingesehen werden.
Hinweis: Auch wenn die Tests dort angezeigt werden, laufen sie auf dem Uni-Server und nicht auf der Infrastruktur von GitHub.
