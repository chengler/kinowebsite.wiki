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

**Es ist dabei egal wie der Dateiname während des uploads ist.**

## welchen Sinn macht das

Da es in der Regel mehr als einen Flyer gibt, macht es Sinn nur die anzuzeigen, welche gültig sind.

Wird beim upload im Feld **BisZum** der 15.03.2024 gewählt, wird der Flyer am 15.03 noch angezeigt, am 16.3. nicht mehr. Das Ende des Dateinamens wäre  _2403.pdf

Gibt es mehrere Flyer, die im gleichen Monat enden, muss das Prefix unterschiedliche sein. So könnte es einen für `kino `und einen für `konzerte`geben

## zur QR Code Erstellung
1. der Pfad zur Datei ist immer der gleiche `https://kino-wunderbar.de/media/flyer/`
2. der erste Teil des Namens ist beliebig. z.B. `kino`
3. der zweite Teil des Namens ergibt sich aus dem Monat der letzten Veranstaltung im Flyer. z.B. _2312.pdf

## Backend
Neue Flyer werden über `https://hostname.xyz/admin/filme/flyer/add/` hochgeladen

![grafik](https://github.com/chengler/kinowebsite/assets/18613366/49676ca6-e981-4f08-869a-d55f3658c778)
