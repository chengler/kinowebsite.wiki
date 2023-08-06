# neue Website
Auch wenn eine Kopie einer bereits bestehenden Kinowebsite angestrebt wird, ist Teil I, neue Website, nötig.
1. neue Website
2. [Kopie einer bestehende Installation](https://github.com/chengler/kinowebsite/wiki/Konfiguration-II)
3. [letzte Schritte](https://github.com/chengler/kinowebsite/wiki/Konfiguration-III)

Folgende vier Dateien sind in `.gitignore` aufgeführt und müssen dennoch existieren. Bei dieser Arbeit helfen zwei Skripte 
- `hostsharing/firstCopy.sh` für Linux
- `hostsharing/firstCopy.bat` für Windows

## Favicon und Logo
Es gibt default Favicons und auch ein defauldt-Logo, welches verwendet werden kann. Dafür müssen folgende Dateien kopiert oder umbenannt werden.
- '..\static\lokal\favicon-default.ico' '..\static\lokal\favicon.ico'
- ..\static\lokal\logo-default.png  ..\static\lokal\KinoLogo.png

## robots.txt
-`robots.txt` verweist auf
  - `media/sitemap_index.xml` verweist auf
    - `media/sitemap.xml`
Diese muss an die richtige URL angepasst werden. Mehr unter [Isssue #28](https://github.com/chengler/kinowebsite/issues/28)


## Konfigurationsdatein:
- ..\mysite\configure_newsletter_keys.py ..\mysite\newsletter_keys.py
- ..\mysite\configure_privat_settings.py ..\mysite\privat_settings.py

Soll eine Kopie einer bestehende Installation erstellt werden, reicht es aus, sich mit den Dateien vertraut zu machen. 

### newsletter_keys.py
Hier werden die Schlüssel gespeichert, welche angemeldete Benutzer benötigen um aus dem System heraus Newsletter zu versenden. Mehr dazu unter [Newsletter](https://github.com/chengler/kinowebsite/wiki/Newsletter). 

### privat_settings.py

Folgende Wert werden hier festgelegt:
- MAINTENANCE_MODE = <None><True>
    - für updates
- MAINTENANCE_MODE_IGNORE_ADMIN_SITE = <None><True>
- DEBUG = <True><False>
    - <True> `Python liefert alle Dateien aus
    - <False> statischen Dateien werden über den Webserver (apache|nginx) ausgeben
        - funktioniert nicht, wenn der integrierte lokale Webserver verwendet wird
- MESSAGE_LEVEL = <int>
    - Hier wird festgelegt, welche Meldungen auf der Website dem Anwender angezeigt werden
- DJANGO_LOG_LEVEL = <string>
    - DEBUG, INFO, WARNING, ERROR, CRITICAL
- DJANGO_FORMATTER = <string>
    - simple oder verbose
- ALLOWED_HOSTS = <Array>
- DEFAULT_DOMAIN = <string>
    - Für die Newsletterfunktion wichtig
- SECRET_KEY = <string>
    - einen eigenen setzen
- EMAIL_* verschiedene Parameter für das versenden der newsletter

Ist keine Kopie einer bestehende Website geplant, kann gleich zu Teil III gesprungen werden: 
[letzte Schritte](https://github.com/chengler/kinowebsite/wiki/Konfiguration-III)

### weiter gehts
[mit der Konfiguration II](https://github.com/chengler/kinowebsite/wiki/Konfiguration-II)
