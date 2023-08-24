# Flyer zum Download

## wie entsteht der Link zum Download

Beispiel: `https://kino-wunderbar.de/media/flyer/kino_2312.pdf`

er besteht aus einem statischen Teil
1. der Hostname z.B. `https://kino-wunderbar.de`
2. der Pfad zu den Flyern `/media/flyer/`

und einem dynamischen Teil, welcher beim upload eingestellt wird

3. dem prefix z.B. `kino`
4. dem Jahr und Monat bis wann der Flyer gültig ist. Für Dezember 23 ein  `_2312`
5. und der Dateiendung. Immer ein `.pdf`

## welchen Sinn macht das

Da es in der Regel mehr als einen Flyer gibt, macht es Sinn nur die anzuzeigen, welche gültig sind.

Wird beim upload im Feld **BisZum** der 15.03.2024 gewählt, wird der Flyer am 15.03 noch angezeigt, am 16.3. nicht mehr.





![grafik](https://github.com/chengler/kinowebsite/assets/18613366/49676ca6-e981-4f08-869a-d55f3658c778)
