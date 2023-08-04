# letzte Schritte
1. [neue Website](https://github.com/chengler/kinowebsite/wiki/Konfiguration-I)
2. [Kopie einer bestehende Installation](https://github.com/chengler/kinowebsite/wiki/Konfiguration-II)
3. letzte Schritte

## Python
in der Shell im `Hauptverzeichnis` werden nun folgende Befehle abgesetzt
- `python -m pip install --upgrade pip` # instaliert die aktuele Version des Installationswerkzeuges pip
- `pip install -r requirements.txt`     # installiert die benötigten Dajngo Module
- Datenbank `db.sqlite3` anlegen wenn nicht bereits kopiert
    - `python manage.py makemigrations filme`
    - `python manage.py migrate`
    - `python manage.py createsuperuser`
- `python manage.py collectstatic` # erstellt die statischen Datein, fürs Backend immer nötig
- `python manage.py runserver` 
    - In einer lokalen Installation muss in `privat_settings.py` `DEBUG=True` gesetzt sein
    - der Testserver ist unter [127.0.0.1:8000](http://127.0.0.1:8000/) ereichbar 
    - sein Backend unter: [127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
### weiter gehts
[mit dem Deployment](https://github.com/chengler/kinowebsite/wiki/Deployment)
