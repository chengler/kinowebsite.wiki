# Der vorgeschlagene Workflow besteht aus drei Schritten

1. entwickeln: in der lokale Entwicklungsumgebung (hier VS-Code)
2. testen: Development Server in gleicher Konfiguration wie die Live-Website
3. zurück zu 1 oder deployen: auf dem Live-Server umsetzen


## Namenskonvention GitHub Branch `<Abkürzung>/#<int Issue>`

- Abkürzungen
 - `wip       `Works in progress; stuff I know won't be finished soon
 - `feat      `Feature I'm adding or expanding
 - `bug       `Bug fix or experiment
 - `junk      `Throwaway branch created to experiment

Jede Code-Änderung benötigt einen Issue. Gibt es kein, ist einer zu erstellen.

### Beispiel am [Issue #18](https://github.com/chengler/kinowebsite/issues/18) 
- finden
  - `git branch --list "*/#53"`
- gibt es noch keinen: erstellen
  - `git branch bug/#53`
Ein kurzer Kommentar beim Issue #18 wäre schön.

## entwickeln (lokal)
- Arbeiten am branch
 - `git pull` 
 - `git checkout bug/#53`

 - coden
 - `git add .`  
 - `git commit` 
- gut genug zum testen?
  - `git push`
- am Ende immer zurück zum main 
  - `git checkout master`
 - `git pull` 

## testen (dev Server)
- `git pull` <- Repository aktualisieren
 - `git checkout bug/#53`<- auf Branch wechseln
- `git pull` <- Branch aktualisieren

- Test
  - `git push`
- wenn nein, 
    - zurück zu 1
- wenn ja
   - zurück in main spielen
- so geht's zurück zum main (oder einem anderen branch)
  - `git checkout master`

## zu 1) lokale Ebene
Branch mein öffnen
git pull
testen

## zu 3
git pull


