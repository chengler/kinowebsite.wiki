# zur Installation
Die empfohlene Dateistruktur besteht aus einem Hauptverzeichnis mit zwei Unterverzeichnissen
- `Hauptverzeichnis`
    - `python3.11`   # ohne virtuelle Umgebung
    - `pythonenv`    # Python 3.11 als virtuelle Umgebung
    - `kinowebseite` # Das Django/Python Projekt
## ``python3.11`  ohne virtuelle Umgebung
[Bookworm_Upgrade hostsharing](https://wiki.hostsharing.net/index.php?title=Anpassungen_von_Anwendungen_nach_Debian_Bookworm_Upgrade#Anpassungen_an_Python-Anwendungen)
- [Python 3.11.7 kompilieren](https://wiki.hostsharing.net/index.php?title=Eigenes_Python_installieren])
- In die `.profile` 
    - `export PYTHONIOENCODING=utf-8`
    - `export PATH= $HOME/Python3.11.7/bin:`
    - `export PATH= $HOME/.local/bin:`
- .htacces anpassen
    - `SetEnv PYTHONPATH $HOME/kinowebsite`
- passenger im hsadmin konfigurieren



## `pythonenv` Python 3.11 als virtuelle Umgebung
### pythonenv unter win 11
1. Installation
    -  Python 3.11 über den Windows Store installieren
    - `python3.11.exe --version` bestätigt die erfolgreiche Installation
    - Im `Hauptverzeichniss` installiert `python3.11.exe -m venv pythonenv`die virtuelle Umgebung
2. Aktivierung
    - Aus dem `Hauptverzeichnis`aktiviert `.\pythonenv\Scripts\Activate.ps1` die virtuelle Umgebung
    - Sollte die PowerShell dies verhindern, ermöglich `Set-ExecutionPolicy Unrestricted -Scope Process` die Aktivierung.

### pythonenv unter debian linux
1. Installation
    - Folgende [Anleitung](https://wiki.hostsharing.net/index.php?title=Eigenes_Python_installieren) zeigt die Installation auf einem server von hostsharing.net. Wähle die Version 3.11.
    - `python –-version` bestätigt die erfolgreiche Installation
    - Im `Hauptverzeichnis` installiert `virtualenv -p python ./pythonenv`die virtuelle Umgebung
2. Aktivierung
    - Aus dem `Hauptverzeichnis`aktiviert `source ./pythonenv/bin/activate` die virtuelle Umgebung

## `kinowebseite` Das Django/Python Projekt

### Clonen unter win 11 oder debian linux
1. Ins `Hauptverzeichnis` wechseln
2. `git clone https://github.com/chengler/kinowebsite.git` ausführen
3. die Daten befinden sich nun im Verzeichnis `kinowebseite`

### weiter gehts
[mit der Konfiguration I](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)

