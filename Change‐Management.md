# Der vorgeschlagene Workflow besteht aus drei Schritten

1. entwickeln: in der lokale Entwicklungsumgebung (hier VS-Code)
2. testen: Development Server in gleicher Konfiguration wie die Live-Website
3. deployen: auf dem Live-Server umsetzen

Werden die Klassen in models.py erweitert ist auch ein Datenbankupdate nötig.

1. backup der db.sqlite3
2. python manage.py makemigrations filme
3. python manage.py migrate


[u.U ist auch ein `python manage.py migrate --run-syncdb` nötig](https://stackoverflow.com/questions/25771755/django-operationalerror-no-such-table)

Wird .gitignore verändert:
1. `git rm -rf --cached .`
2. `git add .`
3. `git commit -m ".gitignore geändert"`


## Namenskonvention GitHub Branch `<Abkürzung>/#<int Issue>[-<Stichwort>]`

- Abkürzungen
 - `wip       `Works in progress; stuff I know won't be finished soon
 - `feat      `Feature I'm adding or expanding
 - `bug       `Bug fix or experiment
 - `junk      `Throwaway branch created to experiment

Jede Code-Änderung benötigt einen Issue. Gibt es kein, ist einer zu erstellen.

### Beispiel am [Issue #18](https://github.com/chengler/kinowebsite/issues/18) 
- finden
  - `git branch --list "*/#18"`
- gibt es noch keinen: erstellen
  - `git branch bug/#18`
Ein kurzer Kommentar beim Issue #18 wäre schön.

## entwickeln (lokal)
- Arbeiten am branch
-  `git status`
 - `git pull` 
 - `git checkout bug/#18`
 - `git pull  origin bug/#18`
- (`git pull`)
 - coden
 - `git add .`  
 - `git commit` #18 erzeugt link zum Issue für weitere Infos
- gut genug zum testen?
  -  `git push --set-upstream origin bug/#18`
  - (`git push`)
- am Ende immer zurück zum main 
  - `git checkout main`

## testen (dev Server)
- den aktuellen stand von der Live site holen- z.B. über ein skript `getVarData.sh`
-  `git status`
- `git pull` <- Repository aktualisieren
 - `git checkout bug/#18`<- auf Branch wechseln
 - `git pull origin bug/#18`
- testen erfolgreich
    - `git checkout main`
    - `git merge <bug/#18>`
    - `git push git@github.com:/chengler/kinowebsite`
    - auf der Entwicklungsumgebung  `pull `und testen
- wenn nein, zurück zur Entwicklungsumgebung

## deployen
-  `git status`
- in `mysite/privat_settings.py` `MAINTENANCE_MODE = True # None True`
- Datenbank sichern `cp -v db.sqlite3 db.sqlite3.back`        
- `git pull` 
- Webserver neu starten z.B.
    -  `passenger-config restart-app`
    - service apache2 relaod
- testen und bei Problemen, 
    - Datenbank zurückspielen
    - `git reset` (--hard)
    - u.U. .gitignore reseten
- Bug schließen [Issue #18](https://github.com/chengler/kinowebsite/issues/18)


Hintergrundinfo: https://git-scm.com/book/de/v2/Git-Branching-Einfaches-Branching-und-Merging
