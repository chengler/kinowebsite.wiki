# Kopie einer bestehende Installation
Auch wenn eine Kopie einer bereits bestehenden Kinowebsite angestrebt wird, lohnt es sich die folgenden Schritte der Reihe nach abzuarbeiten:
1. [neue Website](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
2. Kopie einer bestehende Installation
3. [letzte Schritte](https://github.com/chengler/kinowebsite/wiki/Konfiguration-III)

Für einen kompletten Clone der Originalseite werden weitere Dateien benötigt. Dabei hilft das Script `hostsharing/getKino35Stuff.sh`. Es wird in  `mysite/produktiver_server.txt` konfiguriert. Es kann auch unter Windows in einer wsl Umgebung genutzt werden (getestet mit Ubuntu 22.04 LTS). Folgende Dateien/Ordner werden über eine SSH Verbindung von der bestehenden Installation heruntergeladen:
- `privat_settings.py` <- [Erklärung hier](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
- `newsletter_keys.py` <- [Erklärung hier](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
- `db.sqlite3` <- die Datenbank
- `/static/lokal/` <- Logo und Favicon
- `/media/CACHE/images/filme/` <- Die Grafiken zur Datenbank (Filmplakate)


### weiter gehts
[mit der Konfiguration III](https://github.com/chengler/kinowebsite/wiki/Konfiguration-III)

