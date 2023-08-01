Der vorgeschlagene Workflow besteht aus drei Schritten

1. entwickeln: lokale Entwicklungsumgebung (hier VS-Code)
2. testen: Development Server in gleicher Konfiguration wie die Live-Website
3. deployen: auf dem Live-Server umsetzen

# lokale Entwicklungsumgebung (hier VS-Code)
## Win11
### installieren
Laden sie Visual Studio Code (VS-Code) am besten über den Microsoft Store herunter. Dieser installiert das Programm automatisch. Bitte verwechseln Sie Visual Studio Code nicht mit Visual Studio.
Öffnen Sie VS-Code öffnen und sorgen dafür, dass folgende Extensions installiert sind (Ctrl+Shift+X):
1.	[German Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-de)
2.	[GitHub Pull Requests and Issues](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)
3.	[Python extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
4.	[Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)
5.	[isort](https://marketplace.visualstudio.com/items?itemName=ms-python.isort)
6.	[mjml](https://marketplace.visualstudio.com/items?itemName=mjmlio.vscode-mjml)


Anschließend öffnen sie mit Ctrl+Shift+P die Commando-Zeile und tippen >display ein. Nun kann Deutsch als Sprache gewählt werden.

### nutzen

1.  `Strg-Shift-P > terminal` wechselt in die Terminalansicht

..\pythonenv\Scripts\Activate.ps1


Wechseln Sie im VS-Code über Strg-Shift-P > terminal wechselt in die Terminalansicht. Starten Sie die virtuelle Umgebung in der Power Shell mit: 
.\myvenv\Scripts\Activate.ps1
Sie sollten mit einen farbigen (myvenv) …> belohnt werden.
Sollte die Powershell dies verhindern, ermöglich Set-ExecutionPolicy Unrestricted -Scope Process die Aktivierung der virtuellen Umgebung.
Es sollte nun am Beginn der Zeile (myvenv) in grün erscheinen und  python –version zeigt die richtige Version
mysite\Scripts\Deactivate beendet die virtuelle Umgebung.
