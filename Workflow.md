# Der vorgeschlagene Workflow besteht aus drei Schritten

1. entwickeln: in der lokale Entwicklungsumgebung (hier VS-Code)
2. testen: Development Server in gleicher Konfiguration wie die Live-Website
3. deployen: auf dem Live-Server umsetzen

Falls noch keine Entwicklungsumgebung eingerichtet ist, geht es hier weiter. Ansonsten starten sie mit '1. entwickeln:'
## Einrichtung lokale Entwicklungsumgebung (hier VS-Code)
### Win11
#### installieren
Laden sie Visual Studio Code (VS-Code) am besten über den Microsoft Store herunter. Dieser installiert das Programm automatisch. Bitte verwechseln Sie Visual Studio Code nicht mit Visual Studio.
Öffnen Sie VS-Code öffnen und sorgen dafür, dass folgende Extensions installiert sind (Ctrl+Shift+X):
1.	[German Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-de)
2.	[GitHub Pull Requests and Issues](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)
3.	[Python extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
4.	[Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)
5.	[isort](https://marketplace.visualstudio.com/items?itemName=ms-python.isort)
6.	[mjml](https://marketplace.visualstudio.com/items?itemName=mjmlio.vscode-mjml)


Anschließend öffnen sie mit Ctrl+Shift+P die Commando-Zeile und tippen >display ein. Nun kann Deutsch als Sprache gewählt werden.

#### nutzen
##### virtuelle Umgebung starten
1.  `Strg-Shift-P > terminal` wechselt in die Terminalansicht
2.  `Set-ExecutionPolicy Unrestricted -Scope Process` ermöglicht die aktivierung in der Power-shell (nur einmal nötig)
3.   `..\pythonenv\Scripts\Activate.ps1` aktiviert die virtuelle Umgebung
4.  (pythonenv)... > `python --version ` sollte 'Python 3.11.4' ausgeben
5. ` git pull` Änderungen herunterladen

##### Webserver starten
- `python manage.py runserver` 
    - in `privat_settings.py` `DEBUG=True` gesetzt sein
    - der Testserver ist unter [127.0.0.1:8000](http://127.0.0.1:8000/) ereichbar 
    - sein Backend unter: [127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)


