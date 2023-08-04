Das Programm entstand nach dem Durcharbeiten und Anpassen von zwei Tutorials. Anfänger, welches die Kinowebsite für sich nutzen wollen, sollten diese durcharbeiten:

Das [Django Polls Tutorial](https://docs.djangoproject.com/en/4.2/intro/tutorial01/)
befindet sich noch immer in den Quellen und könnte benutzt werden, um etwa zeitversetzte Online-Abstimmungen durchzuführen. Unser Kino bevorzugt die händische Abstimmung, welches im 'Ranking System' innerhalb der 'Vorauswahl' abgebildet wird.

Das [Django Girls Tutorial](https://tutorial.djangogirls.org/en/)
Diese ist sehr gut gemacht und wesentlich umfangreicher. Dieses wurde durchgearbeitet und dann Schritt für Schritt zum jetzt bestehenden System ausgebaut. Die Kommentierfunktion ist noch enthalten, wird aber nicht genutzt. Es wird bevorzugt live diskutiert.

## Klassendiagramm
Das Klassendiagramm [classdiagramm.png](https://github.com/chengler/kinowebsite/blob/main/classdiagramm.png) befindet sich in den Quellen und enthüllt die Einfachheit des Programms.
![Klassendiagramm](https://github.com/chengler/kinowebsite/blob/main/classdiagramm.png)
Es gibt zwei Klassen, welche unabhängig voneinander existieren könne und logisch klar getrennt sind.
- Film
- Veranstaltung

Der [Workflow](https://github.com/chengler/kinowebsite/wiki/Workflow) dient dazu, die Instanz Filme  mit Informationen zu füllen.
Im Veranstaltungsmanagement werden Filme sortiert nach Zeit und einer weiteren Kategorie auf der Website dargestellt.

## Übersichtsdiagramm
Das Übersichtsdiagramm [ablaufdiagramm.png](https://github.com/chengler/kinowebsite/blob/main/ablaufdiagramm.png) befindet sich in den Quellen und zeigt viele Informationen in einem Diagramm.
Dort befindet sich auch das .graphml und kann z.B. mit [yEd](https://www.yworks.com/products/yed) bearbeitet werden. 
![Ablaufdiagramm](https://github.com/chengler/kinowebsite/blob/main/ablaufdiagramm.png)

- Django Struktur
    - models in models.py `blau/blau` Klassen oder `grau/orange` Funktionen
    - view in view.py `blau/orange` verbindet models mit templates
    - template in .html `grün` wird vom view aufgerufen und kann über die url's auch views aufrufen
    - Formulardaten in forms.py regeln, welche Daten in den View zurückkommen
    - urls in urls.py `gelb` oder nicht abgebildet kommen von außen und rufen Funktionen auf
   

Die folgende Erklärung geht von der Reihenfolge am linken Grafikrand von oben nach unten und dann nach rechts. Nicht immer ist alles zu 100% stringent.

- `grün `sind .html Templates. 
    - Schwarzer Pfeil: Eine Funktion ruft in 'view' ein Template auf und übergibt ihm Informationen
    - Grüner Pfeil: Ein Template ruft ein weiteres Template auf, um einen Teilaspekt der Webseite darzustellen
    - blauer Pfeil: Aus dem Template wird ein Funktion mit Informationen (in der Url) aufgerufen.
    - ohne Pfeil: das Base Template wird von jedem Template genutzt. Man denke sich viele grüne Pfeile
- `gelb `sind URL Trigger von außen, welche eine Newsletter-Aktion auslösen
- `blau/orange` sind Funktionen im view
    - schwarzer Pfeil auf `blau/blau`: Funktion bedient sich dieser Klasse 
    - doppelter Pfeil: Funktion ruft Funktion auf und lässt den [Workflow](https://github.com/chengler/kinowebsite/wiki/Workflow) erkennen
    - schwarzer Pfeil auf `blau`: ruft eine Funktion im model auf <Klasse.Funktionsname>
- `grau/orange`: Helferfunktionen

[Issue 21](https://github.com/chengler/kinowebsite/issues/21) Die Funktion des Sondernewsletter ist noch nicht in der Grafik abgebildet. 




