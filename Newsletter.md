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
Es fehlt [Issue #17](https://github.com/chengler/kinowebsite/issues/17) Bedienoberfläche und besser Doku wäre gut.