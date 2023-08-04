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
Das Übersichtsdiagramm [ablaufdiagramm.png](https://github.com/chengler/kinowebsite/blob/main/ablaufdiagramm.png)`. befindet sich in den Quellen und zeigt viele Informationen in einem Diagramm.
Dort befindet sich auch das `.graphml ` und kann z.B. mit [yEd](https://www.yworks.com/products/yed)bearbeitet werden. 
![Ablaufdiagramm](https://github.com/chengler/kinowebsite/blob/main/ablaufdiagramm.png)


