# zur Installation
Die empfohlene Dateistruktur besteht aus einem Hauptverzeichnis mit zwei Unterverzeichnissen
- `Hauptverzeichnis`
    - `pythonenv`    # Python 3.11 als virtuelle Umgebung
    - `kinowebseite` # Das Django/Python Projekt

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

Im Verzeichnis `hostsharing`: Der Code ist nicht vollständig. Mehr Infos unter dem [Issue #16](https://github.com/chengler/kinowebsite/issues/16)
- Es fehlen 
    - die Datenbank # Diese würde z.B. die Newsletterabonenten enthalten
    - das Logo und das Favicon des jeweiligen Kinos # Sind je Kino individuell zu lösen
    - die Filmdatenbank
    - `.gitignore` zeigt dies recht genau

### komplettes clonen
Für einen kompletten Clone der Originalseite werden folgende Dateine von der Originalseite kopiert:
   -  für Windows aus `hostsharing/getKino35Stuff.bat`
   -  für Linux aus `hostsharing/getKino35Stuff.sh`
In diesem Fall muss die `settings.py` nicht mehr angepast werden.