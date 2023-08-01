# zur Konfiguration
Auch wenn eine Kopie einer bereits bestehenden Kinowebsite angestrebt wird, lohnt es sich die folgenden Schritte der Reihe nach abzuarbeiten:#
1. [neue Website](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
2. Kopie einer bestehende Installation

## neue Website
Folgende vier Dateien sind in `.gitignore` aufgeführt und müssen händisch erstellt werden. 

### Favicon und Logo
Es gibt default Favicons und auch ein defauldt-Logo, welches verwendet werden kann:
- '..\static\lokal\favicon-default.ico' '..\static\lokal\favicon.ico'
- ..\static\lokal\logo-default.png  ..\static\lokal\KinoLogo.png

### Konfigurationsdatein:
- ..\mysite\configure_newsletter_keys.py ..\mysite\newsletter_keys.py
- ..\mysite\configure_privat_settings.py ..\mysite\privat_settings.py



### Kopie einer bestehende Installation
Für einen kompletten Clone der Originalseite werden folgende Dateine von der Originalseite kopiert:
   -  für Windows aus `hostsharing/getKino35Stuff.bat`
   -  für Linux aus `hostsharing/getKino35Stuff.sh`
In diesem Fall muss die `settings.py` nicht mehr angepast werden.