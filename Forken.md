# ein eigenes Repository starten
Es benötigt einen Account auf Github. Ein Beitrag zum Code ist über Passwort nicht mehr möglich, sondern nur noch über Keys. Hier erfolgt nun eine sehr einfache Anleitung, welche viele andere Möglichkeiten nicht berücksichtigt.
Es lohnt sich den Schlüssel mit einem Passort zu sichern. So gibt es einmal ein 'sehr schweres' Passwort an der 'GitHub Pforte' und ein 'leichtes' am lokalen Rechner. So ist, wenn der Schlüßel verschwindet noch nicht alles verloren.
### ssh Zugang
Dafür benötigt es eine shell. z.B. die bash unter Linux oder die Power-Shell unter Windows
- `ls ~/.ssh` <= gibt es bereits einen Schlüßel, also die `id_rsa.pub`
    - falls nein: `ssh-keygen.exe -t rsa -b 4096 -C EMAIL-ADRESSE`
- den `id_rsa.pub` bei Settings >> SSH and PGP  hochladen
- den SSH-Agent starten
      - `ssh-agent.exe ` (Win)
      - `eval "$(ssh-agent -s)" `(linux)
- `ssh-add ~/.ssh/id_rsa` <= Schlüssel hinzufügen

### git konfiguieren 
- `git config --global user.name "GIT-USER-NAME"`
- `git config --global user.email phu@examole.de`

### git verwenden
- `git branch -M main`
- `git add .`
- `git commit`
- `git push git@github.com:/chengler/kinowebsite`
- `git pull git@github.com:/chengler/kinowebsite` ausführen

