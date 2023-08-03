# Der vorgeschlagene Workflow besteht aus drei Schritten

1. entwickeln: in der lokale Entwicklungsumgebung (hier VS-Code)
2. testen: Development Server in gleicher Konfiguration wie die Live-Website
3. zurück zu 1 oder deployen: auf dem Live-Server umsetzen

https://git-scm.com/book/de/v2/Git-Branching-Einfaches-Branching-und-Merging

## zu 1) lokale Ebene
Branch öffnen
- git checke aktuellen branch main
- gehe zu branch xy
- code
- git pull


## zu 2) dev Server
Branch öffnen
- git checke aktuellen branch main
- gehe zu branch xy
- - git pull
- testen
- wenn nein, 
    - zurück zu 1
- wenn ja
   - zurück in main spielen

## zu 1) lokale Ebene
Branch mein öffnen
git pull
testen

## zu 3
git pull
