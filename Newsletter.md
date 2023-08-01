# Arten
Es gibt drei Newsletter
- HEUTE
    - wenn heute mindestens ein Film gezeigt wird, wird diese Info versendet
- HINWEIS
    - Das Hinweisfeld auf der Startseite kann auch als Newsletter versendet werden
- SONDERNEWSLETTER
    - Individuell erstellbar für Infos außer der Reihe

## HEUTE
- Versenden des Newsletters mit dem Programm von je heute zu einer bestimmten Zeit geht einfach über `crontab -e`
    -   `5  6 * * * wget --quiet  "https://<myDomain>/newsletter/sende/heute/<HEUTE_KEY aus newsletter.keys>" > /dev/null`

## HINWEIS
- Der auf der Startseite angezeigte Hinweis lässt sich auch als newsletter versenden:
    - `https://<myDomain>/newsletter/sende/hinweis/<HINWEIS_KEY aus newsletter.keys>` versendet den auf
    - `https://<myDomain>/newsletter/newsletter_hinweis/`  in der Voransicht zu sehenden Hinweis,
    - `https://<myDomain>/admin/filme/inhaltsseite/` welcher  im admin Backend erstellt wird

Es fehlt [Issue #17](https://github.com/chengler/kinowebsite/issues/17) Bedienoberfläche und bessere Doku wäre gut.

## SONDERNEWSLETTER
Nur der Vollständigkeit halber, gehört eigentlich zur Anwendungsdoku
- Der individuell anpassbare Sondernewsletter ist erreichbar über
    - `https:/<myDomain>/newsletter/sondernewsletter/liste`
    - Die Testmail geht an die E-Mail Adresse des je angemeldeten users
    - der link ist im footer rechts unten
![sondernewsletter](https://github.com/chengler/kinowebsite/assets/18613366/69f45c25-6709-43a5-a66a-93a9d398c3a8)




