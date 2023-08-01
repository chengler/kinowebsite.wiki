# zur Konfiguration
Auch wenn eine Kopie einer bereits bestehenden Kinowebsite angestrebt wird, lohnt es sich die folgenden Schritte der Reihe nach abzuarbeiten:
1. [neue Website](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
2. Kopie einer bestehende Installation

## Kopie einer bestehende Installation
Für einen kompletten Clone der Originalseite werden weitere Dateien benötigt. Dabei hilft das Script `hostsharing/getKino35Stuff.sh'. Es wird in 'mysite/newsletter_keys' konfiguriert. Folgende Dateien/Ordner werden über eine SSH Verbindung von der bestehenden Installation heruntergeladen:
- `privat_settings.py` <- [Erklärung hier](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
- `newsletter_keys.py` <- [Erklärung hier](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
- `db.sqlite3` <- die Datenbank
- `/static/lokal/` <- Logo und Favicon
- `/media/CACHE/images/filme/` <- Die Grafiken zur Datenbank (Filmplakate)


In diesem Fall muss die `settings.py` nicht mehr angepast werden.