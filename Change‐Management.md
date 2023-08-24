# Der vorgeschlagene Workflow besteht aus drei Schritten

1. entwickeln: in der lokale Entwicklungsumgebung (hier VS-Code)
2. testen: Development Server in gleicher Konfiguration wie die Live-Website
3. deployen: auf dem Live-Server umsetzen

Werden die Klassen in models.py erweitert ist auch ein Datenbankupdate nötig.

1. backup der db.sqlite3
2. python manage.py makemigrations filme
3. python manage.py migrate

Wird .gitignore verändert:
1. `git rm -rf --cached .`
2. `git add .`
3. `git commit -m ".gitignore geändert"`


## Namenskonvention GitHub Branch `<Abkürzung>/#<int Issue>`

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
-  `git status`
- `git pull` <- Repository aktualisieren
 - `git checkout bug/#18`<- auf Branch wechseln
 - `git pull origin bug/#18`
- testen
- `git checkout main`
- wenn nein, zurück zur Entwicklungsumgebung

## deployen
-  `git status`
- Datenbank sichern
- `git pull` <- sollte nichts passieren!
- `git checkout bug/#18`
 - `git pull origin bug/#18`
- Webserver neu starten z.B.
    -  `passenger-config restart-app`
    - service apache2 relaod
- db backup
- testen
- wenn nein, zurück zum entwickeln
    - `git checkout main`
- wenn ja
    - `git merge bug/#18`
    - `git branch -d bug/#18`
    - `git push git@github.com:/chengler/kinowebsite`
    - Bug schließen [Issue #18](https://github.com/chengler/kinowebsite/issues/18)
   - `git pull` in lokal und dev

Hintergrundinfo: https://git-scm.com/book/de/v2/Git-Branching-Einfaches-Branching-und-Merging
